# Team: Contracts

<!-- markdownlint-disable MD013 -->
Maintains the Contracts and uni-backend workloads.

Aliases: Contracts team, Contracts, uni-backend, unified backend, `contracts-*`, `uni-backend-*`

## Environments

| Environment | Model | Workload |
| --- | --- | --- |
| stg | `stg-uni-backend` | uni-backend |
| stg | `stg-contracts` | Contracts |
| prod | `prod-uni-backend` | uni-backend |
| prod | `prod-contracts` | Contracts |

Discover application and unit names from Loki stream labels; do not assume
them.

## Topology

Request path: inbound request → auth → uni-backend → Contracts →
database / provider / Temporal work → retries → final response.

Related models to search together: `{env}-uni-backend` and `{env}-contracts`.
When an error is found in one, search the other before widening the time range.

## Source repositories

Resolve local checkouts relative to the current directory. If a checkout does
not exist, inspect the GitHub repository instead.

| Component | Local checkout | GitHub |
| --- | --- | --- |
| uni-backend | `../uni-backend`| `canonical/uni-backend` |
| Contracts | `../contracts` | `canonical/contracts` |
| Contracts Terraform plans | `../contracts-terraform-plans` | `canonical/contracts-terraform-plans` |
| uni-backend Terraform plans | `../uni-backend-terraform-plans` | `canonical/uni-backend-terraform-plans` |

## Log schema

Format: JSON.

Key fields: `time`, `level`, `msg`, `error`, `trace_id`, `span_id`,
`request_id`, `path`, `http.method`, `http.statusCode`, `grpc.method`,
`grpc.code`, workflow/activity type, and user/domain IDs.

Domain IDs worth extracting: workflow, order, contract, entitlement, and user
IDs.

## Key metrics

Discover exact names first. Check as available: HTTP volume and error ratio,
latency, readiness, restarts, gRPC failures, database/pool errors, Temporal
pollers and workflow/activity failures, and service-specific counters.

## Deployment discovery

| Workload | Environment | Repository | GitHub environment | Plan path |
| --- | --- | --- | --- | --- |
| Contracts | stg | `canonical/contracts-terraform-plans` | `stg` | `environments/stg/main.tf` |
| Contracts | prod | `canonical/contracts-terraform-plans` | `prod` | `environments/prod/main.tf` |
| uni-backend | stg | `canonical/uni-backend-terraform-plans` | `stg` | `plans/stg/main.tf` |
| uni-backend | prod | `canonical/uni-backend-terraform-plans` | `prod` | `plans/prod/main.tf` |

Revision → source mapping: at the deployed Terraform commit, read the plan file
for the charm channel/revision and any explicitly pinned image resource. Inspect
the deployment Actions run and summary for the applied revision, then map the
charm revision through application release/promotion workflows, tags, release
metadata, or source history.

## Known quirks

- Deployment records in the application repositories have historically been
  missing or obsolete. Use the Terraform plans repositories as the source of
  deployment history.
