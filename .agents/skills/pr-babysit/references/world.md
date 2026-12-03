# shop/world specifics

- **Worktree:** A World tree takes tens of GB. Check free disk first (`df -g`), and stop if less than 20 GB is free.
- **Logs out of reach** (for example `wcb_build`): Run `devx ci status --pr=<n> --details --json`. It saves each failed node's log to a local file (`log_evidence[].file.path`).
- **CI command:** `devx ci status --pr=<n>` shows the current head's build. If there is none, run `devx ci run --pr=<n> -n`. Add `--full` for full CI, or `--retry` to re-run only the failed checks. For an infra failure, try `--retry` first. Never click Delta's "Trigger CI" or "Trigger full CI" buttons.
- **Draft:** When the readiness rules in SKILL.md allow it, mark your own draft ready with `dt pr ready <n>`.
- **Binks:** If the check is pending, stale or stuck, run `devx binks --json review diagnose <PR>`. Then run `devx binks review reconcile <PR>` or `devx binks review run <PR-URL> --expect-head <full SHA>`.
  - Never run `binks check pass`. That's the user's call.
  - On a stack whose parent still moves, never request a review on an in-between head. A red check from `automatic_review_limit_reached` is fine. Wait until the stack's lead says the heads are frozen. Then start at most one manual `review run`, never one per merge push.
  - A `review run` with outcome `no_op` (trigger_pending) can vanish from `review list`. If it is gone on the next wake, run it again.
- **Stack headers** list only the native stack. Check it with `gh api repos/<owner>/<repo>/pulls/<n> --jq .stack`.
