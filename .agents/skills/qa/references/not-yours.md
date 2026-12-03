# QA on a PR you don't own

Don't change anything on the PR:

- In the Loop, report each bug instead of fixing it. End the Loop after the first round that finds a bug.
- Don't host any screenshot on `qa-evidence`, and don't touch the PR body.
- Post one PR comment. It lists the commit you tested, the verdict, what you tested, the bugs and how to reproduce them, and the screenshots you hosted. It must contain no secret or real personal data. If the base or default branch has the same security hole, keep it out of the comment and put it only in your report.
- Write the comment to a file outside the checkout. Post it with the repo's PR tool, for example `gh pr comment <PR> --body-file`. If you can't post it, put the comment in your report instead.
