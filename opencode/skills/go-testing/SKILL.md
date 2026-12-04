---
name: go-testing
description: Go test rules with frankban/quicktest. Use before you write or change Go tests.
---

# Go testing with quicktest

## Library

- Use `github.com/frankban/quicktest`, imported as `qt`.
- Do not use testify, gomock or other assertion or mock libraries.
- Do not use `github.com/go-quicktest/qt`. It has a different API and no
  `c.Run`.

## Structure

- Start each test with `c := qt.New(t)`.
- Use `c.Run` for subtests. Never use `t.Run`. Subtest functions take `*qt.C`.
- Write table-driven tests:

```go
func TestParse(t *testing.T) {
	c := qt.New(t)
	tests := []struct {
		name    string
		in      string
		want    Config
		wantErr string
	}{
		// ...
	}
	for _, tt := range tests {
		c.Run(tt.name, func(c *qt.C) {
			got, err := Parse(tt.in)
			if tt.wantErr != "" {
				c.Assert(err, qt.ErrorMatches, tt.wantErr)
				return
			}
			c.Assert(err, qt.IsNil)
			c.Assert(got, qt.DeepEquals, tt.want)
		})
	}
}
```

## Assertions

- Use `c.Assert` when the test cannot continue after a failure.
- Use `c.Check` for independent checks that must all report.
- Use the correct checker: `qt.Equals`, `qt.DeepEquals`, `qt.IsNil`,
  `qt.IsNotNil`, `qt.ErrorMatches`, `qt.ErrorIs`, `qt.ErrorAs`, `qt.HasLen`,
  `qt.Contains`, `qt.CmpEquals` (with `cmp` options).
- Add a comment argument when the failure is not clear:
  `c.Assert(n, qt.Equals, 3, qt.Commentf("input %q", in))`.

## Setup

- Use `c.Setenv`, `c.Patch`, `c.Cleanup` and `c.TempDir`.
- Use `c.Context()` for a context that stops at the end of the test.

## Rules

- Test behaviour through the public API. Do not test private details.
- Prefer real implementations and small hand-written fakes to mocks.
- Tests must be deterministic. Do not use sleeps for synchronisation. Do not
  depend on map order or wall-clock time.
- A bug fix has a test that fails without the fix.
- Run tests with `-race`.
