---
name: pr-babysit
description: 'Keep an open pull request green until it merges. Fix CI and conflicts, and answer every review comment. Use right after opening a PR, or when asked to babysit, watch, shepherd, or "get this PR merged".'
argument-hint: '[PR number or URL, default: current branch] [interval, default 10m] [ready] [merge]'
---

# PR Babysit

Goal: every review comment is answered (fixed or declined) and the PR is green. Get there without asking, but stay within the task. For example, you may fix code or re-run CI. Ask only where a step says to. Never cheat: don't bypass or skip checks, loosen tests or merge as admin.

## Setup

- **Tool:** Use the repo's PR tool (e.g. `dt`, `gt`; read its `--help`), else MCP or gateway tools, else `gh`. Push, sync and merge through it. On shop/world, also read `references/world.md`.
- **Options:** With `ready`, you may mark a completed draft ready. Without it, leave it a draft. With `merge`, you may merge. Without it, merge only if the user asks.
- **Watch:** Watch until the PR merges or closes, or the user says stop. Find the PR once and check it now. Then check on each PR event the harness delivers (CI, comment, review, base push). With no events, check every interval via its scheduler; with no scheduler, end the turn. Never `sleep` or poll in a shell; it blocks the turn.

## Each check

First, run `bb supr status`. If every Auto box is off, stop work on the PR and do nothing on it: no fixes, reviews, or asks for reviewers or on Slack. If the PR is your own draft and its CI requires a ready PR to start, mark it ready to start CI. Otherwise follow the completion and authorization gates in `references/ready-and-merge.md`. An order below can override this.

1. **Base**: On a conflict, a base package-version change, or a host-required up-to-date branch, sync the PR's own base as `references/branches.md` says. On a stack the host restacks (for example Delta), merge `origin/<parent>` into the PR's own branch, resolve the conflicts, run the affected tests, then plain `git push`; never restack or force-push.
2. **CI**: Read the failing logs and annotations, fix the root cause, and push. If you can't reach the logs, or a failure repeats on the same head, run the pipeline's exact local tasks, formatter included, before you call it flaky. A failure on every new head is real. An unrelated flaky or infra failure gets re-triggered up to 3 times, one interval apart; after that, treat it as real. If only a parent's merge can clear it, wait.
   - Preserve the original validation scope after fixes and parent merges: run every required workspace gate and full plugin suite at the actual committed, published head; affected tests alone do not satisfy a full-suite gate.
   - No build on the head? Start one at once, even while waiting on a parent. Never report "waits on CI" unless a build is running.
   - If a required review bot never posts, re-trigger it yourself (re-request it, or rerun its job). Never ask the user.
3. **Comments**: Read every comment whose latest reply isn't yours: inline, review bodies and summaries, top-level, and bots. A prior agent's explanation does not replace your outcome reply when the host still counts the comment as waiting; check top-level conversations as well as inline threads. Post only the outcome: `Agreed, fixed in <SHA>` or `Declined because <reason>`. Never post acknowledgements, promises, hand-offs or progress. If a fix is still pending or is impossible, leave the thread open without a reply. Report an impossible fix as a blocker.
   - If it's a true improvement, even a nit or cosmetic, fix it, push, and reply with the commit SHA after checking that it holds the fix. Then resolve the thread. [score: 2]
   - If it's wrong or worse, check the source first. Reply with a short, polite reason. Resolve the thread if a bot wrote it; leave it open if a person did.
   - If you're unsure, act on your own recommendation and name your choice in the reply.

   Then re-request review from the commenters.
4. **Approval and merge**: Follow `references/ready-and-merge.md`.

## Guardrails

- A parent or the user may order you to keep the PR draft, or to only fix CI and comments. That order beats everything, Supr included. Don't mark the PR ready, merge it or merge its base until they say so.
- Never ask the user unless the step is wild (destructive, irreversible, or a real product call): then once, in one line with your recommendation, and carry on with the rest.
- Before any status or blocker, read the live state (current-head checks, unresolved threads), never old messages or relays.
- Work, push and stack only as `references/branches.md` says.
- If a fix still fails three checks later, try another one. Do anything that unblocks the PR without destroying work or skipping a check. Report a blocker once, only when it's outside your control after trying everything. Say what you tried, and keep checking. Waiting on CI or reviewers is not a blocker. Some gates wait on a person, like a fork's workflow run, `/ok-to-test` or a deploy approval. Never approve, label or comment to get past one; treat it as a missing human review.
