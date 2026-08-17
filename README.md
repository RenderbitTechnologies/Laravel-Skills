# Laravel Skills

AI agent skills for writing, debugging, testing, and scaling Laravel applications.

## Skills

### [`laravel-queues`](./laravel-queues/SKILL.md)

Expert guide to Laravel jobs and queues — development, debugging, testing, and production operations.

| Component | Detail |
|---|---|
| Core topics | Job classes, dispatch modes, connections/queues, retries & backoff |
| Failure handling | Failed jobs table, dead letter queues, alerting, recovery patterns |
| Batching | `Bus::batch`, partial failures, `allowFailures`, chains-in-batches |
| Rate limiting | Built-in middleware, circuit breakers, token buckets, adaptive throttling |
| Middleware | DB transactions, distributed locking, domain-specific logic |
| Performance | Profiling, serialization, N+1 detection, horizontal scaling |
| Production | Horizon, Supervisor workers, queue:restart, memory leak detection |

**Covers the full lifecycle:**

- Writing job classes with proper serialization, retries, and timeouts
- Dispatching jobs synchronously, queued, delayed, or on specific connections
- Handling failures with retry policies, dead letter queues, and compensating transactions
- Batching jobs with `Bus::batch` and tracking partial failure states
- Rate limiting external APIs to avoid 429s and bans
- Composing job middleware for transactions, locking, and feature flags
- Profiling slow jobs, optimizing serialization, and scaling horizontally
- Operating Horizon and Supervisor workers in production

### [`laravel-docker-sentry-setup`](./laravel-docker-sentry-setup/SKILL.md)

Wires Sentry error tracking through a Laravel + Vite + Docker multi-stage build and GitHub Actions CI/CD pipeline — the build-time vs. runtime config split, the parts of it, and the common automated-review findings.

| Component | Detail |
|---|---|
| Backend SDK | `sentry/sentry-laravel` config, exception handler wiring, env-gating for local/testing, user context |
| Frontend SDK | `@sentry/browser` init, defensive sample-rate parsing, `@sentry/vite-plugin` sourcemap upload |
| Docker | Multi-stage `ARG`/`ENV` vs. BuildKit `--mount=type=secret` for the auth token |
| GitHub Actions | `build-args` vs. `secrets` wiring, repo Secrets vs. Variables, Dependabot scoping |
| Production runtime | `env_file` vars, `restart` vs. `--force-recreate`, release tagging |
| Reference examples | Full working Dockerfile, GitHub Actions workflow, and doc/`.env.example` Sentry blocks |

**Covers the full lifecycle:**

- Installing and gating the backend SDK so local/testing environments never send events
- Attaching authenticated user context to Sentry scope with correct Larastan/PHPStan type narrowing
- Initializing the frontend SDK with sample rates that fall back correctly on blank env values
- Uploading sourcemaps at build time and deleting them afterward so they aren't served publicly
- Distinguishing which Sentry config needs a Docker `ARG`/`ENV` vs. a BuildKit secret
- Wiring GitHub Actions build-args and secrets, and deciding what Dependabot actually needs
- Recreating (not restarting) containers so runtime env changes actually take effect
- Anticipating and verifying the automated PR review findings this setup tends to draw

## Installation

### Via skills CLI (recommended)

```bash
npx skills add RenderbitTechnologies/laravel-skills
```

### From a release (manual)

Download the `.skill` file for a specific skill from the [Releases](https://github.com/RenderbitTechnologies/laravel-skills/releases) page, then install it:

```bash
# Example for laravel-queues
unzip laravel-queues.skill -d ~/.agents/skills/
ln -s "../../.agents/skills/laravel-queues" \
      ~/.claude/skills/laravel-queues
```

### Claude Code (manual)

```bash
# 1. Clone this repo
git clone https://github.com/RenderbitTechnologies/laravel-skills.git /tmp/laravel-skills

# 2. Copy the skill(s) you want
mkdir -p ~/.agents/skills/laravel-queues
cp -r /tmp/laravel-skills/laravel-queues/. \
      ~/.agents/skills/laravel-queues/

# 3. Create the symlink Claude Code needs
ln -s "../../.agents/skills/laravel-queues" \
      ~/.claude/skills/laravel-queues
```

Restart Claude Code — the skill will appear automatically.

## Usage

Once installed, trigger the skill by telling Claude Code something like:

- *"How do I dispatch a job with retry and backoff?"*
- *"Why is my Laravel queue not processing jobs?"*
- *"Set up job batching with `Bus::batch` and handle partial failures"*
- *"Add rate limiting to a job that calls a third-party API"*
- *"My Horizon workers keep dying — what's wrong?"*
- *"How do I profile slow jobs in my queue?"*

Claude will follow the skill instructions and walk you through the correct approach with edge cases, gotchas, and production-tested patterns.

## Repository layout

```
laravel-skills/
├── laravel-queues/
│   ├── SKILL.md                  # Skill instructions and reference index
│   └── references/
│       ├── fundamentals.md       # Job classes, dispatch, connections, workers
│       ├── failure-handling.md   # Retries, dead letters, alerting, recovery
│       ├── batching.md           # Bus::batch internals and partial failures
│       ├── rate-limiting.md      # API throttling, circuit breakers, token buckets
│       ├── middleware.md          # DB transactions, locking, domain middleware
│       └── performance.md        # Profiling, serialization, scaling, optimization
└── laravel-docker-sentry-setup/
    ├── SKILL.md                              # Skill instructions and step-by-step guide
    └── references/
        ├── example-dockerfile                # Complete multi-stage Dockerfile with Sentry wired in
        ├── example-docker-build-workflow.yml  # Complete GitHub Actions build-and-push workflow
        ├── environment-variables-sentry-section.md  # Paste-ready docs table entry
        └── env-example-sentry-block.md        # Paste-ready .env.example / .env.production.example blocks
```

## Releases

Tagged releases (e.g. `v1.0.0`) automatically package every skill as a `.skill` file and attach it to the [GitHub Release](https://github.com/RenderbitTechnologies/laravel-skills/releases). A `.skill` file is a standard zip archive — you can inspect or extract it with any zip tool.

## License

MIT
