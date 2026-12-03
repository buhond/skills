# Worktree, base, stacks and pushes

- Use one worktree per PR for the whole run, on the PR's head branch synced from the remote. Never work in the user's checkout, and never make extra trees (for example a `-fix` copy).
- Before editing, check that `git diff HEAD` is empty for the PR's files: a broken checkout or stale `index.lock` can leave old content that your commit then reverts. Before pushing, check that `git show --stat HEAD` lists only your files.

## Syncing the base

Merge the PR's own base into its branch only in these cases:

- There is a conflict.
- The base changed the package version (for example `package.json` `version`). Re-apply the PR's bump on top of the base's version with the repo's version command.
- The host requires an up-to-date branch, and nothing else blocks the merge.

Keep the intent of both sides, run the affected tests, and push. Being behind is not a reason on its own. Never sync while head CI is still running.

- The base is the PR's own base branch. On a stacked PR, that is its parent's branch, never `main`.
- Some hosts restack for you (for example Delta). On such a stack, merge the parent as SKILL.md says. Never restack, because that rewrites every layer.
- The host may say the PR conflicts while the base's head is already an ancestor and `git merge-tree --write-tree <base> <head>` is clean. Then the host's status is stale. Report it and wait. Never push an empty commit to nudge it, because each push restarts CI and review for every PR above.
- Parents move between checks. So before you say "restacked" or "contains parent", re-fetch the parent and rerun `git merge-base --is-ancestor <parent head> <head>`. Name the parent SHA you checked.
- Stack headers belong to the stack's owner. Keep their exact format, and don't add position, Before or Next fields. Report a header that lists PRs outside the native stack.

## Pushing

- Before every push, run the checks CI runs, typecheck included. If the typecheck runner is killed for using too much memory, run `node_modules/.bin/tsc -p . --noEmit` instead. A type error left for CI blocks every PR stacked above.
- Push only changes in the PR's scope, and only to the PR's branch. So don't use `dt submit --stack`.
- Never rebase or force-push the PR's branch, even when its base is stale. To sync, fetch the PR's actual base branch and run `git merge origin/<base-branch>` on it, then do a plain push.
- Never rebase or push a parent PR's branch, even onto `main`. That rewrites the commits that every PR above carries. Ask its owner instead.
- Others may push too, for example another agent. Integrate their pushes with `git pull --no-rebase` (or rebase only your own unpushed commits), then push. Never overwrite or drop their commits.
- An owner may keep implementation and pushes for themselves. Then inspect CI and reviews read-only, and report true fixes to the owner. Never edit, commit or push to their branch, and don't send relays that only say nothing changed.
- Before a sole-owner integration, hold every delegated writer and confirm any in-flight pushes have finished before fetching the head and merging.
