# Job Batching Internals

How Laravel tracks batch state, handles partial failures, and the undocumented limitations. `Bus::batch()` has an elegant API over a state-management system whose behaviors surprise experienced developers. **Batches are eventually consistent** — completions propagate asynchronously; callbacks fire on state transitions, not absolute guarantees. Design for that.

## Table of contents
1. The `job_batches` schema
2. Batch creation: the atomic challenge
3. Job execution within batches (`Batchable`, cancellation checks)
4. The `decrementPendingJobs` row lock (the core bottleneck)
5. `allowFailures` semantics ("complete" ≠ "succeeded")
6. Callback serialization deployment hazard
7. Chains within batches
8. Adding jobs to running batches
9. Cancellation mechanics
10. Monitoring progress
11. Performance tuning at scale
12. Testing batches
13. Undocumented limitations

---

## 1. The `job_batches` schema

Batch state lives in its own table, separate from queue storage, so it can span workers and survive restarts.
```php
Schema::create('job_batches', function (Blueprint $table) {
    $table->string('id')->primary();   // UUID, not auto-increment
    $table->string('name');
    $table->integer('total_jobs');
    $table->integer('pending_jobs');   // the heartbeat
    $table->integer('failed_jobs');
    $table->longText('failed_job_ids'); // JSON array of failed UUIDs
    $table->mediumText('options')->nullable();  // serialized callbacks + config
    $table->integer('cancelled_at')->nullable();
    $table->integer('created_at');
    $table->integer('finished_at')->nullable();
});
```

Notes:
- **`id` is a UUID** so instances can create batches without a DB round-trip for ID generation (needed for distributed dispatch).
- **`pending_jobs` decrements on completion regardless of success or failure.** A 10-job batch with 3 failures still reaches `pending_jobs = 0`.
- **`failed_job_ids` is `longText`** — thousands of failures bloat this JSON blob, degrading batch-state loads.
- **`options`** stores serialized `then`/`catch`/`finally` closures and `allowFailures` via `opis/closure` — the source of the deployment hazard (§6).

## 2. Batch creation: the atomic challenge

Creation must insert the batch record AND dispatch all jobs. Partial creation corrupts state permanently.
```php
public function add($jobs)
{
    $jobs = Collection::wrap($jobs)->map(fn ($job) => $job->batchId = $this->id);
    $this->repository->transaction(function () use ($jobs) {
        $this->repository->incrementTotalJobs($this->id, count($jobs));
        $this->queue->connection($this->connection)->bulk($jobs->all(), '', $this->queue);
    });
}
```
`bulk()` pushes many jobs in one op (single multi-row INSERT for DB; pipelined RPUSH for Redis). **But the transaction only covers the `job_batches` table, not the queue push** — they're separate systems. If dispatch fails after `incrementTotalJobs()` commits, `total_jobs` exceeds the jobs actually queued, and the batch never finishes (`pending_jobs` never hits zero). Rare but real under network partitions, Redis failovers, SQS throttling.

## 3. Job execution within batches

Add the `Batchable` trait. The trait provides `batch()` and `batching()`:
```php
public function batch()
{
    if ($this->batchId) {
        return $this->container->make(BatchRepository::class)->find($this->batchId);
    }
}

public function batching()   // false if the batch was cancelled
{
    $batch = $this->batch();
    return $batch && ! $batch->cancelled();
}
```
`batching()` hits the DB every call. For long-running jobs, cache the result and re-check periodically rather than per-item:
```php
public function handle()
{
    $cancelled = ! $this->batching();
    foreach ($this->items as $item) {
        if ($cancelled) return;
        $this->processItem($item);
        if ($this->shouldCheckCancellation()) {
            $cancelled = ! $this->batching();
        }
    }
}
```

## 4. The `decrementPendingJobs` row lock

On each job completion the batch repository decrements `pending_jobs` under a row lock:
```php
public function decrementPendingJobs(string $batchId, string $jobId)
{
    $batch = $this->connection->table($this->table)
        ->where('id', $batchId)->lockForUpdate()->first();

    $this->connection->table($this->table)->where('id', $batchId)->update([
        'pending_jobs' => $batch->pending_jobs - 1,
        'finished_at'  => $batch->pending_jobs === 1 ? time() : null,
    ]);
    return new Batch(/* ... */);
}
```
`lockForUpdate()` is required for correctness — without it, two workers reading `pending_jobs = 5` simultaneously both write 4, losing a decrement. **But that lock is the primary scaling bottleneck:** with many workers, every completion contends for the same row. 1,000 jobs across 20 workers ⇒ heavy lock-wait. This is architectural — the mitigations are in §11.

## 5. `allowFailures` semantics

```php
Bus::batch([...])->allowFailures()->dispatch();
```
- **Without** `allowFailures()`: the first job failure cancels the whole batch; `catch` fires; pending jobs short-circuit via `batching()`. Right when jobs are interdependent.
- **With** `allowFailures()`: failed jobs increment `failed_jobs` but don't cancel; others keep running. `catch` still fires per failure; `then` fires only when all jobs *complete*.

**The trap: "complete" means "finished executing," not "succeeded."** A batch with `allowFailures()` where *every* job fails will still fire `then`. Always inspect `$batch->failedJobs`:
```php
Bus::batch([...])->allowFailures()
    ->then(function (Batch $batch) {
        if ($batch->failedJobs > 0) {
            Log::warning("Batch completed with {$batch->failedJobs} failures");
            return;
        }
        $this->processResults();   // true success
    })
    ->finally(function (Batch $batch) {   // always runs: success, failure, or cancel
        Storage::delete("temp/batch-{$batch->id}");
        Cache::forget("batch-lock-{$batch->id}");
    })
    ->dispatch();
```

## 6. Callback serialization deployment hazard

Callbacks are serialized into `options` at creation, including code and captured vars. The serialized closure references class/method names as strings. If those change between dispatch and execution, deserialization fails catastrophically:
1. Deploy v1 with a callback calling `$this->processV1()`.
2. Users create batches serializing it.
3. Deploy v2 renaming the method to `processV2()`.
4. Pending batches deserialize the stale callback → "method not found."

**Mitigations:**
- **Use invokable classes** instead of closures — serialized by class name, so method bodies can change safely.
- **Queue callbacks as jobs** — the closure just dispatches a standard job resolved fresh at execution:
  ```php
  ->then(fn (Batch $batch) => ProcessBatchCompletion::dispatch($batch->id))
  ```
- **Prune aggressively** to shorten the stale-callback window: `php artisan queue:prune-batches --hours=24`.

## 7. Chains within batches

Array syntax inside a batch creates a chain, tracked as a single `pending_jobs` unit:
```php
Bus::batch([
    new ProcessOrder($order),
    [new ChargePayment($order), new SendReceipt($order), new UpdateInventory($order)],
])->dispatch();
```
**Gotcha:** if `SendReceipt` fails mid-chain, the chain breaks — `UpdateInventory` never runs — but from the batch's view the chain "completed," so `pending_jobs` still decrements. The batch can show `pending_jobs = 0` while downstream chain steps never executed. Handle failure at BOTH levels:
```php
Bus::batch([
    Bus::chain([
        new ChargePayment($order), new SendReceipt($order), new UpdateInventory($order),
    ])->catch(fn (\Throwable $e) => $order->markAsPartiallyProcessed()),
])->catch(fn (Batch $batch, \Throwable $e) => /* batch-level */ null)
  ->dispatch();
```

## 8. Adding jobs to running batches

`$batch->add()` atomically increments `total_jobs`/`pending_jobs` then dispatches:
```php
public function handle()
{
    $batch = $this->batch();
    $additional = $this->determineAdditionalWork();
    if ($additional->isNotEmpty()) $batch->add($additional);
}
```
**Timing hazards:**
- If the job calls `add()` then fails before returning, the new jobs are queued but the job retries — re-calling `add()` duplicates them and can fire callbacks multiple times. Guard with idempotency:
  ```php
  $lockKey = "batch-{$batch->id}-expansion-{$this->job->uuid()}";
  if (! Cache::add($lockKey, true, 3600)) return;   // already expanded
  $batch->add($this->determineAdditionalWork());
  ```
- You cannot add to a cancelled/finished batch — `add()` throws `RuntimeException`. There's a race between the check and the call:
  ```php
  if ($batch->cancelled() || $batch->finished()) { Log::warning("…"); return; }
  try { $batch->add(...); }
  catch (\RuntimeException $e) { Log::warning("Batch finished during expansion"); }
  ```

## 9. Cancellation mechanics

```php
public function cancel(string $batchId)
{
    $this->connection->table($this->table)
        ->where('id', $batchId)->whereNull('cancelled_at')
        ->update(['cancelled_at' => time()]);
}
```
Cancellation is **cooperative**: it sets `cancelled_at` but doesn't stop running jobs. Queued jobs check `batching()` and exit early; already-running jobs continue unless they explicitly check. The `catch` callback fires *immediately* on cancellation even while jobs still run — don't assume all jobs stopped in `catch`. Use `finally` for safe cleanup (it runs once all jobs have finished/checked cancellation).

## 10. Monitoring progress

```php
$batch->progress();      // % complete (0-100)
$batch->pendingJobs;
$batch->failedJobs;
$batch->totalJobs;
$batch->processedJobs(); // totalJobs - pendingJobs
```
**`progress()` counts failed jobs as "processed."** 100% progress can mean 90% failures. For accurate health:
```php
$successRate = $batch->totalJobs > 0
    ? (($batch->processedJobs() - $batch->failedJobs) / $batch->totalJobs) * 100
    : 0;
```
Batch state queries hit the DB each call — cache for real-time displays:
```php
Cache::remember("batch-progress-{$batchId}", 5, function () use ($batchId) {
    $batch = Bus::findBatch($batchId);
    return ['progress' => $batch->progress(), 'pending' => $batch->pendingJobs,
            'failed' => $batch->failedJobs, 'finished' => $batch->finished()];
});
```

## 11. Performance tuning at scale

The bottleneck is the `job_batches` row lock during `decrementPendingJobs()`.

- **Split into many smaller batches** — 100 batches of 100 instead of one of 10,000; each batch row has its own lock, parallelizing contention. Track a meta-batch:
  ```php
  $metaBatchId = Str::uuid();
  foreach ($jobs->chunk(100) as $chunk) {
      Bus::batch($chunk->all())->name("Meta:{$metaBatchId}")
          ->then(fn (Batch $b) => $this->checkMetaBatchCompletion($metaBatchId))
          ->dispatch();
  }
  ```
- **Keep callbacks minimal** — heavy `then` work extends lock hold time; offload to a dispatched job:
  ```php
  ->then(fn (Batch $batch) => ProcessBatchCompletion::dispatch($batch->id))
  ```
- **Prune to keep the table small:** `php artisan queue:prune-batches --hours=6 --unfinished=24` (`--unfinished` catches orphaned batches from crashes/failed dispatches).
- DB-level: ensure InnoDB with adequate buffer pool; inspect lock waits via `SHOW ENGINE INNODB STATUS`.

## 12. Testing batches

`Bus::fake()` intercepts dispatch but does NOT execute callbacks:
```php
public function test_order_processing_creates_batch()
{
    Bus::fake();
    $this->post('/orders', $this->validOrderData);
    Bus::assertBatched(fn (PendingBatch $batch) =>
        $batch->jobs->count() === 3 && $batch->jobs[0] instanceof ValidateOrder);
}
```
For callbacks to fire, dispatch for real and drain with `--once` per job:
```php
public function test_batch_completion_sends_notification()
{
    $batch = Bus::batch([new ProcessItem($i1), new ProcessItem($i2)])
        ->then(fn (Batch $b) => Notification::send($b->id))->dispatch();
    $this->artisan('queue:work', ['--once' => true]);
    $this->artisan('queue:work', ['--once' => true]);
    Notification::assertSent(BatchCompleteNotification::class);
}
```
Unit-test cancellation by mocking the batch:
```php
$batch = Mockery::mock(Batch::class);
$batch->shouldReceive('cancelled')->andReturn(true);
app()->instance(BatchRepository::class,
    Mockery::mock(BatchRepository::class)->shouldReceive('find')->andReturn($batch)->getMock());
$job = new ProcessItem($item);
$job->withBatchId('fake-batch-id');
$job->handle();
$this->assertFalse($item->wasProcessed());
```

## 13. Undocumented limitations

1. **No cross-connection batches.** All jobs must share one queue connection (different queue *names* OK). Mixing connections is undefined behavior — batch state tracking assumes a single connection.
2. **Pruning is all-or-nothing.** `queue:prune-batches` deletes by age; you can't keep failed batches while pruning completed ones.
3. **No native batch retry.** Unlike failed jobs, there's no built-in retry — recreate the batch manually with the same jobs.
4. **Callback exceptions are swallowed.** Exceptions thrown in `then`/`catch`/`finally` are caught and logged but don't affect batch state — the batch still shows as finished successfully. Monitor logs for callback failures.
5. **Batch IDs aren't globally unique over time.** UUIDs are unique at creation, but after pruning the same UUID could (astronomically unlikely) recur. Don't use batch IDs as permanent cross-year references.
