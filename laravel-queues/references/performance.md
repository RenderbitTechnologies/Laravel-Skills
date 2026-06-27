# Queue Performance Optimization

Profiling, bottlenecks, serialization, and high-throughput scaling. Performance problems show up two ways: jobs run slowly, or the queue can't keep up with dispatch volume. Both trace to the same roots — inefficient serialization, DB bottlenecks, memory pressure, and parallelism limits. **Measure first, then fix the actual bottleneck.** A job running 100,000×/day deserves more attention than one running weekly, regardless of individual runtime.

## Table of contents
1. Profiling job execution
2. Common bottlenecks (N+1, chunking, lock contention, API latency)
3. Serialization optimization
4. Scaling for high throughput
5. Memory management
6. Benchmarking & reporting
7. Optimization checklist

---

## 1. Profiling job execution

Laravel has no built-in job profiler; instrument it yourself.

**Per-job timing:**
```php
public function handle()
{
    $metrics = ['start' => microtime(true)];
    DB::enableQueryLog();
    try {
        $this->executeBusinessLogic();
    } finally {
        $metrics['duration_ms']    = (microtime(true) - $metrics['start']) * 1000;
        $metrics['memory_peak_mb'] = memory_get_peak_usage(true) / 1024 / 1024;
        $metrics['db_queries']     = count(DB::getQueryLog());
        Log::channel('job_metrics')->info(class_basename($this), $metrics);
        DB::disableQueryLog();
    }
}
```

**System-wide via middleware** (no per-job edits) — store samples in Redis sorted sets for percentiles, alert on slow jobs:
```php
class ProfileJobExecution
{
    public function handle($job, $next)
    {
        $startTime = microtime(true);
        $startMemory = memory_get_usage(true);
        DB::enableQueryLog();
        try {
            $result = $next($job);
            $duration = (microtime(true) - $startTime) * 1000;
            $memoryUsed = (memory_get_usage(true) - $startMemory) / 1024 / 1024;
            $queries = DB::getQueryLog();
            $jobName = get_class($job);
            Redis::pipeline(function ($pipe) use ($jobName, $duration, $memoryUsed, $queries) {
                $pipe->zadd("job_metrics:{$jobName}:duration", [$duration => microtime(true)]);
                $pipe->zadd("job_metrics:{$jobName}:memory", [$memoryUsed => microtime(true)]);
                $pipe->zadd("job_metrics:{$jobName}:queries", [count($queries) => microtime(true)]);
                $pipe->zremrangebyrank("job_metrics:{$jobName}:duration", 0, -1001); // keep last 1000
            });
            if ($duration > 5000)
                Log::warning("Slow job detected", ['job' => $jobName, 'duration_ms' => $duration, 'queries' => count($queries)]);
            return $result;
        } finally { DB::disableQueryLog(); }
    }
}
```

**Query analysis** — detect N+1 by grouping repeated queries:
```php
class QueryAnalyzer
{
    public static function analyzeJob(callable $jobExecution): array
    {
        DB::enableQueryLog(); DB::flushQueryLog();
        $start = microtime(true);
        $jobExecution();
        $queries = collect(DB::getQueryLog());
        return [
            'total_duration_ms'   => (microtime(true) - $start) * 1000,
            'query_count'         => $queries->count(),
            'total_query_time_ms' => $queries->sum('time'),
            'slowest_queries'     => $queries->sortByDesc('time')->take(5)->values(),
            'n_plus_one_suspects' => $queries->groupBy('query')
                ->filter(fn ($g) => $g->count() > 5)->map->count()->toArray(),
        ];
    }
}
```

## 2. Common bottlenecks

### N+1 queries — the #1 killer
```php
// ANTI-PATTERN: each iteration queries customer + items
$orders = Order::where('status', 'pending')->get();
foreach ($orders as $order) {
    $this->notifyCustomer($order->customer);
    foreach ($order->items as $item) $this->updateInventory($item->product);
}

// FIX: eager load
$orders = Order::where('status', 'pending')->with(['customer', 'items.product'])->get();
```
For ID-based jobs, eager load on fetch: `Order::with(['customer', 'items.product'])->findOrFail($this->orderId)`.

### Chunking large datasets — avoid memory explosions
```php
// ANTI-PATTERN: User::all() loads 100k rows into memory
// FIX: chunk
User::chunk(1000, fn ($users) => $users->each(fn ($u) => $this->exportUser($u)));
// BETTER: lazy collection (streaming)
User::lazy(1000)->each(fn ($user) => $this->exportUser($user));
```
For truly huge sets, fan out child jobs:
```php
class ExportAllUsers implements ShouldQueue
{
    public function handle()
    {
        $total = User::count();
        for ($offset = 0; $offset < $total; $offset += 1000)
            ExportUserChunk::dispatch($offset, 1000);
    }
}
```

### Lock contention — many jobs updating the same row
```php
// ANTI-PATTERN: every view increments one row → row-lock storm
DB::table('page_stats')->where('page_id', $this->pageId)->increment('views');

// FIX: buffer in Redis, flush periodically in one job
// individual job:
Redis::hincrby('page_views_buffer', $this->pageId, 1);
// flush job:
foreach (Redis::hgetall('page_views_buffer') as $pageId => $count)
    DB::table('page_stats')->where('page_id', $pageId)->increment('views', $count);
Redis::del('page_views_buffer');
```

### External API latency — don't block workers serially
```php
// FIX A: parallel requests with Guzzle promises (750ms → ~300ms)
$promises = [
    'customer' => $client->getAsync($this->crmUrl),
    'payments' => $client->getAsync($this->stripeUrl),
    'tickets'  => $client->getAsync($this->zendeskUrl),
];
$results = Utils::settle($promises)->wait();

// FIX B: independent calls as separate batched jobs, merge on completion
Bus::batch([
    new SyncFromCRM($this->customerId),
    new SyncFromStripe($this->customerId),
    new SyncFromZendesk($this->customerId),
])->then(fn () => MergeCustomerData::dispatch($this->customerId))->dispatch();
```

## 3. Serialization optimization

Job payloads are serialized at dispatch, deserialized at execution. Large payloads slow both and consume Redis memory.

**Measure payload size:**
```php
class PayloadAnalyzer
{
    public static function analyze($job): array
    {
        $serialized = serialize($job);
        return ['size_bytes' => strlen($serialized), 'size_kb' => round(strlen($serialized) / 1024, 2)];
    }
}
```

**Pass IDs, not models** (a model serializes all attributes + loaded relations):
```php
// ANTI-PATTERN: public function __construct(public Order $order) {}
// BETTER:
public function __construct(public int $orderId) {}
public function handle() { $order = Order::findOrFail($this->orderId); }
```
For jobs needing a few fields, pass only those (`userId`, `email`, `name`) rather than the whole model.

**Avoid closure serialization** (serializes the whole context, breaks across deploys):
```php
// ANTI-PATTERN: public Closure $transformer
// BETTER: pass a class name, resolve fresh
public function __construct(public array $data, public string $transformerClass) {}
public function handle() { $result = app($this->transformerClass)($this->data); }
```

**Compress large unavoidable payloads:**
```php
$this->compressedData = base64_encode(gzcompress(serialize($data), 9));
// handle():
$data = unserialize(gzuncompress(base64_decode($this->compressedData)));
```

**Store very large data externally, reference by key:**
```php
public static function createWithData(array $data): self
{
    $key = 'job_data:' . Str::uuid();
    Redis::setex($key, 3600, serialize($data));
    return new self($key);
}
public function handle()
{
    $data = unserialize(Redis::get($this->dataKey));
    Redis::del($this->dataKey);
    $this->processData($data);
}
```

## 4. Scaling for high throughput

**Vertical** (per worker): raise `--memory` for memory-heavy jobs, faster CPU for compute-bound, SSD for disk-heavy.

**Horizontal** (more workers): add workers until queue depth stabilizes; watch for diminishing returns from lock contention/connection limits; use separate worker pools per job type via Supervisor:
```toml
[program:laravel-worker-high]
command=php /var/www/artisan queue:work redis --queue=high --sleep=1 --tries=3
numprocs=10
[program:laravel-worker-default]
command=php /var/www/artisan queue:work redis --queue=default --sleep=3 --tries=3
numprocs=20
[program:laravel-worker-low]
command=php /var/www/artisan queue:work redis --queue=low --sleep=5 --tries=3
numprocs=5
```

**Connection pooling:** each worker holds DB + Redis connections; too many workers exceed limits. Use persistent connections, a pooler (PgBouncer / ProxySQL), or fewer workers with higher per-worker throughput.

**Queue sharding** for extreme throughput — spread across multiple Redis instances by a stable key:
```php
class ShardedDispatcher
{
    private array $connections = ['redis1', 'redis2', 'redis3', 'redis4'];
    public function dispatch($job, string $shardKey): void
    {
        $shard = crc32($shardKey) % count($this->connections);
        dispatch($job)->onConnection($this->connections[$shard]);
    }
}
// $dispatcher->dispatch(new ProcessOrder($order), "customer:{$order->customer_id}");
```

**Batch dispatching** beats one-at-a-time (per-job Redis round-trips):
```php
// ANTI-PATTERN: foreach ($users as $u) SendNewsletter::dispatch($u);
// BETTER:
Bus::batch($users->map(fn ($u) => new SendNewsletter($u)))->dispatch();
// or raw Redis pipeline for bulk pushes
```

## 5. Memory management

Long-running workers accumulate memory. Clear between jobs:
```php
public function handle()
{
    try { $this->processData(); }
    finally {
        Eloquent::flushEventListeners();
        DB::flushQueryLog();
        gc_collect_cycles();
    }
}
```

Restart workers before memory issues (combine guards):
```shell
php artisan queue:work --max-jobs=500 --max-time=3600 --memory=128
```

Detect leaks by tracking memory growth across executions:
```php
class MemoryLeakDetector
{
    private static array $samples = [];
    public static function sample(string $jobClass): void
    {
        self::$samples[$jobClass][] = memory_get_usage(true);
        if (count(self::$samples[$jobClass] ?? []) > 100) array_shift(self::$samples[$jobClass]);
        if (count(self::$samples[$jobClass]) >= 50) {
            $s = self::$samples[$jobClass];
            $avgFirst = array_sum(array_slice($s, 0, 10)) / 10;
            $avgLast  = array_sum(array_slice($s, -10)) / 10;
            $trend = ($avgLast - $avgFirst) / $avgFirst;
            if ($trend > 0.1)   // growing >10% across samples
                Log::warning("Potential memory leak in {$jobClass}", ['trend' => $trend]);
        }
    }
}
```

## 6. Benchmarking & reporting

Load-test command (dispatch rate + process rate):
```php
class QueueBenchmark extends Command
{
    protected $signature = 'queue:benchmark {--jobs=1000} {--job=App\\Jobs\\TestJob}';
    public function handle()
    {
        $jobCount = $this->option('jobs'); $jobClass = $this->option('job');
        Redis::del('queues:benchmark');
        $start = microtime(true);
        for ($i = 0; $i < $jobCount; $i++) dispatch(new $jobClass($i))->onQueue('benchmark');
        $dispatchTime = microtime(true) - $start;
        $this->info("Dispatch rate: " . round($jobCount / $dispatchTime) . " jobs/sec");
        // then monitor Redis::llen('queues:benchmark') draining to compute process rate
    }
}
```

Performance report from collected metrics — surface slow / query-heavy / memory-heavy jobs:
```php
$report = collect(Redis::keys('job_metrics:*:duration'))->map(function ($key) {
    $jobName = str_replace(['job_metrics:', ':duration'], '', $key);
    $durations = Redis::zrange($key, 0, -1);
    return [
        'job' => $jobName,
        'avg_duration_ms' => round(collect($durations)->avg(), 2),
        'p95_duration_ms' => $this->percentile($durations, 95),
        'avg_queries' => round(collect(Redis::zrange("job_metrics:{$jobName}:queries", 0, -1))->avg()),
    ];
})->sortByDesc('avg_duration_ms');
// flag: avg_duration_ms > 1000 (slow), avg_queries > 50 (query-heavy), avg_memory_mb > 50 (memory-heavy)
```

## 7. Optimization checklist

Before deploying queue changes, verify each job:
- **Payload < 64KB** — else pass IDs instead of objects.
- **Eager loading present** when multiple relations are accessed (`->with(...)`).
- **Chunking/lazy** used instead of `::all()` / `->get()` on large sets.
- **`$timeout` configured** — jobs shouldn't run indefinitely.
```php
class OptimizationChecklist
{
    public static function validate($job): array
    {
        $issues = [];
        if (strlen(serialize($job)) > 65536) $issues[] = "Large payload — pass IDs not objects.";
        $source = file_get_contents((new ReflectionClass($job))->getFileName());
        if ((str_contains($source, '::all()') || str_contains($source, '->get()'))
            && ! str_contains($source, '->chunk(') && ! str_contains($source, '->lazy('))
            $issues[] = "Fetching all records without chunking — memory risk.";
        if (! property_exists($job, 'timeout')) $issues[] = "No timeout configured.";
        return $issues;
    }
}
```

---

**Guiding principle:** for high-throughput systems, architectural changes (sharding, parallelizing external calls, batching) provide multiplicative wins that no amount of micro-optimization matches. Profile the real workload, focus on the jobs that consume the most aggregate resources, and avoid premature optimization.
