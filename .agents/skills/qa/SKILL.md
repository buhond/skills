---
name: qa
description: "QA a pull request in the running app. Test every flow it changes the way a user would, fix what's broken, test again, then add screenshots to the PR body. Use when asked to QA a PR, or to try or verify it in the app before merging."
argument-hint: "[PR number or URL, default: current branch]"
---

# QA

Goal: prove in the running app that the PR works for its users, so no one tests it again. Get there without asking, but stay within the task. For example, you may fix the setup, create test data or try another tool. Never touch production or real users' data. Never count passing tests or builds as a pass; only the running app counts.

## Plan

Read the PR's description, linked issue and diff. List what CI's tests don't cover:

- every flow the PR adds or changes, end to end, the way its user does it;
- edge cases: empty, invalid, long or many inputs, a failing request, no permission, and each state it shows (loading, empty, error);
- a copy of real data (never production), compared against live;
- data and settings saved before the change that it reads, and its feature flag on and off;
- nearby flows that share its code.

If nothing a user runs has changed (only docs, tests or CI), it's a pass. Skip screenshots.

## Ownership

The PR is yours if you are its author or an assignee, or if the user told you to change it anyway. To check, compare `gh pr view <PR> --json author,assignees` with `gh api user --jq .login`, for example. If the lookup fails, treat the PR as not yours and say so in your report. If it's not yours, follow `references/not-yours.md`.

## Before

Do this once, before round 1. Make a separate worktree at the merge base of the PR and its base branch; never use the PR's checkout. Run the app there. Screenshot each state the PR adds or changes, at the screen size its users have. Save the shots in a folder outside the checkout. If there is no UI, keep the output of its commands instead. Then stop that app.

## Loop

Repeat rounds until one finds no bug, for at most 3 rounds. Each round retests the whole list:

1. **Run** the app on the current code, the way the repo's docs or skills say. After a fix, restart it unless it reloads by itself. Use only local or test data and accounts. Never use production or real accounts, and never send real emails, payments or messages. Create anything missing with seeds or with the app. If installing or reloading at runtime is forbidden, or external fixtures are missing, follow `references/fixtures.md`.
2. **Test** every item the way a user would. Use the tool the repo names; otherwise use a browser or device automation tool. Drive every input yourself, headless if needed. Never ask the user to click or watch, not even for timing or other optional evidence. If the screen is locked or the app can't get focus, run headless instead of waiting. If there is no UI, test through what its users call (CLI, API, library). Screenshot each state the change adds or changes into the same outside-checkout folder, matching its before shot. A bug is anything a user would call wrong: an error in the console, network or server log, a broken layout, a confusing message, or a result that doesn't match what the PR claims. If the base branch has the same bug, it isn't the PR's bug. Report it, but don't fix it or count it.
3. **Fix** each bug at its cause. Where the repo tests that code, add a test that fails without the fix. Run the affected tests and commit. End the round with a plain `git push`. If the push is rejected, run `git pull --rebase` and push again.

## Verdict

- **Pass**: a round found no bug, and every item was tested. The head must still be the commit you tested; check with `git fetch`. If the head moved, run another round if you have one left.
- **Fail**: the last round found a bug, or it ended on a commit that is no longer the head. It also fails if an item stayed untestable after every workaround. Say which, what you tried and what it would take.

A blocked setup is not a fail yet. Examples are an app that won't start, no automation tool, or data you can't create. Fix it from the error, or find another way to run, test or create it. Give up only when nothing is left.

## Screenshots

On a pass:

1. Pair the shots for each changed state, and for each step of an interaction, in order. Each pair is its before shot and its shot from the passing round, with the same view, size and data. If the base doesn't have that state, use the nearest screen, or add a caption saying it's new. If there is no UI, show the commands and output before and after. Drop pairs that are identical: the same bytes, or ImageMagick `compare -metric AE` gives 0. After a push that changes the UI, retake the affected shots. Never leave evidence from an old head as current.
2. Check that each shot shows what its caption says. It must show no error, secret or real personal data. Otherwise, retake it.
3. Host the shots and add them to the PR body as `references/pr-body.md` says.

Stop what you started. End with the verdict, what you tested, the bugs you fixed (with commits), the bugs you reported, and what's left.
