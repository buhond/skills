# Ready and merge

- Except when its CI requires a ready PR to start, mark a draft ready only after CI passes, conflicts are clear, every review thread is answered, and no other process is still pushing. With `ready` or explicit user authorization, mark it ready; otherwise leave it a draft.

- If the PR has no human approval (as the host counts it), tell the user once whom to ask: the human reviewers already on it, else follow request-reviewers.
- Once it's approved, green (every check passed on the head), conflict-free and every thread is answered, `merge` merges it. Never use `--admin`, `--no-verify` or another bypass. Without `merge`, tell the user once that it's ready.
