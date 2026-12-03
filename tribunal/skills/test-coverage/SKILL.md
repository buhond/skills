---
name: test-coverage
description: "Every critical changed behavior has one useful test that fails without it, and no more. Apply when writing or reviewing a change in behavior and its tests."
---

# Test Coverage

Goal: every critical changed behavior has one test that fails without the change, and no more. Tests cost CI time, just like code. Never trust a test you haven't seen fail.

- **A change to the critical path with no test is a blocker.**
- **Test only the critical path.** Write one test for each behavior that matters. Report a test that duplicates another, checks markup or copy, or guards nothing likely to break, and delete it.
- **Prefer extending an existing test** over adding a new one.
- **Test what callers see.** That means return values, errors, and what gets saved or sent. Don't test private helpers or call order.
- **The break test:** break the code on purpose. If the test still passes, it proves nothing.
  - Temporarily revert only the implementation fix to how it was at the PR's merge base. Keep the regression test and any unrelated edits. Check that the fix is gone, run the test, then restore the exact original implementation. `git diff <file>` and `git checkout <file>` only undo unstaged edits. They don't undo staged or committed fixes. Never use `git stash`. Every worktree of the clone shares the same stash, so `pop` can apply another agent's stash.
- **The refactor test:** rewrite the insides without changing the behavior. If the test fails, it is tied to the implementation.
- **Cover the edge cases that can really happen.** These are empty input, boundaries, invalid input and the error path.
- **Mock only what you don't own.** That means the network, the clock and third parties. If you mock your own code, you are testing the mock. Match SDK event fixtures to a real producer or existing consumer, not a guessed payload.
- **Keep tests deterministic.** Use no sleeps and no real time. Tests must not depend on their order or share state.
