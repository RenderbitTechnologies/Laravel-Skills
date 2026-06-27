---
name: laravel-queues
description: Expert guide to Laravel jobs and queues — development, debugging, testing, and production operations. Covers job classes, dispatch modes, connections/queues, retries and backoff, failed job handling, dead letter queues, alerting, job batching internals, chains, rate limiting (built-in middleware, circuit breakers, token buckets, adaptive throttling), job middleware (DB transactions, distributed locking, domain logic), performance profiling, serialization, high-throughput scaling, and Horizon/Supervisor. Use this skill whenever the user mentions Laravel queues, queued jobs, ShouldQueue, queue:work, dispatch(), Bus::batch, Bus::chain, failed_jobs, queue:retry, Horizon, Supervisor workers, RateLimited or WithoutOverlapping middleware, $tries/$backoff/$timeout, retryUntil, job serialization, slow jobs, N+1 in jobs, thundering herd, queue rate limiting, or any task involving writing, debugging, testing, or scaling background jobs in Laravel — even for a single quick question.
---

# Laravel Jobs & Queues

A practical reference for building, debugging, testing, and operating Laravel queue systems in production. This SKILL.md is the map; deep material lives in the `references/` files. Read the relevant reference file before writing non-trivial code in that area — they contain edge cases, gotchas, and undocumented behaviors that are easy to get wrong from memory.

## When to reach for which reference

| If the task involves… | Read |
|---|---|
| Job classes, dispatch modes, connections, multiple queues, basic retries/backoff, Supervisor, getting started | `references/fundamentals.md` |
| Failed jobs, retry policies, dead letter queues, manual intervention dashboards, alerting, recovery patterns (compensating txns, idempotency, circuit breakers) | `references/failure-handling.md` |
| `Bus::batch`, batch state tracking, partial failures, `allowFailures`, chains-in-batches, dynamic expansion, batch performance/locking, batch testing, undocumented limits | `references/batching.md` |
| Rate limiting external APIs, `RateLimited` middleware, per-resource limits, 429 handling, thundering herd, circuit breakers, token buckets, adaptive throttling, concurrency limits | `references/rate-limiting.md` |
| Job middleware: DB transaction wrapping, `WithoutOverlapping`, custom distributed locks, hierarchical locking, tenant/feature-flag/business-hours/prerequisite middleware, composition order | `references/middleware.md` |
| Slow jobs, profiling, N+1 in jobs, chunking, serialization/payload size, compression, horizontal scaling, sharding, memory leaks, benchmarking | `references/performance.md` |

Several references often apply to one task (e.g. a high-throughput job hitting an external API touches `rate-limiting.md`, `performance.md`, and `middleware.md`). Scan all that are relevant.

## Core mental model

A **job** is a unit of work (a class implementing `ShouldQueue`, or a closure). It is **dispatched** onto a **queue** (a named list within a **connection** / backend). A **worker** (`queue:work`) is a long-lived process that polls the queue and runs jobs' `handle()` methods. This decouples slow work from the request lifecycle.

Key facts to keep front of mind:

- `QUEUE_CONNECTION=sync` runs jobs **inline** (blocking), which is why "nothing is async" bugs happen — check this first. Real async needs `database`, `redis`, `sqs`, `beanstalkd`, etc.
- **Workers must be restarted on every code/config change** (`queue:restart`, or restart Supervisor). A worker holds the old code in memory; this is the single most common "my change isn't taking effect" cause.
- The queue system is **eventually consistent**, especially batches. Completion callbacks fire on state transitions, not hard guarantees. Design for it.
- A job's serialized config (tries, backoff) is **captured at dispatch time** — a job already in the queue remembers old settings even after you edit the class.

## Quickest diagnostics (debugging checklist)

When a queue isn't behaving, walk these in order:

1. **Is it actually async?** Check `QUEUE_CONNECTION` in `.env`. `sync` ⇒ inline.
2. **Is a worker running?** Jobs pile up in the `jobs` table / Redis list with no consumer otherwise. Start `php artisan queue:work` (or check Supervisor/Horizon).
3. **Did you restart workers after editing code?** Stale worker = stale code.
4. **Did the job fail?** `php artisan queue:failed` lists failures; the `failed_jobs` table holds connection, queue, payload, exception, and `failed_at`.
5. **Is it stuck retrying / rate-limited?** Rate-limit releases consume `$tries` unless excluded — see `references/rate-limiting.md`.
6. **Transaction race?** If the job reads DB rows that don't exist yet, you likely dispatched inside a transaction without `afterCommit()` — see `references/middleware.md`.
7. **Slow or OOM?** Profile before guessing — see `references/performance.md`.

## Essential commands

```shell
php artisan make:job SendVerificationEmail      # scaffold a job class
php artisan queue:table && php artisan migrate   # database driver: create jobs table
php artisan queue:batches-table && php artisan migrate   # batches table
php artisan queue:work                           # start a worker (foreground)
php artisan queue:work redis --queue=high,default --timeout=60 --tries=3
php artisan queue:work --max-jobs=500 --max-time=3600 --memory=128   # auto-restart guards
php artisan queue:restart                        # signal workers to gracefully restart
php artisan queue:failed                         # list failed jobs
php artisan queue:retry <uuid|all|--queue=high>  # requeue failed jobs
php artisan queue:forget <uuid>                  # delete a failed job record
php artisan queue:prune-failed --hours=168       # prune old failures
php artisan queue:prune-batches --hours=24 --unfinished=24   # prune batches
php artisan horizon                              # start Horizon (redis only)
```

## Minimal correct job (the shape to start from)

```php
<?php

namespace App\Jobs;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;

class ProcessOrder implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public $tries = 3;
    public $backoff = [10, 30, 60];   // exponential-ish backoff between retries
    public $timeout = 120;            // seconds before the worker kills the job
    public $afterCommit = true;       // don't run until the dispatching txn commits

    public function __construct(public int $orderId) {}   // pass IDs, not models

    public function handle(): void
    {
        $order = \App\Models\Order::with(['customer', 'items'])->findOrFail($this->orderId);
        // ... business logic only; cross-cutting concerns go in middleware
    }

    public function failed(\Throwable $e): void
    {
        // last-resort handling once retries are exhausted
    }
}
```

Two habits this encodes, both expanded in the references: **pass identifiers, not whole models** (smaller payloads, fewer serialization hazards — `references/performance.md`), and **set `afterCommit`** so jobs dispatched inside transactions don't run against uncommitted data (`references/middleware.md`).

## Testing jobs (fast orientation)

- `Bus::fake()` then `Bus::assertDispatched(...)` / `Bus::assertBatched(...)` to assert dispatch without execution. Note: faking intercepts dispatch, so batch **callbacks won't fire**.
- For integration tests that need callbacks/side effects, dispatch for real and drain with `$this->artisan('queue:work', ['--once' => true])` once per job.
- `Queue::fake()` + `Queue::assertPushed(...)` to inspect what was pushed (including delays).
- `Notification::fake()` to assert failure alerts.
- `$this->travel(61)->seconds()` to test time-based retry/circuit-breaker logic.

Per-area testing recipes (batches, rate limiters, circuit breakers, middleware, benchmarking) live in the respective reference files.

## Output conventions

When producing code for the user: generate complete, runnable job classes (correct namespace, traits, and `implements ShouldQueue`); put cross-cutting concerns (locking, transactions, rate limiting, metrics) in middleware rather than the `handle()` body; and call out worker-restart requirements and any migrations needed (`jobs`, `failed_jobs`, `job_batches`). For production guidance, include the Supervisor/Horizon config when relevant. Prefer Redis as the backend for anything involving batching, rate limiting, or Horizon.

## Source material

This skill distills six in-depth articles on Laravel queues (fundamentals from Honeybadger; failure handling, batching internals, rate limiting, performance, and middleware patterns from queuewatch.io). The reference files preserve their code examples and hard-won gotchas. Code targets Laravel 8+ conventions; the patterns hold for current versions.
