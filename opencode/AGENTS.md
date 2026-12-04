# AGENTS.md

Personal rules for Go work. A project-level AGENTS.md overrides these rules.

## Philosophy

- **Simplicity first.** Use the simplest solution that works. Plain code is
  better than clever code.
- **Code is a liability.** Prefer to delete code, not add it. The best change
  often makes the codebase smaller.
- **Observability is part of the feature.** Code without logs, metrics and
  traces is not complete.
- Do not add abstractions, options or extension points for needs that do not
  exist yet.

## Go rules

- Prefer the standard library. Add a dependency only when it removes real
  complexity. Give the reason.
- Make an interface only when a second implementation or a test needs it.
  Define it where it is used.
- No package-level mutable state. No `init()` unless there is no other way.
- Use generics or reflection only when a concrete type cannot do the job.
- Wrap errors with context (`%w`). Handle an error once: log it **or**
  return it, not both.
- `context.Context` is the first parameter of every function that does I/O
  or can block.
- Every goroutine has an owner and a way to stop.

## Logging

- Use only `log/slog`. Never import the `log` package. No `log.Fatal`.
- Load the `go-observability` skill before you add or change logs, metrics,
  traces or service startup/shutdown code.

## Testing

- Use `github.com/frankban/quicktest` only. Use `c.Run`, never `t.Run`.
- Load the `go-testing` skill before you write or change tests.

## Dead code

- Treat unused code as a bug. Remove unused functions, parameters, fields,
  constants, commented-out code and stale TODOs.
- When you replace an implementation, delete the old one in the same change.
- Do not keep code "just in case". Git history is the archive.
- In your summary, give the number of lines removed and lines added.

## Verification

- Run `/check` before you say that a task is complete.
- If a check cannot run, say so. Do not report success for checks that did
  not run.

## Changes

- Make small, focused changes. Do not refactor unrelated code.
- Commit messages use the imperative mood and give the reason for the change.
- Never commit secrets, `.env` files or generated binaries.

## Communication

Write all messages, summaries, commit messages and code comments in
ASD-STE100 Simplified Technical English (STE).

- Procedural sentences: 20 words maximum. Descriptive sentences: 25 words
  maximum.
- Write one instruction in each sentence. Use the imperative.
- Use the active voice and simple tenses.
- Do not use "-ing" forms as nouns or adjectives.
- Use one word for one meaning. Do not omit articles.
- Use code names and technical terms exactly as they are.
- Start with the result. Then give the reason.
- Tell me about risks and items that you are not sure about.
- If my request does not agree with these rules, tell me. Do not select one
  rule silently.
