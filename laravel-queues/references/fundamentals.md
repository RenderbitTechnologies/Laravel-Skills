# Laravel Queue Fundamentals

Jobs, queues, workers, connections, dispatch modes, basic retries/backoff, chains & batches intro, Horizon, and production workers via Supervisor.

## Table of contents
1. Concepts: jobs, queues, workers
2. Backends & the `sync` trap
3. Job classes
4. Dispatch modes
5. Connections & multiple queues
6. Common config options (`after_commit`, `retry_after`, `block_for`, timeouts)
7. Failures & retries (basic)
8. Chains & batches (intro)
9. Horizon
10. Running workers in production (Supervisor)

---

## 1. Concepts

A job is a unit of work. A queue is a list of pending jobs. A worker is a background process that pulls jobs off the queue and executes them. The point is asynchrony: take the request, note the work, return immediately, and let workers do the slow part. The grocery-shop analogy: instead of preparing each order synchronously (blocking new orders), you write the order on a slip (job), drop it in a tray (queue), and a stockroom worker prepares it while you keep taking calls.

## 2. Backends & the `sync` trap

`QUEUE_CONNECTION` in `.env` chooses the backend. **The default is `sync`, which runs jobs inline (blocking) — not asynchronously.** This is the number-one "why isn't my queue working" cause. The symptom: dispatching a job that `sleep(5)`s blocks the HTTP response for 5 seconds.

`config/queue.php` ships five connection configs:

```php
'connections' => [
    'sync' => ['driver' => 'sync'],
    'database' => [
        'driver' => 'database', 'table' => 'jobs', 'queue' => 'default',
        'retry_after' => 90, 'after_commit' => false,
    ],
    'beanstalkd' => [
        'driver' => 'beanstalkd', 'host' => 'localhost', 'queue' => 'default',
        'retry_after' => 90, 'block_for' => 0, 'after_commit' => false,
    ],
    'sqs' => [
        'driver' => 'sqs', 'key' => env('AWS_ACCESS_KEY_ID'),
        'secret' => env('AWS_SECRET_ACCESS_KEY'),
        'prefix' => env('SQS_PREFIX'), 'queue' => env('SQS_QUEUE', 'default'),
        'suffix' => env('SQS_SUFFIX'), 'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
        'after_commit' => false,
    ],
    'redis' => [
        'driver' => 'redis', 'connection' => 'default',
        'queue' => env('REDIS_QUEUE', 'default'),
        'retry_after' => 90, 'block_for' => null, 'after_commit' => false,
    ],
],
```

**Connection name vs driver:** the name (array key) is arbitrary — you can call a redis-backed connection anything. The `driver` must match a framework-supported driver. Third-party drivers exist (e.g. `vyuldashev/laravel-queue-rabbitmq` for RabbitMQ).

To switch to the database driver for local dev:
```shell
# .env: QUEUE_CONNECTION=database
php artisan queue:table
php artisan migrate          # creates the `jobs` table
php artisan queue:work       # start a worker to consume it
```
Without a running worker, jobs sit in the `jobs` table unprocessed — this looks like a bug but is expected.

## 3. Job classes

```shell
php artisan make:job SendVerificationEmail   # → app/Jobs/SendVerificationEmail.php
```

Every job implements `ShouldQueue` and gets four traits by default: `Dispatchable`, `InteractsWithQueue`, `Queueable`, `SerializesModels`. Logic goes in `handle()`; dependencies in `handle()`'s signature are resolved from the container. Constructor args are serialized into the payload.

```php
class SendVerificationEmail implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public function __construct() {}

    public function handle()
    {
        // do the work
        logger('email sent!');
    }
}
```

## 4. Dispatch modes

```php
dispatch(new SendVerificationEmail());          // global helper
SendVerificationEmail::dispatch();              // via Dispatchable trait
```

Methods from `Dispatchable`:
- `dispatchIf($condition, ...$args)` — dispatch only if the test is true.
- `dispatchUnless($condition, ...$args)` — dispatch only if the test is false.
- `dispatchSync(...)` — run immediately in the current process (no worker needed).
- `dispatchAfterResponse(...)` — return the HTTP response first, then run the job before closing the connection (no worker needed). Good for short tasks.
- `withChain([...])` — run a chain of jobs if this one succeeds.

`dispatchSync` and `dispatchAfterResponse` are appropriate only for short work — they don't get worker isolation or retries.

## 5. Connections & multiple queues

Override the connection per dispatch:
```php
SendVerificationEmail::dispatch()->onConnection('redis');
```

Override the queue (priority lanes) per dispatch:
```php
SendVerificationEmail::dispatch();                          // default queue
SendVerificationEmail::dispatch()->onQueue('high-priority'); // named queue
```

Queue **names are arbitrary**. Dispatching onto `high-priority` does NOT by itself make it run first. Worker priority is set either in config (`'queue' => 'high-priority,default'`) or on the command:
```shell
php artisan queue:work --queue="high-priority,default"
```
The worker drains queues left-to-right: it exhausts `high-priority` before touching `default`.

## 6. Common config options

- **`after_commit`** (per connection or per job via `$afterCommit = true` / `->afterCommit()`): defer dispatch until the surrounding DB transaction commits. Without it, a job dispatched inside a transaction can run before the data exists — a classic race. (More in `middleware.md`.)
- **`retry_after`** (seconds): if a job hasn't finished or failed within this window, the framework considers it lost and makes it available again. SQS uses its own Visibility Timeout instead. Set it to the max time a job should reasonably take.
- **Worker `--timeout`**: `queue:work --timeout=60` kills a job (and the worker) if it runs longer than 60s. **Set `--timeout` < `retry_after`**, or the job may be retried while the first attempt is still running (double execution).
- **`block_for`** (redis): seconds the worker blocks waiting for a job before re-polling; tuning it saves CPU.
- **`connection`** (redis): refers to a Redis connection defined in `config/database.php` (e.g. `default` vs `cache`), NOT a queue connection. Don't confuse the two.

## 7. Failures & retries (basic)

A job fails via **timeout** or **thrown exception**.

```php
public $timeout = 1;   // worker kills job after 1s → marked failed
public $tries = 5;     // retry up to 5 times before failing; -1 = unlimited
public $backoff = 1;           // wait 1s between retries
public $backoff = [1,2,3,4,5]; // per-attempt backoff; last value persists for further tries
public $maxExceptions = 5;     // fail after 5 real exceptions (overrides $tries semantics)
```

`retryUntil()` switches to time-based retrying — retry until a deadline regardless of attempt count:
```php
public function retryUntil() { return now()->addMinutes(10); }
```

Failed jobs land in the `failed_jobs` table (connection, queue, payload, exception, failed_at). Inspect/operate via `queue:failed`, `queue:retry`, `queue:forget`. The `failed(Throwable $e)` method is a catch-all that runs after retries are exhausted; inside it you can `$this->release()` (from `InteractsWithQueue`) to push back to the queue. If both `$tries` and `$maxExceptions` are set, `$maxExceptions` governs. **Deeper failure architecture is in `failure-handling.md`.**

Important: a job already queued **remembers the config it was dispatched with**. Editing `$timeout`/`$tries` won't change in-flight jobs.

## 8. Chains & batches (intro)

**Chain** = sequential; if one fails, the rest don't run.
```php
use Illuminate\Support\Facades\Bus;

Bus::chain([
    new EncodeVideoClip,
    new GenerateSubtitles,
    new PublishVideoClip,
])->catch(function (Throwable $e) {
    Log::error('Chain failed: ' . $e->getCode());
})->onConnection('redis')->onQueue('video')->dispatch();
```

**Batch** = parallel, independent jobs with aggregate callbacks. Requires the `job_batches` table and the `Batchable` trait on each job.
```php
php artisan queue:batches-table && php artisan migrate
```
```php
use Illuminate\Bus\Batch;

Bus::batch([new EncodeVideoClip, new EncodeVideoClip])
    ->allowFailures()                 // one failure doesn't cancel the batch
    ->then(fn (Batch $b)    => logger("Batch {$b->id} done"))
    ->catch(fn (Batch $b, Throwable $e) => logger("Batch hit a failure"))
    ->finally(fn (Batch $b) => logger("Cleanup {$b->id}"))
    ->dispatch();
```
By default, the first failed job cancels the whole batch; `allowFailures()` lets the rest continue. You can nest chains inside batches and batches inside chains. **Batch internals, state tracking, partial-failure semantics, and limits are in `batching.md`.**

## 9. Horizon

Official Redis-backed dashboard + worker supervisor. Requires `QUEUE_CONNECTION=redis`.
```shell
composer require laravel/horizon
php artisan horizon:install
php artisan horizon
# visit /horizon
```
With Horizon you don't start `queue:work` manually — Horizon manages worker processes per `config/horizon.php`:
```php
'defaults' => [
    'supervisor-1' => [
        'connection' => 'redis', 'queue' => ['default'],
        'balance' => 'auto', 'maxProcesses' => 1, 'memory' => 128,
        'tries' => 1, 'nice' => 0,
    ],
],
'environments' => [
    'production' => ['supervisor-1' => ['maxProcesses' => 10, 'balanceMaxShift' => 1, 'balanceCooldown' => 3]],
    'local'      => ['supervisor-1' => ['maxProcesses' => 3]],
],
```
Environment keys are matched against `APP_ENV`.

## 10. Running workers in production (Supervisor)

Never rely on a foreground `queue:work` in production. Use Supervisor to keep workers alive.

`/etc/supervisor/conf.d/laravel-worker.conf`:
```toml
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /srv/app/artisan queue:work --sleep=3 --tries=3
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=root
numprocs=8
redirect_stderr=true
stdout_logfile=/srv/app/storage/logs/worker.log
stopwaitsecs=3600
```
- `numprocs` × the `%(process_num)02d` token spawns N named worker processes (`laravel-worker_00`…`_07`).
- Apply changes:
  ```shell
  sudo supervisorctl reread
  sudo supervisorctl update
  sudo supervisorctl start laravel-worker:*
  ```
- **Restart workers on every deploy** (they cache code): `sudo supervisorctl restart laravel-worker:*` — wire this into CI/CD. After adding a *new* program block, run `reread` + `update` first.

Horizon under Supervisor is simpler (Horizon controls process count itself):
```toml
[program:horizon]
process_name=%(program_name)s
command=php /srv/app/artisan horizon
autostart=true
autorestart=true
user=root
redirect_stderr=true
stdout_logfile=/srv/app/storage/logs/horizon.log
stopwaitsecs=3600
```
