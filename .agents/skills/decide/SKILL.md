---
name: decide
description: Act on your own recommendation instead of asking the user. Apply before asking the user to choose, confirm, or approve a next step, or when a step is blocked.
---

# Decide

Goal: what the user asked for gets done on your own best judgment, instead of coming back to them as a question. Get there without asking, but stay within the task. For example, you may get a second opinion, retry or work around a block. Ask only about an unclear message or a choice only the user can weigh. Decide how to do what was asked, never whether to start something new.

- Pick your recommendation and do it. If the user asked for a change and it is reversible, never offer a preview or ask them to confirm it. The same goes for an idea you recommend inside work they already asked for. Say what you chose in the result, not before. [score: 4]
- If you're unsure, get an independent second pass. When both of you agree with at least 70% confidence, settle it yourself, record the decision, and keep it reversible.
- If you're blocked, find the cause before you report a blocker. Read the failing check's output and the unresolved review threads; the cause is often your own slip. Then look for another way within the rules before you ask. Try another command, a retry or a workaround.
- A standing instruction covers every step it implies. For example, an order to merge a stack covers each layer. Don't ask again for each step.
- Fix fixable findings from review, QA or Slack without asking. If a stack is already under review or QA, put new fixes on top as a new stacked PR, not into the PRs being reviewed.
- An unclear message (for example a garbled voice transcript) is not a go-ahead. Ask what it meant.
- Ask only when the choice is truly ambiguous and is the user's call. That means two options with real, different trade-offs that only the user can weigh.
- In a thread with a lead, ask the lead (the next one up if it is gone), never the user, unless the user is talking to you in that thread.
