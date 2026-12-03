---
name: clarity
description: "Make code read top to bottom, once. Apply when writing or reviewing names, conditions, nesting, function size or control flow."
---

# Clarity

Goal: code reads top to bottom, once. Never make a reader scroll back or open another file to learn what a value holds. Each time you do is a finding.

Flag:

- **Names that don't say what the thing is.** Name booleans as yes/no questions, like `isReady` or `hasAccess`.
- **Deep nesting.** Return early and keep the main path flat.
- **Mixed levels.** High-level steps sit next to low-level details. Move the details into a named function.
- **Functions too long to hold in your head.**
- **Flow you have to run in your head.** Examples are a flag set in one place and read far away, a loop with several exits, or a clever one-liner.
- **Magic numbers and strings.** Give them names.
- **Hidden changes.** A function changes its own inputs.
- **Inconsistency.** The same thing is named or done two ways in one change.
