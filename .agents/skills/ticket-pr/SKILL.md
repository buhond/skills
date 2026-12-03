---
name: ticket-pr
description: "Create an issue and a matching PR. Default to GitHub Issues: `#<issue number> - <title>`"
---

# Ticket PR

Goal: there is one issue that says what the change achieves and why, plus its matching PR. Both are published through the repository's normal workflow. Never publish unless the user asked you to. Never make up an issue key, and never create a duplicate issue or PR.

## Workflow

1. Define the scope of the change.
   - Run `git status` and diff against `origin/main` to see all local work.
   - List the exact files that belong to this change. Set everything else aside.
2. Find or create the issue.
   - If an issue or PR already exists for the same change, reuse it.
   - If the repository's issue system and key format are clear, use them. Otherwise, create a GitHub Issue.
   - In the issue, clearly describe what we're trying to achieve and why. Describe the goal, not the implementation.
   - Assign a new issue to the thread's owner, who is the user who asked for the work. Don't assign the commit author, a bot, or someone else named in the request. If you can't tell who the owner is, find their login, or assign them, leave the issue unassigned and say so in your reply.
3. Publish the PR.
   - Stage only the files in scope, by path. Never use `git add -A` or `git add .`. Leave local changes that were already there uncommitted.
   - Start the PR title with the issue key. For GitHub, use `#<issue number> - <title>`.
   - Write the PR description as the pr-description skill says.
   - Assign a new PR to the thread's owner in the same way.

Keep a PR under about 500 lines. Split a larger change by functionality.

Write the issue description in words simple enough for a five-year-old.
