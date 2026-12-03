---
name: request-reviewers
description: "Request the best reviewers for a pull request: owners of the touched code, never the author. Then ask for a review in the owning team's Slack channel. Use when a PR needs reviewers, or when asked who should review it."
argument-hint: "[PR number or URL, default: current branch]"
---

# Request Reviewers

Goal: one or two reviewers who own the touched code are requested, and their team is asked once on Slack. Get there without asking, but stay within the task. For example, you may search ownership tools, history and Slack. Never request the author or a bot, and never guess a channel.

1. Skip a PR that is a draft, already has reviewers, or lives in a repo the author owns alone (for example buhond/*).
2. Find the owners of the touched files. Use the ownership tool that the repo's docs or skills name. If there is none, use `CODEOWNERS`. If that is missing too, use the most recent authors of those files, by their host login (for example `gh api 'repos/{owner}/{repo}/commits?path=<file>' --jq '.[].author.login'`).
3. Prefer whoever owns the most of the diff.
4. Request them with the repo's PR tool. If there is none, use `gh pr edit --add-reviewer`.
5. Find the owning team's Slack channel. Use the one the user names. Otherwise, look in the repo's docs or `CODEOWNERS`, or on the team's page in the ownership tool. Otherwise, search Slack for the channel where that team's PRs are already posted. If you can't find one for sure, skip the post.
6. Search that channel for the PR's URL. If it's already posted, stop.
7. Post exactly this line with the Slack tool the session has (MCP or tool gateway). Never add a summary of the PR.

   > :robot_face: Hey, could someone review <{PR URL}|{PR title}> please? :pray:

   Escape the title for Slack: `&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;`, drop `|`.

   If there's no Slack tool, give the user the line and the channel instead.
