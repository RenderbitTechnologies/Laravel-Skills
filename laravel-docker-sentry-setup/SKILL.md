---
name: laravel-docker-sentry-setup
description: Wire Sentry error tracking safely through a Laravel + Vite + Docker multi-stage build and GitHub Actions CI/CD pipeline. Use whenever the user wants to "add Sentry", "set up Sentry error tracking", "wire Sentry into our Docker build", "configure Sentry secrets in GitHub Actions", or fix a Sentry PR that's failing automated code review (Codex/Copilot) over token leakage, exposed sourcemaps, or missing env-gating — even if they only mention Docker build args, GitHub Actions secrets, or "the frontend bundle compiles inside the container." This is the Docker/CI/production-wiring layer specifically — pairs with (doesn't replace) a generic Sentry SDK-install skill for the basic `sentry/sentry-laravel` config itself.
---

# Laravel + Vite + Docker Sentry Setup

Sets up Sentry backend (Laravel) and frontend (Vite/JS) error tracking, and wires
the required config all the way through: local `.env`, a Docker multi-stage
build, GitHub Actions CI, and the production runtime container. Built from a
real deployment where the initial wiring passed review only after several
rounds of automated feedback — this skill exists to catch those same issues
on the first pass.

## The one fact that explains most of the subtlety here

**The frontend Sentry config (DSN, sample rates, sourcemap upload) is needed at
Docker *build* time, not container *runtime*** — because `npm run build` runs
inside the image build (the `node-build` stage), not when the container
starts. That's why frontend vars go through Docker `ARG`/`ENV` and GitHub
Actions `build-args`, while backend vars (`SENTRY_LARAVEL_DSN`, etc.) go
through the container's `env_file` at runtime like any other Laravel env var.
Mixing these two up is the root cause of almost every mistake in this area —
keep asking "does this need to exist when the image is *built*, or when the
container *starts*?"

## Step 1: Backend SDK (Laravel)

```bash
composer require sentry/sentry-laravel
php artisan sentry:publish --dsn=<dsn>   # publishes config/sentry.php
```

Wire the exception handler in `bootstrap/app.php`:

```php
use Sentry\Laravel\Integration;

->withExceptions(function (Exceptions $exceptions): void {
    Integration::handles($exceptions);
})
```

**Gate reporting off in `local`/`testing` regardless of what's in `.env`** — a
developer with a stray DSN in a copied `.env` file, or CI running tests with
`APP_ENV=testing`, should never be able to send events. A `null` DSN makes the
Sentry client fully inert, which is simpler and more robust than trying to
zero out every sample rate:

```php
// config/sentry.php
'dsn' => in_array(env('APP_ENV'), ['local', 'testing'], true)
    ? null
    : env('SENTRY_LARAVEL_DSN', env('SENTRY_DSN')),
```

**Attach authenticated user context.** `send_default_pii => true` alone only
auto-attaches `id` — if you need custom fields (e.g. a `role` column), listen
for `Authenticated` in `AppServiceProvider::boot()`. Narrow the type explicitly:
`Illuminate\Contracts\Auth\Authenticatable` (the interface on the event) does
NOT declare your model's concrete properties, so Larastan/PHPStan will flag
`$event->user->id` as an undefined-property error. Guard with `instanceof` and
capture the *narrowed local variable* (not `$event`) in the inner closure —
narrowing doesn't survive into a closure that re-captures the original object:

```php
use App\Models\User;
use Illuminate\Auth\Events\Authenticated;
use Illuminate\Support\Facades\Event;
use Sentry\Laravel\Integration;
use Sentry\State\Scope;

Event::listen(function (Authenticated $event): void {
    $user = $event->user;

    if (! $user instanceof User) {
        return;
    }

    Integration::configureScope(static function (Scope $scope) use ($user): void {
        $scope->setUser([
            'id' => $user->id,
            'email' => $user->email,
            'role' => $user->role,   // whatever custom field the app needs
        ]);
    });
});
```

## Step 2: Frontend SDK (Vite / browser)

In the JS entrypoint (e.g. `resources/js/app.js`), gate `Sentry.init` on the
DSN being present, and **parse sample rates defensively**. `parseFloat("")` is
`NaN`, not the fallback — a var that's *set but blank* (common when an env
file lists the key with no value) silently breaks tracing/replay unless you
check `Number.isFinite` explicitly:

```js
import * as Sentry from "@sentry/browser";

function parseSampleRate(value, fallback) {
    const parsed = parseFloat(value);
    return Number.isFinite(parsed) ? Math.min(1, Math.max(0, parsed)) : fallback;
}

if (import.meta.env.VITE_SENTRY_DSN_PUBLIC) {
    Sentry.init({
        dsn: import.meta.env.VITE_SENTRY_DSN_PUBLIC,
        integrations: [Sentry.browserTracingIntegration(), Sentry.replayIntegration()],
        tracesSampleRate: parseSampleRate(import.meta.env.VITE_SENTRY_TRACES_SAMPLE_RATE, 1.0),
        replaysSessionSampleRate: parseSampleRate(import.meta.env.VITE_SENTRY_REPLAYS_SESSION_SAMPLE_RATE, 0.1),
        replaysOnErrorSampleRate: parseSampleRate(import.meta.env.VITE_SENTRY_REPLAYS_ON_ERROR_SAMPLE_RATE, 1.0),
    });
}
```

In `vite.config.js`, add the Sentry Vite plugin **only when an auth token is
present** (so local/CI builds without a token don't try to upload), and always
pair `sourcemap: "hidden"` with `filesToDeleteAfterUpload` — "hidden" only
suppresses the `//# sourceMappingURL` comment, it still writes `.map` files to
`public/build`. Without deletion, whatever serves your static assets (Caddy,
nginx, S3) will happily serve full unminified source to anyone who requests
`/build/assets/app-XXXX.js.map`:

```js
import { loadEnv } from "vite";
import { sentryVitePlugin } from "@sentry/vite-plugin";

export default defineConfig(({ mode }) => {
    const env = loadEnv(mode, process.cwd(), ""); // "" prefix = load ALL vars, not just VITE_*
    const shouldEnableSentry = !!env.SENTRY_AUTH_TOKEN;

    return {
        plugins: [
            // ...other plugins...
            ...(shouldEnableSentry ? [sentryVitePlugin({
                org: env.SENTRY_ORG,
                project: env.SENTRY_PROJECT,
                authToken: env.SENTRY_AUTH_TOKEN,
                sourcemaps: { filesToDeleteAfterUpload: ["./public/build/**/*.map"] },
            })] : []),
        ],
        build: { sourcemap: shouldEnableSentry ? "hidden" : false },
    };
});
```

`loadEnv(mode, process.cwd(), "")` merges `process.env` on top of any `.env`
file — this is Vite's own documented pattern for build-time-only secrets, and
it's why Docker `ARG`/`ENV` values reach this config without copying a `.env`
file into the image. (An automated reviewer may flag this as broken; it isn't
— verify empirically with a real build rather than arguing from the docs
alone, see Step 5.)

## Step 3: Docker multi-stage build

See `references/example-dockerfile` for a complete working multi-stage
Dockerfile with this wired in end to end — useful when the target project's
own Dockerfile structure diverges enough that the snippets below need
adapting rather than pasting.

Add `# syntax=docker/dockerfile:1` as the Dockerfile's first line — required
for `RUN --mount=type=secret` regardless of which BuildKit version the runner
happens to pin.

In the Node/asset-build stage, non-sensitive values (DSN, org, project, sample
rates) are plain `ARG`/`ENV` — the DSN ships to every browser anyway, and
org/project are just identifiers, so there's nothing to protect:

```dockerfile
FROM node:24-alpine AS node-build

ARG VITE_SENTRY_DSN_PUBLIC
ARG VITE_SENTRY_TRACES_SAMPLE_RATE
ARG VITE_SENTRY_REPLAYS_SESSION_SAMPLE_RATE
ARG VITE_SENTRY_REPLAYS_ON_ERROR_SAMPLE_RATE
ARG SENTRY_ORG
ARG SENTRY_PROJECT
ENV VITE_SENTRY_DSN_PUBLIC=$VITE_SENTRY_DSN_PUBLIC
ENV VITE_SENTRY_TRACES_SAMPLE_RATE=$VITE_SENTRY_TRACES_SAMPLE_RATE
ENV VITE_SENTRY_REPLAYS_SESSION_SAMPLE_RATE=$VITE_SENTRY_REPLAYS_SESSION_SAMPLE_RATE
ENV VITE_SENTRY_REPLAYS_ON_ERROR_SAMPLE_RATE=$VITE_SENTRY_REPLAYS_ON_ERROR_SAMPLE_RATE
ENV SENTRY_ORG=$SENTRY_ORG
ENV SENTRY_PROJECT=$SENTRY_PROJECT
```

**`SENTRY_AUTH_TOKEN` is the one exception — never `ARG`/`ENV`.** It's a
write-scoped API token, and `ARG`/`ENV` values persist in `docker history`,
image metadata, and (critically) any exported build cache — a workflow using
`cache-to: type=gha,mode=max` uploads *every* intermediate stage's layers to
the GitHub Actions cache, token included, even though the stage itself is
later discarded. Mount it as a BuildKit secret, scoped only to the build step
that needs it:

```dockerfile
RUN --mount=type=secret,id=SENTRY_AUTH_TOKEN \
    sh -c 'SENTRY_AUTH_TOKEN="$(cat /run/secrets/SENTRY_AUTH_TOKEN 2>/dev/null || true)" npm run build'
```

The `|| true` matters: without it, a build with no secret supplied (e.g. a
contributor building locally without Sentry access) fails instead of just
skipping the upload.

## Step 4: GitHub Actions

See `references/example-docker-build-workflow.yml` for a complete working
build-and-push workflow with the Sentry `build-args`/`secrets` blocks in
context alongside the rest of the buildx setup.

Repo secrets vs. variables: anything that's an actual credential goes in
Secrets; everything else (org slug, project id, sample rates) goes in
Variables — there's no real confidentiality benefit to Variables for a public
DSN, but it keeps the Secrets list meaningfully short.

```yaml
- uses: docker/build-push-action@v7
  with:
      build-args: |
          VITE_SENTRY_DSN_PUBLIC=${{ secrets.VITE_SENTRY_DSN_PUBLIC }}
          VITE_SENTRY_TRACES_SAMPLE_RATE=${{ vars.VITE_SENTRY_TRACES_SAMPLE_RATE }}
          VITE_SENTRY_REPLAYS_SESSION_SAMPLE_RATE=${{ vars.VITE_SENTRY_REPLAYS_SESSION_SAMPLE_RATE }}
          VITE_SENTRY_REPLAYS_ON_ERROR_SAMPLE_RATE=${{ vars.VITE_SENTRY_REPLAYS_ON_ERROR_SAMPLE_RATE }}
          SENTRY_ORG=${{ vars.SENTRY_ORG }}
          SENTRY_PROJECT=${{ vars.SENTRY_PROJECT }}
      secrets: |
          SENTRY_AUTH_TOKEN=${{ secrets.SENTRY_AUTH_TOKEN }}
```

`build-push-action`'s `secrets:` input writes the value to a temp file on the
runner and wires `--secret id=<key>,src=<file>` — the Dockerfile's `id` must
match the key on the left of `=` exactly.

If Dependabot is configured for this repo, don't duplicate these secrets into
its store by default — Dependabot only checks manifests for version bumps, it
never builds or runs the app, so it has no functional need for a Sentry token.
Only add them there if something concrete requires it.

## Step 5: Backend runtime config (production)

These are loaded by the *container*, not baked into the image — put them in
whatever the container's `env_file` points at (e.g. `.env.production`):

```
SENTRY_LARAVEL_DSN=...
SENTRY_ENVIRONMENT=production
SENTRY_RELEASE=...           # ideally matches what the frontend release tag will be
SENTRY_SAMPLE_RATE=1.0
SENTRY_TRACES_SAMPLE_RATE=   # blank = disabled; opt in explicitly
SENTRY_PROFILES_SAMPLE_RATE= # blank = disabled; opt in explicitly
```

**A plain `docker compose restart` does NOT re-read `env_file`.** If you edit
the env file and just restart, the old environment stays in the running
container. Use `docker compose up -d --force-recreate <service...>` (recreate,
not restart) for every service that shares that env file — typically the app
container plus any queue/scheduler workers, not just the web-facing one.
Verify the new value actually landed with something that reads live app
state, not by re-reading the file you just wrote:

```bash
docker compose exec app php artisan sentry:test
```

If frontend sample rate configs live in Sentry's own settings, you don't need
to reconcile `SENTRY_RELEASE` here with the frontend's — but if your Vite
plugin auto-tags releases by git SHA and you're hand-writing a version string
here, they won't correlate in the Sentry UI. Flag this to the user rather than
silently picking one; there's no universally-right answer, it depends on their
release process.

## Step 6: Documentation

Every var added in Steps 1-5 needs three homes, and they drift out of sync
easily — cross-check `config/sentry.php`'s actual `env()` calls against all
three before calling this done, not just the ones from this checklist:

- `docs/environment-variables.md` (or equivalent) — table entry with description and default
- `.env.example` — local dev placeholder
- `.env.production.example` — prod placeholder (**never** real values — this file is committed)

`references/environment-variables-sentry-section.md` and
`references/env-example-sentry-block.md` have ready-to-paste, project-agnostic
versions of these — standard Laravel + Sentry vars only, no values specific to
any one deployment.

## Step 7: Verify before declaring done

Don't just read the Dockerfile — build it. This catches most of what an
automated reviewer would otherwise catch later:

```bash
# Confirm the BuildKit secret pattern actually works and the token never
# lands in the final image:
echo "dummy-token" > /tmp/token.txt
docker buildx build --load --target production \
  --secret id=SENTRY_AUTH_TOKEN,src=/tmp/token.txt \
  --build-arg VITE_SENTRY_DSN_PUBLIC=https://test@example.ingest.sentry.io/1 \
  --build-arg SENTRY_ORG=test-org --build-arg SENTRY_PROJECT=test-project \
  -t sentry-verify .

docker inspect sentry-verify --format '{{json .Config.Env}}'   # no SENTRY_* here
docker run --rm sentry-verify find /var/www/html/public-staging -name "*.map"  # empty
rm -f /tmp/token.txt; docker rmi sentry-verify
```

Then run the project's normal checks (Pint/style, Larastan/PHPStan, test
suite) — the type-narrowing fix in Step 1 exists specifically because a
plausible-looking implementation passed style checks but failed static
analysis.

## Common issues & workarounds

Codex/Copilot-style reviewers reliably flag this pattern. Two are usually
real, two are usually false alarms — verify empirically rather than either
blindly implementing or blindly dismissing:

| Flag | Usually... | How to confirm |
|---|---|---|
| `SENTRY_AUTH_TOKEN` in `ARG`/`ENV` | **Real** — fix per Step 3 | N/A, just fix it |
| `.map` files served publicly | **Real** — fix per Step 2 | `find` the built output for `*.map` after a build with a *failing* upload too, not just a successful one |
| `ext-curl` missing for `sentry/sentry`'s dependency | **Usually a false alarm** | `docker run --rm <base-image> php -r 'var_dump(function_exists("curl_init"));'` — official `php-fpm-alpine` images are compiled `--with-curl` |
| `loadEnv()` won't see Docker `ARG`/`ENV` without a copied `.env` | **Usually a false alarm** | Build with real-looking args and confirm the Sentry plugin actually attempts an upload (a 401 on a dummy token still proves the token reached the plugin) |
| Missing env-var docs | **Real** if genuinely undocumented | grep `config/sentry.php` for `env()` calls vs. what's in the docs/`.env.example` |
| Missing local/testing DSN gate, missing user context | **Real if the issue/spec calls for it** | Check the originating issue's acceptance criteria before assuming scope creep |

When you push back on a finding, reply with the evidence (the actual command
and output), not just an assertion — "I verified X" is far more convincing
than "I don't think that's right."
