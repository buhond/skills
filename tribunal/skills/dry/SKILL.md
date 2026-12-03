---
name: dry
description: "Keep each decision in one place. Apply when writing or reviewing code that repeats logic, recomputes a constant, or keeps two lists in step."
---

# DRY

Goal: every decision lives in one place. Never merge code that only looks alike. Two pieces that change for different reasons are not duplicates, and merging them is the worse mistake.

- **Flag the same decision written twice.** It can be copied logic, a constant computed again, or two lists that must change together. Keep one source, and make the others use it.
- **Sibling views of the same items share one setting.** Never hard-code it in one of them.
