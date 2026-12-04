# Team: TEAM_NAME

<!-- markdownlint-disable MD013 -->
<!--
Copy this file to references/teams/<team-slug>.md and fill it in. Files whose
names start with "_" are ignored during team resolution. Delete sections that
do not apply rather than leaving placeholders.
-->

Aliases: team name, product names, service names, and anything users might say

## Environments

Use whatever environment names the team uses (for example dev, qa, stg, prod).

| Environment | Model | Workload |
| --- | --- | --- |
| stg | `stg-example` | example |
| prod | `prod-example` | example |

## Topology

Request path: ingress → example-api → dependency → database

Related models to search together: `{env}-example`, `{env}-example-db`

Cross-team dependencies: `other-team` (see `other-team.md`), or none

## Source repositories

| Component | Local checkout | GitHub |
| --- | --- | --- |
| example | `../example` | `canonical/example` |

## Log schema

Format: JSON | logfmt | plain text

Key fields: `trace_id`, `request_id`, `path`, `status`, ...

Domain IDs worth extracting: ...

## Key metrics

- `example_metric_name` — what it shows

## Deployment discovery

| Workload | Environment | Repository | GitHub environment | Plan path |
| --- | --- | --- | --- | --- |
| example | stg | `canonical/example-terraform-plans` | `stg` | `plans/stg/main.tf` |

Revision → source mapping: how a deployed charm/image revision maps to a source
commit.

## Known quirks

- Anything an investigator would otherwise get wrong.
