# Screenshots in the PR body

## Hosting

Host the screenshots where the repo's docs say. If they say nothing, choose by the host of the `origin` remote. That remote also gives you `<owner>` and `<repo>`.

- **Delta**: use it if `dt auth status` says you are logged in to that host. Upload each shot with `curl -fsS -X POST -H "Authorization: Bearer $(dt auth token)" -H "Content-Type: image/png" --data-binary @<path> "https://<origin host>/<owner>/<repo>/api/assets?name=<PR number>-<short SHA tested>-<slug>.png"`. `<slug>` holds only letters, digits and dashes. Link the `url` it returns. Send the token only to that host.
- **GitHub**: use it if the host is `github.com`. Commit the shots under `<PR number>/` on the orphan branch `qa-evidence`. Do it from a separate worktree, never the PR's checkout. Put `[skip ci]` in the commit message, and push. If the push is rejected, rebase and push again. Link each shot as `https://github.com/<owner>/<repo>/raw/<SHA of that commit>/<PR number>/<file>.png`, so a later run can't change it.

Some screenshots can't be hosted. That happens on any other host, when an upload or push fails, or when the response has no `url`. Keep those out of the PR body, and list their paths in your report instead.

## The QA section

Fetch the current PR body. Delete any `## QA` section that an earlier run added. Delete its heading, its commit line, its bullets and its screenshots, plus the `---` directly above it, if there is one. Keep everything else, including screenshots that others added.

Then end the body with a blank line, `---` and a `## QA` section. In it, give the commit you tested and a few bullets on what you tested. Then add a Before and After table with one row per pair. Show each hosted screenshot as `![<caption>](<url>)`. If every pair was dropped as identical, write one bullet saying so instead of the table.
