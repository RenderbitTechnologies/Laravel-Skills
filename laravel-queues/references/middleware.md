# Job Middleware Patterns

Database transactions, distributed locking, and domain-specific logic. Job middleware turns the queue from a simple runner into a sophisticated execution framework. The core idea is **separation of concerns**: `handle()` holds business logic only; cross-cutting concerns (locking, transactions, metrics, feature flags) live in reusable, testable, composable middleware.

## Table of contents
1. The middleware pipeline
2. Database transaction middleware (+ pitfalls)
3. Distributed locking (`WithoutOverlapping`, custom, extendable, hierarchical)
4. Domain-specific middleware (tenant, feature flag, business hours, prerequisites)
5. Composition patterns (ordering, conditional, factories)
6. Testing middleware
7. Debugging middleware (tracing, common failure modes)

---

## 1. The middleware pipeline

During processing, the worker wraps the job in a pipeline (like HTTP middleware):
```php
// Illuminate\Queue\CallQueuedHandler (simplified)
protected function dispatchThroughMiddleware(Job $job, $command)
{
    return (new Pipeline(app()))
        ->send($command)
        ->through($this->getMiddleware($command))
        ->then(fn ($command) => $command->handle());
}
```
Each middleware gets the job and a `$next` closure. Calling `$next($job)` proceeds; returning without calling it **short-circuits** — `handle()` never runs (this is how rate-limit/lock middleware skip jobs). Three shapes:
```php
class ExampleMiddleware
{
    public function handle($job, $next)
    {
        $this->beforeJob($job);              // before
        try {
            $result = $next($job);           // job executes here
            $this->afterJob($job);           // after (success only)
            return $result;
        } catch (\Throwable $e) {
            $this->onError($job, $e);
            throw $e;
        } finally {
            $this->cleanup($job);            // always
        }
    }
}
```
Attach via the job's `middleware()` method:
```php
public function middleware(): array { return [new WithDatabaseTransaction()]; }
```

## 2. Database transaction middleware

Wrap the job in a transaction for atomicity — all DB ops succeed or none do:
```php
class WithDatabaseTransaction
{
    public function __construct(private ?string $connection = null) {}

    public function handle($job, $next)
    {
        DB::connection($this->connection)->transaction(fn () => $next($job));
    }
}
```
```php
class ProcessOrder implements ShouldQueue
{
    public function middleware(): array { return [new WithDatabaseTransaction()]; }

    public function handle()
    {
        $this->order->markAsPaid();   // if updateInventory() throws,
        $this->createInvoice();        // all of these roll back
        $this->updateInventory();
        $this->recordRevenue();
    }
}
```

Savepoints for partial rollback:
```php
class WithNestedTransaction
{
    public function handle($job, $next)
    {
        DB::beginTransaction();
        try { $next($job); DB::commit(); }
        catch (\Throwable $e) { DB::rollBack(); throw $e; }
    }
}
// inside the job:
DB::savepoint('optional_upsell');
try { $this->processOptionalUpsell(); }
catch (UpsellFailedException $e) { DB::rollbackToSavepoint('optional_upsell'); }
```

Timeout protection against long transactions / deadlocks:
```php
class WithTimedTransaction
{
    public function __construct(private int $timeoutSeconds = 30, private ?string $connection = null) {}

    public function handle($job, $next)
    {
        $conn = DB::connection($this->connection);
        $conn->statement("SET statement_timeout = '{$this->timeoutSeconds}s'");  // PostgreSQL
        // MySQL: SET innodb_lock_wait_timeout = {$this->timeoutSeconds}
        try { $conn->transaction(fn () => $next($job)); }
        finally { $conn->statement("SET statement_timeout = '0'"); }
    }
}
```

### Transaction pitfalls (important)

**External side effects don't roll back.** Emails, API calls, and file writes persist even if a later DB op fails. Do DB work first, external actions only after the DB is committed:
```php
public function handle()
{
    $invoice = $this->createInvoice();   // DB first
    $this->updateLedger();
    $this->sendInvoiceEmail($invoice);   // external after — only runs if DB committed
    $this->notifySlack();
}
```

**Jobs dispatched inside a transaction run immediately, not on commit.** If the transaction rolls back, the job still executes against data that doesn't exist:
```php
// ANTI-PATTERN
DB::transaction(function () {
    $order = Order::create([...]);
    ProcessOrder::dispatch($order);   // queued immediately!
    throw new \Exception('Rollback!'); // order gone, but job runs
});
```
Fix with `afterCommit()` per dispatch or `$afterCommit = true` on the job class:
```php
DB::transaction(function () {
    $order = Order::create([...]);
    ProcessOrder::dispatch($order)->afterCommit();
});
// or:
class ProcessOrder implements ShouldQueue { public $afterCommit = true; }
```

## 3. Distributed locking

### `WithoutOverlapping` (built-in)
Prevents concurrent execution of jobs sharing a key:
```php
use Illuminate\Queue\Middleware\WithoutOverlapping;

public function middleware(): array
{
    return [
        (new WithoutOverlapping($this->user->id))
            ->releaseAfter(60)    // if lock held, release with 60s delay
            ->expireAfter(300),   // lock auto-expires after 300s
    ];
}
```
**`expireAfter` is critical:** if a worker crashes mid-job, the lock would otherwise be held forever. Set it above the job's worst-case runtime.

### Custom lock (with optional blocking wait)
```php
class WithDistributedLock
{
    public function __construct(
        private string $key, private int $ttl = 300,
        private int $retryDelay = 30, private int $waitTimeout = 0
    ) {}

    public function handle($job, $next)
    {
        $lock = Cache::lock($this->key, $this->ttl);
        $acquired = $this->waitTimeout > 0 ? $lock->block($this->waitTimeout) : $lock->get();
        if (! $acquired) return $job->release($this->retryDelay);
        try { $next($job); }
        finally { $lock->release(); }
    }
}
```
`block($seconds)` waits for the lock instead of bouncing the job — good for short holds. Always cap the wait (`$lock->block(30)`); an unbounded wait freezes the worker.

### Lock extension for long-running jobs
If a job exceeds the lock TTL, the lock expires and another worker can run the same job concurrently. The practical approach is to align lock expiry with the job timeout:
```php
class ProcessLargeDataset implements ShouldQueue
{
    public $timeout = 3600;
    public function middleware(): array
    {
        return [(new WithoutOverlapping($this->datasetId))->expireAfter(3700)]; // timeout + buffer
    }
}
```

### Hierarchical locking (deadlock-safe)
Acquire multiple locks in **sorted order** so all jobs request them in the same order — prevents the A-holds-X-wants-Y / B-holds-Y-wants-X deadlock:
```php
class WithHierarchicalLock
{
    public function __construct(private array $keys, private int $ttl = 300) {}

    public function handle($job, $next)
    {
        $acquired = [];
        try {
            $keys = $this->keys; sort($keys);   // consistent ordering
            foreach ($keys as $key) {
                $lock = Cache::lock($key, $this->ttl);
                if (! $lock->get()) { $this->releaseAll($acquired); return $job->release(30); }
                $acquired[$key] = $lock;
            }
            $next($job);
        } finally { $this->releaseAll($acquired); }
    }

    private function releaseAll(array $locks): void
    {
        foreach (array_reverse($locks) as $lock) $lock->release();
    }
}
// usage: new WithHierarchicalLock(["user:{$order->user_id}", "inventory:{$order->product_id}"])
```

## 4. Domain-specific middleware

**Tenant isolation** (multi-tenant DBs):
```php
class WithTenantContext
{
    public function handle($job, $next)
    {
        if (! property_exists($job, 'tenantId') || ! $job->tenantId)
            throw new InvalidJobException('Job must have tenantId');
        $previous = app('tenant')->current();
        try {
            app('tenant')->switch($job->tenantId);
            config(['database.connections.tenant.database' => "tenant_{$job->tenantId}"]);
            DB::purge('tenant');
            $next($job);
        } finally {
            $previous ? app('tenant')->switch($previous->id) : app('tenant')->clear();
            DB::purge('tenant');
        }
    }
}
```

**Feature flag** — skip or fail jobs when a feature is off (enables gradual rollouts based on flag state at execution time):
```php
class RequiresFeature
{
    public function __construct(private string $feature, private bool $failOnDisabled = false) {}

    public function handle($job, $next)
    {
        if (! Feature::active($this->feature)) {
            if ($this->failOnDisabled) throw new FeatureDisabledException("Feature {$this->feature} disabled");
            return;   // silently delete the job
        }
        $next($job);
    }
}
```

**Business hours** — defer until the next allowed window:
```php
class OnlyDuringBusinessHours
{
    public function __construct(
        private string $timezone = 'America/New_York',
        private int $startHour = 9, private int $endHour = 17,
        private array $businessDays = [1, 2, 3, 4, 5]
    ) {}

    public function handle($job, $next)
    {
        $now = now($this->timezone);
        $ok = in_array($now->dayOfWeek, $this->businessDays)
            && $now->hour >= $this->startHour && $now->hour < $this->endHour;
        if (! $ok) return $job->release($now->diffInSeconds($this->nextBusinessHour($now)));
        $next($job);
    }
    // nextBusinessHour(): advance to next business day's start hour
}
```

**Prerequisite checks** — release until dependencies are met, then fail after retries:
```php
class RequiresPrerequisites
{
    public function handle($job, $next)
    {
        if (! method_exists($job, 'prerequisites')) { $next($job); return; }
        foreach ($job->prerequisites() as $check => $errorMessage) {
            $passed = is_callable($check) ? $check() : (bool) $check;
            if (! $passed) {
                if ($job->attempts() >= ($job->tries ?? 3))
                    throw new PrerequisiteFailedException($errorMessage);
                return $job->release(60);
            }
        }
        $next($job);
    }
}
// in the job:
public function prerequisites(): array
{
    return [
        fn () => $this->order->isPaid()      => 'Order must be paid before shipping',
        fn () => $this->order->hasInventory()=> 'Insufficient inventory',
    ];
}
```

## 5. Composition patterns

**Ordering matters** — middleware execute outside-in, each wrapping the next. Recommended order (metrics outermost to capture everything; transaction innermost to avoid long holds during lock waits):
```php
public function middleware(): array
{
    return [
        new WithJobMetrics(),                       // 1. capture everything incl. rejections
        new RateLimited('api'),                     // 2. reject early
        new RequiresFeature('new-processor'),       // 3. skip if disabled
        new WithoutOverlapping($this->resourceId),  // 4. prevent concurrency
        new RequiresPrerequisites(),                // 5. ensure deps
        new WithDatabaseTransaction(),              // 6. wrap actual work only
    ];
}
```

**Conditional middleware** based on runtime state:
```php
public function middleware(): array
{
    $mw = [new WithJobMetrics()];
    if ($this->order->total > 10000)      $mw[] = new RequiresFraudCheck();
    if ($this->order->isInternational())  $mw[] = new RequiresComplianceCheck();
    $mw[] = new WithDatabaseTransaction();
    return $mw;
}
```

**Factories** for reusable stacks:
```php
class OrderMiddlewareFactory
{
    public static function forProcessing(Order $order): array
    {
        return [new WithJobMetrics(), new WithoutOverlapping("order:{$order->id}"),
                new RequiresPrerequisites(), new WithDatabaseTransaction()];
    }
    public static function forRefund(Order $order): array
    {
        return [new WithJobMetrics(), new WithoutOverlapping("order:{$order->id}"),
                new RateLimited('payment-gateway'), new WithDatabaseTransaction('payments')];
    }
}
```

## 6. Testing middleware

In isolation:
```php
public function test_commits_on_success()
{
    (new WithDatabaseTransaction())->handle(new FakeJob(), function () {
        DB::table('test')->insert(['value' => 'test']);
    });
    $this->assertDatabaseHas('test', ['value' => 'test']);
}

public function test_rolls_back_on_exception()
{
    try {
        (new WithDatabaseTransaction())->handle(new FakeJob(), function () {
            DB::table('test')->insert(['value' => 'test']);
            throw new \Exception('Failure');
        });
    } catch (\Exception $e) {}
    $this->assertDatabaseMissing('test', ['value' => 'test']);
}
```
Composition order via the Pipeline:
```php
public function test_middleware_stack_executes_in_order()
{
    $order = [];
    $m1 = new class($order) { public function __construct(private array &$order) {}
        public function handle($job, $next) { $this->order[] = 'before-1'; $next($job); $this->order[] = 'after-1'; } };
    $m2 = new class($order) { public function __construct(private array &$order) {}
        public function handle($job, $next) { $this->order[] = 'before-2'; $next($job); $this->order[] = 'after-2'; } };

    (new Pipeline(app()))->send(new FakeJob())->through([$m1, $m2])->then(fn () => $order[] = 'job');
    $this->assertEquals(['before-1', 'before-2', 'job', 'after-2', 'after-1'], $order);
}
```

## 7. Debugging middleware

Middleware failures occur *before* `handle()`, so they're hard to trace. Add a tracer in debug builds:
```php
class MiddlewareTracer
{
    public function __construct(private string $name) {}

    public function handle($job, $next)
    {
        $jobId = $job->job?->uuid() ?? 'unknown';
        $start = microtime(true);
        Log::debug("Middleware [{$this->name}] starting", ['job_id' => $jobId, 'job_class' => get_class($job)]);
        try {
            $result = $next($job);
            Log::debug("Middleware [{$this->name}] completed", ['job_id' => $jobId, 'duration_ms' => (microtime(true) - $start) * 1000]);
            return $result;
        } catch (\Throwable $e) {
            Log::error("Middleware [{$this->name}] failed", ['job_id' => $jobId, 'error' => $e->getMessage()]);
            throw $e;
        }
    }
}
// wrap each middleware with a tracer when config('app.debug')
```

### Common failure modes
- **Lock acquisition hangs** — unbounded `block()` freezes the worker. Always `$lock->block(30)`.
- **Transaction deadlocks** — MySQL detects and throws; catch and retry with jitter:
  ```php
  class WithRetryableTransaction
  {
      public function handle($job, $next)
      {
          for ($attempts = 0; $attempts < 3; $attempts++) {
              try { DB::transaction(fn () => $next($job)); return; }
              catch (DeadlockException $e) {
                  if ($attempts === 2) throw $e;
                  usleep(random_int(10000, 100000));   // 10-100ms jitter
              }
          }
      }
  }
  ```
- **Middleware state leakage** — middleware instances are reused across jobs in long-running workers. Never store job-specific state in instance properties; use local variables only.
  ```php
  // BAD: private $processedCount = 0;  ← leaks between jobs
  // GOOD: $startTime = microtime(true); ← local, no leakage
  ```
