---
name: no-slop
description: "Find and delete slop, which is code written to look careful rather than because it is needed. Apply when writing or reviewing any code, especially generated code."
---

# No Slop

Goal: no code written to look careful rather than because it is needed. Slop adds lines, hides bugs and buries the code that matters. The fix is almost always to delete it. Never delete a check that something real needs.

Look for these:

- **Checks for things that can't happen.** Examples are null checks on values that are never null, type checks the types already guarantee, and `try` around code that can't throw.
- **Fallbacks that hide bugs.** Examples are `?? ''`, `|| 0`, `except: pass` and a default for data that must exist. Missing data is a bug. Let it fail where it happens.
- **Catch blocks that only log**, then rethrow or carry on.
- **Dead code.** This means unused functions, exports, parameters, variables and imports. It also means flags that are always on and branches that no input reaches.
- **Leftovers.** Examples are debug logs, `console.log`, `print`, placeholder values and `TODO`s with no ticket.
- **Support for callers that no longer exist.** Examples are old aliases, re-exports and deprecated paths. Move the callers, then delete the old path.
- **Vague names.** Examples are `data`, `result`, `info`, `item`, `handle`, `process`, `manager`, `helper` and `utils`. Name what the thing is.
- **Empty structure.** Examples are files that only re-export, `utils` folders of unrelated helpers, interfaces with one implementation and options nobody sets.
- **Tests that only test their mocks.**
