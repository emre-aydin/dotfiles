---
name: go-observability
description: Go logging (slog), metrics, OpenTelemetry tracing, Temporal logging and service operability rules. Use before you add or change logs, metrics, traces, or service startup and shutdown code.
---

# Go observability

Observability is part of the feature. A change is not complete without it.

## Discover the existing setup first

- Before you add telemetry, find the logger, metrics registry and tracer
  setup that the repository already uses. Read 3–5 files near your change.
- Use the existing setup. Never add a second logging, metrics or tracing
  stack.
- If the repository does not use `log/slog`, tell me. Do not migrate it
  without my approval.

## Logging (slog only)

- Use only `log/slog`. Never import the `log` package. Do not use
  `fmt.Print*` for diagnostics.
- No `log.Fatal`. In `main`, call `slog.Error`, then `os.Exit(1)`. Outside
  `main`, return the error.
- Use a JSON handler (`slog.NewJSONHandler`) outside local development.
- Log key/value attributes, not formatted strings:
  `logger.Info("request handled", "method", r.Method, "status", code, "dur", d)`.
- In hot paths, use `logger.LogAttrs` with typed attributes (`slog.Int`,
  `slog.String`, `slog.Duration`).
- Give the `*slog.Logger` to code explicitly, or put it in a struct field.
  Call `slog.SetDefault` only in `main`.
- Levels:
  - `Debug`: detail for developers.
  - `Info`: important state changes.
  - `Warn`: degraded operation that continues.
  - `Error`: failures that need attention.
- Never log secrets, tokens, credentials or request bodies with personal
  data.

### Attribute keys

Incident tools search logs by these exact keys. Use them. Do not use
alternatives such as `traceID`, `req_id` or `status_code`.

| Key | Value |
| --- | --- |
| `trace_id` | OpenTelemetry trace ID |
| `span_id` | OpenTelemetry span ID |
| `request_id` | Request ID |
| `path` | Request path |
| `http.method` | HTTP method |
| `http.statusCode` | HTTP status code |
| `grpc.method` | Full gRPC method name |
| `grpc.code` | gRPC status code |
| `error` | Error message |

- Add domain IDs as attributes when they are available. Examples: contract,
  order, entitlement, workflow and user IDs.
- Use IDs only. Do not log personal data such as emails, names or addresses.
- If the repository already uses other keys, keep its keys and tell me
  about the difference.

## Temporal

- Do not use `slog` directly in workflow code. Temporal replays workflows,
  and a direct logger writes the same lines again on each replay.
- In workflow functions, use `workflow.GetLogger(ctx)`. It is replay-aware.
- In activities, use `activity.GetLogger(ctx)`.
- Connect both to slog with the SDK adapter:
  `client.Options{Logger: log.NewStructuredLogger(logger)}` (package
  `go.temporal.io/sdk/log`).
- Add the workflow type, workflow ID, run ID and activity type to the log
  context.
- Export the Temporal SDK metrics through the existing metrics registry.
  Make sure that poller, workflow failure and activity failure metrics are
  available.

## Metrics

- Every new service, worker or important code path has metrics. Minimum:
  - a total counter (`..._total`),
  - an error counter (`..._errors_total`) with the same labels, so that the
    error ratio is `errors_total / total`,
  - a latency histogram (`..._duration_seconds`).
- When code opens a database pool, export pool metrics: open, in-use and
  idle connections, wait count and wait duration (for example from
  `sql.DBStats` or the `pgxpool` stats).
- Keep label cardinality low. Never use user IDs, raw paths or error strings
  as labels.
- Name metrics `<namespace>_<subsystem>_<name>_<unit>`. Examples:
  `ingest_events_processed_total`, `http_request_duration_seconds`.

## Tracing

- Use OpenTelemetry.
- Create spans around I/O boundaries (HTTP, DB, RPC, queues) and expensive
  operations.
- Pass `ctx` through all calls so that traces connect end to end.
- Record errors on the span and set the span status.
- Add `trace_id` and `span_id` to log records so that logs and traces
  correlate.

## Operability

- Services expose `/healthz` (liveness) and `/readyz` (readiness).
- On SIGTERM: stop new work, drain current work, flush telemetry, exit.
- Expose `pprof` only on an internal or admin listener.
