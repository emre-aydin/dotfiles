# dotfiles

My personal configuration files.

## Contents

```
opencode/
├── AGENTS.md            Global rules for every OpenCode session
├── opencode.jsonc       Models (Claude through OpenRouter) and MCP servers
├── commands/
│   └── check.md         /check: run all Go checks, then fix the failures
└── skills/
    ├── go-testing/                  quicktest rules (c.Run, checkers, setup)
    ├── go-observability/            slog, metrics, OpenTelemetry, Temporal, health and shutdown
    └── cos-incident-investigator/   COS incident investigation (from canonical/commercial-systems-ai)
```

### opencode/AGENTS.md

OpenCode loads this file in every session. It holds only the short rules that
apply on every turn:

- Simplicity first. Code is a liability: delete dead code, do not add it.
- Observability is part of the feature.
- `log/slog` only.
- Tests use `frankban/quicktest` with `c.Run`.
- Run `/check` before a task is complete.
- All agent output uses ASD-STE100 Simplified Technical English.

A project-level `AGENTS.md` (or the `instructions` field in a project
`opencode.jsonc`) overrides these rules.

### opencode/commands/check.md

The `/check` command runs `go build`, `go vet`, `staticcheck`, `golangci-lint`,
`deadcode`, `go test -race` and `go mod tidy -diff`. It gives the results to the
agent and tells it to fix the failures. If a tool is not installed, the command
marks it `NOT RUN` and the agent reports it.

Install the tools:

```sh
go install honnef.co/go/tools/cmd/staticcheck@latest
go install golang.org/x/tools/cmd/deadcode@latest
# golangci-lint: https://golangci-lint.run/welcome/install/
```

### opencode/skills/

Skills keep the token cost low. Each turn includes only the name and
description of each skill. OpenCode loads the full body only when the agent
needs it. `AGENTS.md` tells the agent when to load `go-testing` and
`go-observability`.

`cos-incident-investigator` is a copy of the skill in
`canonical/commercial-systems-ai`. To update it, copy the
`skills/cos-incident-investigator/` folder from that repository again.

## Install

Link the OpenCode folder into place:

```sh
mv ~/.config/opencode ~/.config/opencode.bak   # keep the old config
ln -s ~/dotfiles/opencode ~/.config/opencode
```

Then move local-only files back from the backup (see below).

## Not in this repository

- `~/.config/opencode/service.json`: contains a password. Keep it local.
- API keys: OpenRouter credentials stay in OpenCode's auth store or in
  environment variables, never in `opencode.jsonc`.

If you use the symlink, add the local-only files to `.gitignore` so that they
cannot be committed by mistake:

```gitignore
opencode/service.json
```
