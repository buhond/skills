---
name: to-prd
description: Turn the current conversation into a PRD written to <FEATURE>_PRD.md. Don't interview the user; just pull together what has already been discussed.
disable-model-invocation: true
---

Goal: write a PRD to `<FEATURE>_PRD.md`, built from the conversation and the codebase. Never publish the PRD anywhere else.

Don't interview the user. Pull together what you already know. If something essential is truly missing, note it under Further Notes instead of asking.

## Process

1. If you haven't already, explore the repo to understand the current state of the codebase. Use the project's existing words and conventions throughout the PRD.

2. Write the PRD to `<FEATURE>_PRD.md` at the repository root, using the template below. `<FEATURE>` is a short UPPER_SNAKE_CASE name for the feature (e.g. `USER_SELECT_PRD.md`). If that file already exists, overwrite it (git has the history) and say in your reply that you replaced it.

<prd-template>

# <Feature name>

A one- or two-sentence summary of the feature, so the file makes sense without the conversation.

## Problem Statement

The problem the user faces, from the user's point of view.

## Solution

The solution to the problem, from the user's point of view.

## User Stories

A numbered list of user stories that covers every part of the feature. Each story uses this format:

1. As an <actor>, I want <feature>, so that <benefit>

## Implementation Decisions

The implementation decisions that were made. For example:

- The modules that will be built or changed, and their interfaces
- Architecture decisions
- Schema changes and API contracts
- Technical clarifications from the developer

Do NOT include specific file paths or code snippets, because they go out of date quickly. There is one exception. If a snippet captures a decision more precisely than prose can (a state machine, a schema, a type shape), include the parts that carry the decision inside the related decision.

## Testing & Acceptance

The testing decisions that were made, and what "done" looks like:

- Acceptance criteria: a short list of statements that can be checked. The feature is done when each of them can be observed
- What makes a good test (test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (similar tests in the codebase)

## Out of Scope

The things that this PRD does not cover.

## Further Notes

Any other notes, including open questions or missing information.

</prd-template>
