---
name: tribunal
description: "Review a diff with one subagent per rule, check the findings, then fix the code until a run finds nothing left to fix. Use when asked to review code, a diff or a PR, for feedback on code quality or design, or as a quality gate before merge."
argument-hint: "[max cycles, default 3]"
---

# Tribunal

Goal: clean code, not a list of findings. Keep fixing until a run finds nothing left, unless Ownership says to review only. Get there without asking the user anything, but stay within the task. For example, you may restart a reviewer that died or cover a rule yourself. Never fake a pass.

## Rules

Each rule is a sibling skill at `../<rule>/SKILL.md`. The rules are kiss, no-slop, no-comments, clarity, single-responsibility, dry, prior-art, folder-structure, state-ownership, type-safety (typed code only), error-handling, correctness, blast-radius, security, performance, test-coverage and design-system (UI code only).

- **Strong tier:** correctness, blast-radius, security, performance, and every verifier. Use your strongest subagent at its highest reasoning level (in omp, `task` at high). Never use a fast one.
- **Fast tier:** all other rules. Use a fast, cheap, read-only subagent (in omp, `scout`); otherwise use the default.
- **Verify majors:** kiss, no-slop, dry, single-responsibility, performance.
- If you have no subagent tool, use anything that starts separate sessions and returns their results within your turn, and fix everything yourself. Never use a background run whose results arrive after your turn ends (for example, River's `start_workflow`): you would end the turn waiting, and Supr unchecks Review. Put the diff in the prompt if those sessions can't see your checkout. If nothing can start sessions, play each subagent yourself, one at a time, using `references/prompts.md`.

## Ownership

Find the open PR. If the branch has an upstream, look it up by branch (for example `gh pr view --json number,state,author,assignees,headRefOid`). Otherwise, look it up by head commit (for example `gh pr list --state open --search <sha>`). Use its number from then on. The PR is yours if your PR-tool login (for example `gh api user --jq .login`) is its author or an assignee, or if the user told you to change it anyway. A login that many agent sessions share never makes you the author. If the lookup fails, treat the PR as not yours and name the failure in your report. On a branch with no upstream, a failed lookup means there is no PR.

If there is no PR, or it's yours, run the Cycle. If it's not yours, review only, as `references/review-only.md` says.

## Cycle

1. **Scope.** Commit any pending work. Reviewers read `git diff <base>...HEAD`. Fetch `<base>` first: the PR's base (`origin/<baseRefName>`), or else the remote's default branch.
2. **Intent.** Write a paragraph on the change's purpose, from the PR description, commits and code. Say whether it should change behavior.
3. **Review.** Run all rules at once, each on its tier, with the Scope and Reviewer prompts. A reviewer may die, answer without the JSON, or say `unavailable`. Restart it once; if it fails again, its rule is unreviewed. Drop findings that have no `evidence`.
4. **Verify** each blocker, and each major from a verify-majors rule. Start as soon as its reviewer replies. Use a fresh verifier with the Scope and Verify prompts. Drop what the verifier refutes. If a verifier dies twice, its finding is unverified.
5. **Group** findings that one fix solves under the most severe one. Sharing a file or topic isn't enough.
6. **Decide** each finding yourself. Fix every real improvement, including nits and cosmetic ones. Decline, with a one-line reason, only findings that are wrong or would make things worse. That means input that can't happen (check the real callers), an abstraction nothing needs yet, or taste with no real problem shown. Other code doing the same thing is no reason to decline when the finding's rule says the repo's habit doesn't count. If a finding goes against the intent, or makes no sense under any intent, leave it open with your recommendation. When fixes conflict, the winner goes in this order: correctness, security, test-coverage, blast-radius, performance. After that, less code wins.
7. **Fix.** Give each group whose files no other group touches its own subagent, all at once. Fix the rest yourself. A verifier's failing test becomes the regression test. Run the tests and type check once, fix what broke, and commit. Never push; whoever started the run decides that.

Then repeat from step 3. Run the strong tier on the whole range. Run the fast tier on the files your fixes changed; a rule that hasn't seen the whole range yet gets the whole range. Pass everything declined or left open as `{declined}`. Keep your version if a finding reverses your fix or repeats a decline that still holds. Stop when a run reviews every rule and finds nothing to apply, or at the cycle cap (the argument, default 3).

Never end a turn while subagents are running. Supr reads that as a lost run and unchecks Review. An ended turn or an empty reviewer file is not a verdict. Resume, collect or cover every rule, then report.

## Verdict and report

The verdict is **fail** if the last run left a blocker unfixed, a rule unreviewed or a finding unverified. Otherwise it is **pass**. Report one sentence, like `Verdict: **pass**. 5 applied, 2 declined, 1 open.` Then add a table of applied findings with the columns Finding (as `**severity** · tldr`), Rule and Fix, most severe first. Then list open findings with your recommendation, unreviewed rules and unverified findings. Report nothing else.
