---
name: pr-description
description: Write a short, clear pull request description that says what changed and why, in plain words. Use when opening a PR, or when asked to write, rewrite, or improve a PR description or body.
---

# PR Description

Goal: a junior can follow the description. It says what changed and why. Never claim something you didn't verify; limit evidence claims, including frequency, to recorded samples.

Write three sections in plain words, with 1-3 sentences each:

- `## What` says what this PR changes. Describe the behavior, not the diff. The reviewer can read the code.
- `## Why` says what problem it solves.
- `## Notes for the reviewer` is only for a real trade-off, a risky spot, or a manual test step. Otherwise leave it out.

Find the why yourself, without asking the user. Look at the linked issue, the conversation and `git log`. If it is still unclear, write your best reading and say that it is your reading.

Assign a new PR to the thread's owner, who is the user who asked for the work. Don't assign the commit author, a bot, or someone else named in the request. If you can't tell who the owner is, find their login, or assign them, leave the PR unassigned and say so.

Update an existing PR with `gh pr edit --body-file`.
