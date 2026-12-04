---
description: Run all Go checks, then fix the failures
---
Results of the Go checks for this project:

!`for cmd in "go build ./..." "go vet ./..." "staticcheck ./..." "golangci-lint run" "deadcode ./..." "go test -race ./..." "go mod tidy -diff"; do echo "## $cmd"; bin=${cmd%% *}; if command -v "$bin" >/dev/null 2>&1; then sh -c "$cmd" 2>&1 || echo "(exit status: $?)"; else echo "NOT RUN: $bin is not installed"; fi; done`

Do these steps:

1. Fix each failure. Remove the dead code that `deadcode` and `staticcheck`
   (U1000) report.
2. If `go mod tidy -diff` shows a difference, run `go mod tidy`.
3. Run `/check` again until all checks pass.
4. Report the checks that did not run and the reason.
