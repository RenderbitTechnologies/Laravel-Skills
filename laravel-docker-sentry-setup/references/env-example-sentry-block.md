# Sentry blocks for .env.example and .env.production.example

Standard Laravel + Sentry vars only — no project-specific values. Drop the
relevant block into the target project's own `.env.example` /
`.env.production.example`, in whatever position matches its existing section
order.

## `.env.example` (local dev)

```
# Sentry
SENTRY_LARAVEL_DSN=
SENTRY_ENVIRONMENT=
SENTRY_RELEASE=
VITE_SENTRY_DSN_PUBLIC=
SENTRY_ORG=
SENTRY_PROJECT=
SENTRY_AUTH_TOKEN=
VITE_SENTRY_TRACES_SAMPLE_RATE=1.0
VITE_SENTRY_REPLAYS_SESSION_SAMPLE_RATE=0.1
VITE_SENTRY_REPLAYS_ON_ERROR_SAMPLE_RATE=1.0
SENTRY_SAMPLE_RATE=1.0
SENTRY_TRACES_SAMPLE_RATE=
SENTRY_PROFILES_SAMPLE_RATE=
SENTRY_ENABLE_LOGS=true
SENTRY_TRACE_QUEUE_ENABLED=true
```

## `.env.production.example` (prod runtime, loaded by the container at startup)

```
# Sentry (backend runtime config, loaded by the container at startup)
SENTRY_LARAVEL_DSN=
SENTRY_ENVIRONMENT=production
SENTRY_RELEASE=
SENTRY_SAMPLE_RATE=1.0
SENTRY_TRACES_SAMPLE_RATE=
SENTRY_PROFILES_SAMPLE_RATE=
SENTRY_ENABLE_LOGS=true
SENTRY_TRACE_QUEUE_ENABLED=true
```

Note `.env.production.example` only needs the backend block — the frontend
`VITE_SENTRY_*` / `SENTRY_ORG` / `SENTRY_PROJECT` / `SENTRY_AUTH_TOKEN` vars
are consumed at Docker build time via `ARG`/`ENV` and the BuildKit secret
mount (see the Docker step), not read from this file by the running
container.
