# Sentry section for docs/environment-variables.md (or equivalent)

Drop this section into the project's environment-variable reference doc
verbatim — it's already generic, no per-project edits needed beyond matching
the surrounding table style.

## Sentry Integration

Sentry config is split into backend PHP tracking and frontend JavaScript tracking.

### Backend Options (PHP/Laravel)
| Variable | Description | Default Value |
| :--- | :--- | :--- |
| `SENTRY_LARAVEL_DSN` | The Sentry DSN used by the Laravel backend framework. | *(Empty)* |
| `SENTRY_ENVIRONMENT` | The environment tag attached to backend events (e.g. `production`, `staging`). Falls back to `APP_ENV` when unset. | *(Empty)* |
| `SENTRY_RELEASE` | The release version tag attached to backend events, used to correlate errors with a deployment. | *(Empty)* |
| `SENTRY_SAMPLE_RATE` | Rate of error events sent to Sentry (0.0 to 1.0). | `1.0` |
| `SENTRY_TRACES_SAMPLE_RATE` | Rate of backend performance traces sent to Sentry (0.0 to 1.0). Leave unset to disable tracing. | *(Empty, disabled)* |
| `SENTRY_PROFILES_SAMPLE_RATE` | Rate of backend profiles captured relative to sampled traces (0.0 to 1.0). Leave unset to disable profiling. | *(Empty, disabled)* |
| `SENTRY_ENABLE_LOGS` | Enables logging debug events from the Sentry SDK. | `true` |
| `SENTRY_TRACE_QUEUE_ENABLED`| Captures queued job execution traces as separate transactions. | `true` |

### Frontend Options (Vite/Javascript)
| Variable | Description | Default Value |
| :--- | :--- | :--- |
| `VITE_SENTRY_DSN_PUBLIC` | The public Sentry DSN used by the frontend bundle. | *(Empty)* |
| `SENTRY_ORG` | Organization slug used by Sentry Vite plugin to upload sourcemaps. | *(Empty)* |
| `SENTRY_PROJECT` | Sentry project name or ID. | *(Empty)* |
| `SENTRY_AUTH_TOKEN` | Authentication token for uploading source maps to Sentry during Vite build. | *(Empty)* |
| `VITE_SENTRY_TRACES_SAMPLE_RATE` | Traces sample rate for frontend performance monitoring. | `1.0` |
| `VITE_SENTRY_REPLAYS_SESSION_SAMPLE_RATE` | Rate of browser sessions recorded as Replays (0.0 to 1.0). | `0.1` |
| `VITE_SENTRY_REPLAYS_ON_ERROR_SAMPLE_RATE` | Rate of sessions recorded as Replays on error (0.0 to 1.0). | `1.0` |
