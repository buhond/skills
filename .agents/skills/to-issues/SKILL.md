---
name: to-issues
description: Break a plan, spec, or PRD into issues that can each be picked up independently, and write them to <FEATURE>_ISSUES.md. Each issue is a tracer-bullet vertical slice.
disable-model-invocation: true
---

Goal: the plan is broken into vertical slices (tracer bullets) that the user approved. Each slice can be picked up on its own. The slices are written to `<FEATURE>_ISSUES.md`. Never publish the issues anywhere else.

## Process

### 1. Gather context

Work from whatever is already in the conversation. If the user passes a file path as an argument (e.g. `USER_SELECT_PRD.md`), read it. If nothing was provided, look for a `*_PRD.md` at the repository root that matches the feature being discussed. If it's unclear which one, ask.

### 2. Explore the codebase

If you have not explored the codebase yet, do so to understand the current state of the code. Issue titles and descriptions should use the project's existing words and conventions.

Look for chances to prefactor the code so the implementation is easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the plan into **tracer bullet** issues. Each issue is a thin vertical slice that cuts through ALL integration layers from end to end. It is NOT a horizontal slice of one layer.

- Each slice delivers a narrow but COMPLETE path through every layer (e.g. schema, API, UI, tests)
- A finished slice can be demoed or verified on its own
- Any prefactoring should be its own slice, done first

### 4. Check the breakdown with the user

Show the proposed breakdown as a numbered list. For each slice, show its title, what blocks it (if anything), and which user stories it covers (if the source material has them).

Ask the user:

- Is the size of each slice right? (too big / too small)
- Are the dependencies correct?
- Should any slices be merged or split further?

Keep revising until the user approves the breakdown.

### 5. Write the issues to a file

Write the approved slices to `<FEATURE>_ISSUES.md` at the repository root. Put them in dependency order, with blockers first, and use the template below for each. `<FEATURE>` is a short UPPER_SNAKE_CASE name for the feature (e.g. `USER_SELECT_ISSUES.md`). If the source is a `<FEATURE>_PRD.md`, reuse its feature name. Number the issues and refer to blockers by number.

Start the file with a header. It has a `# <Feature name>` title, a one-line summary, and a pointer to the source document (e.g. `USER_SELECT_PRD.md`) if there is one. If the file already exists, overwrite it (git has the history) and say in your reply that you replaced it.

<issue-template>

## Issue <number>: <title>

Status: open

### What to build

A short description of this vertical slice. Describe the end-to-end behavior, not the implementation layer by layer.

Do NOT include specific file paths or code snippets, because they go out of date quickly. There is one exception. If a snippet captures a decision more precisely than prose can (a state machine, a schema, a type shape), include the parts that carry the decision here.

### Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

### Blocked by

- Issue <number>, or "None — can start immediately"

</issue-template>

Each issue starts with `Status: open`. Whoever picks up an issue changes it to `in progress`, then to `done`.
