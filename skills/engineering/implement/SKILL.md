---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

**When tdd is not invoked** (see `tdd` description for the gate), the default path is:
1. Run the relevant existing tests for the changed area before and after the edit.
2. If the changed seam has **no existing test coverage**, add **one minimal regression test** targeting that seam. It does not need to be written red-first; it just needs to fail if the behavior regresses.
3. If adding a test is clearly disproportionate to the change (pure config, styling, scaffolding), mark the ticket `no-regression-hook` and state the reason in the commit or PR body.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review all commits made in this session. Commit any fixes on top.
