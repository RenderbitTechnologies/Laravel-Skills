# Failed Job Handling

Retry policies, the failed jobs table, dead letter queues, manual intervention, alerting, and recovery patterns. Job failures are inevitable (APIs go down, DBs lock, memory exhausts, bugs ship). What separates resilient systems from fragile ones is how failures are detected, classified, and resolved.

## Table of contents
1. Failure taxonomy (release / exception / fail)
2. Configuring retry policies
3. The `failed_jobs` table & querying it
4. Custom failed-job storage (enrichment)
5. Dead letter queues (DLQ)
6. Manual intervention workflows
7. Alerting systems
8. Testing failure handling
9. Recovery patterns (compensating txns, idempotency, circuit breaker)

---

## 1. Failure taxonomy

Laravel has three distinct failure outcomes:

**Temporary failure (release)** — recoverable; retry later. Released jobs don't count toward `$tries` by default (rate-limited releases are the exception).
```php
public function handle()
{
    try {
        $this->callExternalApi();
    } catch (ServiceUnavailableException $e) {
        $this->release(60);   // back to queue, 60s delay
        return;
    }
}
```

**Retry failure (exception)** — throwing increments the attempt counter; once attempts exceed `$tries`, it becomes a permanent failure.
```php
public function handle()
{
    Http::get('https://api.example.com/data')->throw();
}
```

**Permanent failure (fail)** — skip remaining retries, immediately invoke `failed()` and store in `failed_jobs`. Use when retrying is pointless.
```php
public function handle()
{
    if (! $this->order->exists) {
        $this->fail(new OrderNotFoundException($this->orderId));
        return;
    }
}
```

Choosing the right outcome per error type is the core skill: transient → release/exception, permanent → fail.

## 2. Configuring retry policies

Basic:
```php
class ProcessPayment implements ShouldQueue
{
    public $tries = 5;
    public $timeout = 120;
    public $backoff = [10, 30, 60, 120, 300];   // exponential backoff
}
```

Exception-based ceiling — high `$tries` to absorb rate-limit releases, but fail after few real errors:
```php
public $tries = 10;
public $maxExceptions = 3;   // only actual exceptions count toward this
```

Time-based via `retryUntil()` — keep trying within a window regardless of attempt count:
```php
public function retryUntil(): \DateTime { return now()->addHours(24); }
```

Per-exception strategy — combine automatic backoff with explicit handling:
```php
public function backoff(): array { return [10, 30, 60]; }

public function handle()
{
    try {
        $this->makeApiCall();
    } catch (RateLimitException $e) {
        $this->release($e->retryAfter);   // honor server's wait
        return;
    } catch (ServiceUnavailableException $e) {
        throw $e;                          // use exponential backoff
    } catch (InvalidCredentialsException $e) {
        $this->fail($e);                   // never retry auth failures
        return;
    }
}
```

## 3. The `failed_jobs` table & querying it

```php
Schema::create('failed_jobs', function (Blueprint $table) {
    $table->id();
    $table->string('uuid')->unique();
    $table->text('connection');
    $table->text('queue');
    $table->longText('payload');     // serialized job → enables retry
    $table->longText('exception');   // full stack trace
    $table->timestamp('failed_at')->useCurrent();
});
```

Artisan:
```shell
php artisan queue:failed                 # list
php artisan queue:failed 5               # details for one
php artisan queue:retry 5                # retry one
php artisan queue:retry all              # retry all
php artisan queue:prune-failed --hours=168
```

Programmatic access & payload parsing:
```php
$failures = DB::table('failed_jobs')->orderBy('failed_at', 'desc')->limit(100)->get();

$failures->map(function ($failure) {
    $payload = json_decode($failure->payload, true);
    return [
        'id'        => $failure->id,
        'job'       => $payload['displayName'],
        'data'      => unserialize($payload['data']['command']),
        'exception' => $failure->exception,
        'failed_at' => $failure->failed_at,
    ];
});
```

## 4. Custom failed-job storage (enrichment)

For high volume, add indexed columns and populate them via the `JobFailed` event:
```php
Schema::table('failed_jobs', function (Blueprint $table) {
    $table->string('job_class')->nullable()->index();
    $table->string('tenant_id')->nullable()->index();
    $table->string('error_type')->nullable()->index();
    $table->boolean('acknowledged')->default(false);
    $table->timestamp('acknowledged_at')->nullable();
    $table->string('acknowledged_by')->nullable();
});
```
```php
// EventServiceProvider::$listen
JobFailed::class => [EnrichFailedJobRecord::class],

class EnrichFailedJobRecord
{
    public function handle(JobFailed $event)
    {
        $payload = json_decode($event->job->getRawBody(), true);
        $command = unserialize($payload['data']['command']);

        DB::table('failed_jobs')->where('uuid', $event->job->uuid())->update([
            'job_class'  => get_class($command),
            'tenant_id'  => $command->tenantId ?? null,
            'error_type' => $this->classifyError($event->exception),
        ]);
    }

    private function classifyError(\Throwable $e): string
    {
        return match (true) {
            $e instanceof HttpException       => 'http_error',
            $e instanceof QueryException      => 'database_error',
            $e instanceof ValidationException => 'validation_error',
            default                           => 'unknown',
        };
    }
}
```

## 5. Dead letter queues (DLQ)

Laravel has no native DLQ; implement the pattern. A DLQ isolates permanently-failed jobs for special handling.

Basic — route to a DLQ from `failed()`:
```php
class ProcessOrder implements ShouldQueue
{
    public $tries = 3;

    public function failed(\Throwable $exception): void
    {
        DeadLetterJob::dispatch(
            originalJob: self::class,
            payload: ['order_id' => $this->order->id, 'attempts' => $this->attempts()],
            exception: $exception->getMessage(),
            stackTrace: $exception->getTraceAsString(),
        )->onQueue('dead-letter');
    }
}

class DeadLetterJob implements ShouldQueue
{
    public $queue = 'dead-letter';

    public function __construct(
        public string $originalJob,
        public array $payload,
        public string $exception,
        public string $stackTrace,
    ) {}

    public function handle()
    {
        DeadLetter::create([
            'original_job' => $this->originalJob,
            'payload'      => $this->payload,
            'exception'    => $this->exception,
            'stack_trace'  => $this->stackTrace,
            'status'       => 'pending_review',
        ]);
    }
}
```

Classification/routing — different failure types to different DLQs (infrastructure errors might auto-retry; payment failures need humans):
```php
class DeadLetterRouter
{
    public function route(\Throwable $exception, $job): string
    {
        return match (true) {
            $exception instanceof PaymentFailedException => 'dlq-payments',
            $exception instanceof ExternalApiException   => 'dlq-integrations',
            $exception instanceof ValidationException    => 'dlq-validation',
            $this->isInfrastructureError($exception)     => 'dlq-infrastructure',
            default                                      => 'dlq-general',
        };
    }

    private function isInfrastructureError(\Throwable $e): bool
    {
        return $e instanceof ConnectionException
            || $e instanceof TimeoutException
            || str_contains($e->getMessage(), 'Connection refused');
    }
}
```

Replay command — recover DLQ jobs with filters and dry-run:
```php
class DeadLetterReplayCommand extends Command
{
    protected $signature = 'dlq:replay {--id=} {--type=} {--since=} {--dry-run}';

    public function handle()
    {
        $query = DeadLetter::where('status', 'pending_review');
        if ($id = $this->option('id'))       $query->where('id', $id);
        if ($type = $this->option('type'))   $query->where('original_job', 'like', "%{$type}%");
        if ($since = $this->option('since'))  $query->where('created_at', '>=', $since);

        $deadLetters = $query->get();

        if ($this->option('dry-run')) {
            $this->table(['ID', 'Job', 'Failed At'],
                $deadLetters->map(fn ($d) => [$d->id, $d->original_job, $d->created_at]));
            return;
        }

        foreach ($deadLetters as $dl) {
            $job = new $dl->original_job(...$dl->payload);
            dispatch($job);
            $dl->update(['status' => 'replayed', 'replayed_at' => now()]);
        }
        $this->info("Replayed {$deadLetters->count()} jobs");
    }
}
```

## 6. Manual intervention workflows

A review dashboard controller (index/show/retry/acknowledge/bulkRetry):
```php
class FailedJobController extends Controller
{
    public function index(Request $request)
    {
        $failures = DB::table('failed_jobs')
            ->when($request->job_class, fn ($q, $c) => $q->where('payload', 'like', "%{$c}%"))
            ->when($request->error_type, fn ($q, $t) => $q->where('error_type', $t))
            ->when($request->unacknowledged, fn ($q) => $q->where('acknowledged', false))
            ->orderBy('failed_at', 'desc')->paginate(50);
        return view('admin.failed-jobs.index', compact('failures'));
    }

    public function retry($id)
    {
        Artisan::call('queue:retry', ['id' => $id]);
        return back()->with('success', 'Job queued for retry');
    }

    public function acknowledge(Request $request, $id)
    {
        DB::table('failed_jobs')->where('id', $id)->update([
            'acknowledged' => true, 'acknowledged_at' => now(),
            'acknowledged_by' => $request->user()->email,
        ]);
        return back()->with('success', 'Failure acknowledged');
    }

    public function bulkRetry(Request $request)
    {
        foreach ($request->input('ids', []) as $id) {
            Artisan::call('queue:retry', ['id' => $id]);
        }
        return response()->json(['retried' => count($request->input('ids', []))]);
    }
}
```

Contextual, job-specific actions (beyond retry — e.g. refund, fallback channel):
```php
class FailedJobActions
{
    public function getActions($failure): array
    {
        $jobClass = json_decode($failure->payload, true)['displayName'];
        $actions = [
            ['label' => 'Retry', 'action' => 'retry'],
            ['label' => 'Acknowledge', 'action' => 'acknowledge'],
            ['label' => 'Delete', 'action' => 'delete'],
        ];
        if ($jobClass === 'App\\Jobs\\ProcessPayment') {
            $actions[] = ['label' => 'Refund Customer', 'action' => 'refund'];
            $actions[] = ['label' => 'Manual Process', 'action' => 'manual_payment'];
        }
        return $actions;
    }
}
```

Escalation — unresolved failures should page someone:
```php
class EscalateUnresolvedFailures extends Command
{
    protected $signature = 'failures:escalate';

    public function handle()
    {
        $critical = DB::table('failed_jobs')
            ->where('acknowledged', false)
            ->where('failed_at', '<', now()->subHour())
            ->where('error_type', 'payment_error')->get();
        if ($critical->isNotEmpty()) $this->escalateToPagerDuty($critical, 'critical');

        $warning = DB::table('failed_jobs')
            ->where('acknowledged', false)
            ->where('failed_at', '<', now()->subHours(4))
            ->whereNotIn('id', $critical->pluck('id'))->get();
        if ($warning->isNotEmpty()) $this->escalateToSlack($warning, 'warning');
    }
}
```

## 7. Alerting systems

**Real-time** — listen to `JobFailed`, with noise filtering and per-job-type rate limiting:
```php
class NotifyOnJobFailure
{
    public function handle(JobFailed $event)
    {
        $jobName = json_decode($event->job->getRawBody(), true)['displayName'];
        if (in_array($jobName, config('queue.silent_failure_jobs', []))) return;

        $cacheKey = "job-failure-alert:{$jobName}";
        if (Cache::has($cacheKey)) return;           // max 1 alert / type / 5 min
        Cache::put($cacheKey, true, 300);

        Notification::route('slack', config('services.slack.alerts_webhook'))
            ->notify(new JobFailedNotification(
                jobName: $jobName,
                exception: $event->exception->getMessage(),
                queue: $event->job->getQueue(),
            ));
    }
}
```

**Threshold-based** — alert when failure rate crosses a bar (scheduled every minute):
```php
$window = now()->subMinutes(5);
$recentFailures = DB::table('failed_jobs')->where('failed_at', '>=', $window)->count();
$recentSuccesses = Cache::get('jobs_processed_last_5min', 0);
if ($recentSuccesses === 0) return;
$failureRate = $recentFailures / ($recentFailures + $recentSuccesses);
if ($failureRate > 0.1) $this->alertHighFailureRate($failureRate, $recentFailures);
```

**Predictive** — compare current hour to same hour yesterday and detect accelerating velocity:
```php
$currentHour   = DB::table('failed_jobs')->where('failed_at', '>=', now()->startOfHour())->count();
$yesterdayHour = DB::table('failed_jobs')->whereBetween('failed_at',
    [now()->subDay()->startOfHour(), now()->subDay()->endOfHour()])->count();
if ($yesterdayHour > 0 && $currentHour > $yesterdayHour * 3)
    $this->alertAbnormalFailureRate($currentHour, $yesterdayHour);
```

**Alert fatigue prevention** — exponential backoff on repeated alerts (1,2,4,8…60 min):
```php
class AlertDeduplicator
{
    public function shouldAlert(string $alertType, string $key): bool
    {
        $cacheKey = "alert:{$alertType}:{$key}";
        $last = Cache::get($cacheKey);
        if (! $last) { Cache::put($cacheKey, ['count' => 1, 'first' => now()], 3600); return true; }

        $count = $last['count'];
        $backoffMinutes = min(60, pow(2, $count - 1));
        $nextAlertAt = Carbon::parse($last['first'])->addMinutes($backoffMinutes * $count);
        if (now()->greaterThan($nextAlertAt)) {
            Cache::put($cacheKey, ['count' => $count + 1, 'first' => $last['first']], 3600);
            return true;
        }
        return false;
    }
}
```

## 8. Testing failure handling

```php
public function test_job_moves_to_failed_after_max_tries()
{
    $job = new ProcessPayment($this->order);
    $job->tries = 3;
    for ($i = 0; $i < 3; $i++) {
        try { $job->handle(); } catch (\Exception $e) { $job->failed($e); }
    }
    $this->assertDatabaseHas('failed_jobs', ['payload' => $this->stringContains('ProcessPayment')]);
}

public function test_alert_is_sent_on_failure()
{
    Notification::fake();
    $job = new ProcessPayment($this->order);
    event(new JobFailed('redis', $job, new \Exception('Test failure')));
    Notification::assertSentTo(
        Notification::route('slack', config('services.slack.alerts_webhook')),
        JobFailedNotification::class
    );
}
```

## 9. Recovery patterns

**Compensating transactions** — undo completed steps when a multi-step job fails partway:
```php
class ProcessOrderWorkflow implements ShouldQueue
{
    private array $completedSteps = [];

    public function handle()
    {
        try {
            $this->chargePayment();     $this->completedSteps[] = 'payment';
            $this->reserveInventory();  $this->completedSteps[] = 'inventory';
            $this->createShipment();    $this->completedSteps[] = 'shipment';
        } catch (\Throwable $e) {
            $this->compensate();
            throw $e;
        }
    }

    private function compensate(): void
    {
        foreach (array_reverse($this->completedSteps) as $step) {
            match ($step) {
                'payment'   => $this->refundPayment(),
                'inventory' => $this->releaseInventory(),
                'shipment'  => $this->cancelShipment(),
            };
        }
    }
}
```

**Idempotent retry design** — make re-running safe (checks + provider idempotency keys + atomic marking):
```php
public function handle()
{
    if ($this->order->payment_processed_at) {
        Log::info("Payment already processed for order {$this->order->id}");
        return;
    }
    $payment = Stripe::charges()->create([
        'amount' => $this->order->total,
        'idempotency_key' => "order-{$this->order->id}-payment",
    ]);
    $this->order->update(['payment_id' => $payment->id, 'payment_processed_at' => now()]);
}
```

**Circuit breaker for systemic failures** — stop hammering a clearly-down dependency:
```php
class CircuitBreakerFailureHandler
{
    public function handle(JobFailed $event)
    {
        $jobClass = $this->getJobClass($event);
        $key = "circuit-breaker:{$jobClass}";
        $failures = Cache::increment($key);
        Cache::put("{$key}:ttl", true, 300);
        if ($failures >= 10) {
            Cache::put("{$key}:open", true, 60);
            $this->alertCircuitOpen($jobClass);
        }
    }

    public static function isOpen(string $jobClass): bool
    {
        return Cache::has("circuit-breaker:{$jobClass}:open");
    }
}

// As middleware:
class CheckCircuitBreaker
{
    public function handle($job, $next)
    {
        if (CircuitBreakerFailureHandler::isOpen(get_class($job))) {
            return $job->release(60);
        }
        $next($job);
    }
}
```
(See `rate-limiting.md` for a fuller circuit-breaker with half-open probe state.)

---

**Guiding principle:** classify failures early (transient vs permanent), route them appropriately (auto-retry vs human review), and alert proactively (before backlogs, not after). Build this infrastructure before you need it — the 2 AM outage is the wrong time to discover you have no dashboards, alerts, or replay tools.
