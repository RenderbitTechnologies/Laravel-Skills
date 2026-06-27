# Queue Rate Limiting

From built-in middleware to adaptive throttling under pressure. **Queue rate limiting solves the opposite problem from HTTP rate limiting:** HTTP limits protect *you* from external abuse; queue limits protect *external services* from your throughput. Dispatch 10,000 jobs that each call a third-party API and you become the abuser — APIs respond with 429s, temporary bans, or silent throttling that corrupts data.

## Table of contents
1. The `RateLimited` middleware + the attempt-counter trap
2. Rate limiter storage internals
3. Per-resource (multi-dimensional) limits
4. Handling 429 responses (`Retry-After`)
5. The thundering herd problem & jittered delays
6. Circuit breaker pattern (with half-open state)
7. Adaptive rate limiting (latency-based, token bucket)
8. Coordinating limits across multiple APIs
9. Concurrency limiting (semaphores)
10. Monitoring
11. Anti-patterns
12. Testing

---

## 1. The `RateLimited` middleware + the attempt-counter trap

```php
use Illuminate\Queue\Middleware\RateLimited;

class CallExternalApi implements ShouldQueue
{
    public function middleware(): array { return [new RateLimited('external-api')]; }
}
```
Define the limiter in a service provider:
```php
// AppServiceProvider::boot()
RateLimiter::for('external-api', fn (object $job) => Limit::perMinute(60));
```
When the limit is hit, the middleware releases the job with a delay until the window resets:
```php
public function handle($job, $next)
{
    $limiter = Container::getInstance()->make(RateLimiter::class);
    if ($limiter->tooManyAttempts($this->limiterName, $this->limit)) {
        return $job->release($this->getTimeUntilNextRetry($this->limiterName));
    }
    $limiter->hit($this->limiterName, $this->decaySeconds);
    $next($job);
}
```

**Critical flaw: every rate-limited release increments the job's attempt counter.** With `$tries = 3`, two rate-limit hits before a successful run exhaust the attempts; the third marks the job failed without it ever erroring.

Two fixes:
- `->dontRelease()` returns `false` instead of releasing — but then the job stays "reserved," blocking that worker slot until the limit resets.
- **Preferred:** decouple via `$maxExceptions` (counts only real exceptions, not releases):
  ```php
  public $tries = 10;          // absorb rate-limit releases
  public $maxExceptions = 3;   // actual failure threshold
  public function middleware(): array { return [new RateLimited('external-api')]; }
  ```
  The job can be rate-limited 7 times but only fails after 3 genuine exceptions.

## 2. Rate limiter storage internals

The limiter uses cache (typically Redis), with atomic `INCR`/`EXPIRE`, so it's safe across distributed workers. Two keys per limit:
```
laravel_cache:external-api:timer    # window expiration timestamp (for retry delay calc)
laravel_cache:external-api          # hit count
```
```php
public function hit($key, $decaySeconds = 60)
{
    $this->cache->add($key.':timer', $this->availableAt($decaySeconds), $decaySeconds);
    $added = $this->cache->add($key, 0, $decaySeconds);
    $hits = (int) $this->cache->increment($key);
    if (! $added && $hits == 1) $this->cache->put($key, 1, $decaySeconds);
    return $hits;
}
```
Both keys share a TTL and expire together. At high cardinality (1,000 endpoints × per-minute limits ⇒ ~2,000 keys), watch Redis memory.

## 3. Per-resource (multi-dimensional) limits

The basic limiter is global. Use `->by()` for per-user/per-endpoint buckets:
```php
RateLimiter::for('api-per-customer',
    fn (CallCustomerApi $job) => Limit::perMinute(100)->by($job->customerId));
// keys: laravel_cache:api-per-customer:customer-123, …:customer-456
```
Return an array for multi-dimensional limiting — ALL must pass; if any is exceeded, the job releases with the longest delay among the exceeded limits:
```php
RateLimiter::for('stripe-api', fn (StripeApiJob $job) => [
    Limit::perSecond(100),                              // global
    Limit::perMinute(500)->by($job->stripeAccountId),  // per-account
    Limit::perMinute(200)->by($job->endpoint),         // per-endpoint
]);
```

## 4. Handling 429 responses

Middleware prevents exceeding *known* limits, but APIs throttle unexpectedly. Handle 429 in the job and honor `Retry-After` (ignoring it often triggers ban escalation):
```php
public $tries = 10;
public $maxExceptions = 3;

public function handle()
{
    try {
        $response = Http::get('https://api.example.com/data');
        if ($response->status() === 429) {
            $this->release($response->header('Retry-After', 60));
            return;
        }
        $response->throw();
        $this->processResponse($response->json());
    } catch (RequestException $e) {
        if ($e->response?->status() === 429) {
            $this->release($e->response->header('Retry-After', 60));
            return;
        }
        throw $e;
    }
}
```
No `Retry-After`? Exponential backoff capped:
```php
$delay = min(300, pow(2, $this->attempts()) * 10);   // 10,20,40,80,160 → cap 300
$this->release($delay);
```

## 5. The thundering herd problem & jittered delays

After an outage, thousands of delayed jobs become available at the *same instant* (Laravel wakes delayed jobs at their exact timestamp). They stampede the recovered service and can re-trigger the outage.

**Jitter** spreads the load:
```php
public function release($delay = 0)
{
    $jitter = random_int(0, (int)($delay * 0.2));   // 0-20% jitter
    parent::release($delay + $jitter);
}
```
A 60s delay becomes 60-72s; 5,000 jobs spread over ~12s instead of one instant. Built-in jitter via randomized backoff:
```php
public function backoff(): array
{
    return [random_int(10, 20), random_int(30, 60), random_int(60, 120)];
}
```

## 6. Circuit breaker pattern

Rate limiting reacts to individual outcomes; circuit breakers react to aggregate failure patterns — stop ALL calls when a service is clearly down.
```php
class ApiCircuitBreaker
{
    private const FAILURE_THRESHOLD = 5;
    private const RECOVERY_TIMEOUT = 60;

    public function isOpen(string $service): bool
    {
        $failures = Cache::get("circuit:{$service}:failures", 0);
        $lastFailure = Cache::get("circuit:{$service}:last_failure", 0);
        if ($failures >= self::FAILURE_THRESHOLD) {
            if (time() - $lastFailure < self::RECOVERY_TIMEOUT) return true;
            Cache::forget("circuit:{$service}:failures");   // allow one probe
        }
        return false;
    }

    public function recordFailure(string $service): void
    {
        Cache::increment("circuit:{$service}:failures");
        Cache::put("circuit:{$service}:last_failure", time(), 300);
    }

    public function recordSuccess(string $service): void
    {
        Cache::forget("circuit:{$service}:failures");
        Cache::forget("circuit:{$service}:last_failure");
    }
}
```
As middleware:
```php
class CircuitBreakerMiddleware
{
    public function __construct(private string $service) {}

    public function handle($job, $next)
    {
        $breaker = app(ApiCircuitBreaker::class);
        if ($breaker->isOpen($this->service)) return $job->release(60);
        try {
            $next($job);
            $breaker->recordSuccess($this->service);
        } catch (\Throwable $e) {
            $breaker->recordFailure($this->service);
            throw $e;
        }
    }
}
```
**Half-open is automatic:** after the recovery timeout one probe job passes; success closes the circuit, failure reopens it.

## 7. Adaptive rate limiting

**Latency-based** — slow down before errors appear (rising latency precedes failure):
```php
class AdaptiveRateLimiter
{
    public function recordLatency(string $service, float $latencyMs): void
    {
        $samples = Cache::get("adaptive:{$service}:latencies", []);
        $samples[] = $latencyMs;
        Cache::put("adaptive:{$service}:latencies", array_slice($samples, -100), 300);
    }

    public function getCurrentLimit(string $service, int $baseLimit): int
    {
        $samples = Cache::get("adaptive:{$service}:latencies", []);
        if (count($samples) < 10) return $baseLimit;
        $avg = array_sum($samples) / count($samples);
        $p95 = $this->percentile($samples, 95);
        $ratio = max($avg / 200, $p95 / 500);   // baseline 200ms avg / 500ms p95
        if ($ratio > 2)   return (int)($baseLimit * 0.5);
        if ($ratio > 1.5) return (int)($baseLimit * 0.75);
        if ($ratio < 0.5) return min($baseLimit * 1.2, $baseLimit * 2);
        return $baseLimit;
    }

    private function percentile(array $s, int $p): float
    {
        sort($s);
        return $s[(int) ceil(count($s) * $p / 100) - 1];
    }
}

RateLimiter::for('adaptive-api', function (ApiJob $job) {
    $limit = app(AdaptiveRateLimiter::class)->getCurrentLimit('external-api', 100);
    return Limit::perMinute($limit);
});
```

**Token bucket** — Laravel's default is a fixed window (60/min could all fire in second one). Token buckets allow controlled bursting with a sustainable average:
```php
class TokenBucket
{
    public function __construct(
        private string $key, private int $capacity, private float $refillRate /* tokens/sec */
    ) {}

    public function attempt(int $tokens = 1): bool
    {
        $now = microtime(true);
        $bucket = Cache::get($this->key, ['tokens' => $this->capacity, 'lastRefill' => $now]);
        $newTokens = min($this->capacity,
            $bucket['tokens'] + (($now - $bucket['lastRefill']) * $this->refillRate));
        if ($newTokens < $tokens) return false;
        Cache::put($this->key, ['tokens' => $newTokens - $tokens, 'lastRefill' => $now], 3600);
        return true;
    }

    public function getWaitTime(int $tokens = 1): float
    {
        $bucket = Cache::get($this->key, ['tokens' => $this->capacity, 'lastRefill' => microtime(true)]);
        $deficit = $tokens - $bucket['tokens'];
        return $deficit <= 0 ? 0 : $deficit / $this->refillRate;
    }
}

class TokenBucketMiddleware
{
    public function __construct(private string $service, private int $capacity = 100, private float $refillRate = 1.67) {}

    public function handle($job, $next)
    {
        $bucket = new TokenBucket("bucket:{$this->service}", $this->capacity, $this->refillRate);
        if (! $bucket->attempt()) return $job->release((int) ceil($bucket->getWaitTime()));
        $next($job);
    }
}
```

## 8. Coordinating limits across multiple APIs

Check all limits before doing partial work (prevents consuming Stripe's quota then failing on shipping):
```php
public function handle()
{
    $limits = [
        'stripe'    => RateLimiter::remaining('stripe'),
        'shipping'  => RateLimiter::remaining('shipping-api'),
        'inventory' => RateLimiter::remaining('inventory'),
    ];
    $bottleneck = collect($limits)->filter(fn ($r) => $r < 1)->keys()->first();
    if ($bottleneck) { $this->release(RateLimiter::availableIn($bottleneck)); return; }
    $this->processOrder();
}
```

## 9. Concurrency limiting (semaphores)

Some APIs limit *concurrent* connections, not requests/min:
```php
class ConcurrencyLimiter
{
    public function __construct(private string $key, private int $maxConcurrent, private int $timeout = 300) {}

    public function acquire(): ?string
    {
        $lockId = Str::uuid()->toString();
        if (Cache::get("{$this->key}:count", 0) >= $this->maxConcurrent) return null;
        Cache::put("{$this->key}:locks:{$lockId}", time(), $this->timeout);
        Cache::increment("{$this->key}:count");
        return $lockId;
    }

    public function release(string $lockId): void
    {
        if (Cache::forget("{$this->key}:locks:{$lockId}")) Cache::decrement("{$this->key}:count");
    }
}

public function handle()
{
    $limiter = new ConcurrencyLimiter('webhook-processor', 5);
    $lockId = $limiter->acquire();
    if (! $lockId) { $this->release(10); return; }
    try { $this->processWebhook(); }
    finally { $limiter->release($lockId); }
}
```

## 10. Monitoring

Rate-limit hits are silent by default. Instrument them and track: hits/min/limiter, average delay when limited, jobs permanently failed due to limit-exhausted retries, circuit-breaker state changes. These reveal whether limits match quotas and whether to request quota increases.
```php
if ($this->limiter->tooManyAttempts($this->key, $this->limit)) {
    Metrics::increment('queue.rate_limited', ['limiter' => $this->key, 'job' => get_class($job)]);
    return $job->release($this->getRetryDelay());
}
```

## 11. Anti-patterns

- **Global limits for per-customer resources** — one heavy customer starves the rest. Scope with `->by($job->customerId)`.
- **Same limit across priorities** — low-priority jobs eat the quota critical work needs. Use separate limiters (`api-critical`, `api-standard`) and assign per job class.
- **Rate limiting without backpressure** — dispatch keeps growing the queue while jobs release/retry. Throttle dispatch side:
  ```php
  foreach ($users as $user) {
      if (Redis::llen('queues:sync') > 10000) sleep(1);   // backpressure
      SyncUserData::dispatch($user);
  }
  ```
  Or controlled batch chunks with pauses between them.
- **Hard-coding production limits** — put them in config for env-specific values and runtime tuning:
  ```php
  RateLimiter::for('stripe', fn () => Limit::perMinute(config('services.stripe.rate_limit', 100)));
  ```

## 12. Testing

There's no `RateLimiter::fake()`; work with the real limiter or mock manually.
```php
public function test_job_releases_when_rate_limited()
{
    for ($i = 0; $i < 60; $i++) RateLimiter::hit('external-api');
    (new CallExternalApi($this->payload))->handle();
    Queue::assertPushed(CallExternalApi::class, fn ($job) => $job->delay > 0);
}

public function test_circuit_opens_after_failures()
{
    $breaker = new ApiCircuitBreaker();
    for ($i = 0; $i < 5; $i++) $breaker->recordFailure('test-service');
    $this->assertTrue($breaker->isOpen('test-service'));
}

public function test_circuit_closes_after_timeout()
{
    $breaker = new ApiCircuitBreaker();
    for ($i = 0; $i < 5; $i++) $breaker->recordFailure('test-service');
    $this->travel(61)->seconds();
    $this->assertFalse($breaker->isOpen('test-service'));
}

public function test_limit_reduces_under_high_latency()
{
    $adaptive = new AdaptiveRateLimiter();
    for ($i = 0; $i < 20; $i++) $adaptive->recordLatency('slow-api', 500);
    $this->assertLessThan(100, $adaptive->getCurrentLimit('slow-api', 100));
}
```

---

**Guiding principle:** rate limiting is *communication*. 429s, rising latency, and error rates are the service telling you to slow down. Listen via layered defenses — per-resource limits, 429 handling, circuit breakers, jittered delays, adaptive throttling — and your queue becomes a good citizen of the ecosystem.
