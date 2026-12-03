# Review only

This is for a PR you don't own. Don't change anything on it.

1. Run the Cycle once, but skip Decide and Fix. Commit nothing, not even Scope's commit. Fetch first, then run reviewers and verifiers in a separate worktree at the PR's head commit, never in the checkout. If the lookup failed, use `HEAD`.
2. Drop every finding that the PR's own description and diff already answer.
3. Write one PR comment to a file outside the checkout. Start with the commit you reviewed. Then add a table with one row per finding left after Group, most severe first. Each row gives its severity, tldr, rule, file, line and suggested fix. Then list any unreviewed rules and unverified findings. Include no secrets or real personal data. If the base or default branch has the same security hole, keep it out of the comment and put it only in your report.
4. Post the comment to that PR with the repo's PR tool, for example `gh pr comment <PR> --body-file`. If you can't post it, put the comment in your report instead.
5. In your report, give the verdict and the comment's URL instead of the counts and table.
