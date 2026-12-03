---
name: state-ownership
description: "Give every piece of state one owner and one source. Apply when writing or reviewing state, caches, stores, copied fields or code that keeps two values in step."
---

# State Ownership

Goal: every piece of state has one owner and one source of truth. Never keep two copies in step by hand.

- **Base each action on the latest read.** Wait for the read to finish before you build the action. Never pair a fresh read with an action built from an older snapshot.
- **Flag copies kept in step by hand.** Examples are an input copied into local state, code that syncs one value from another, and the same data stored in two places.
- **Flag stored values that could be computed when they are read.** Compute them instead.
- **Flag side effects that react to a change** when the work belongs in the action that caused the change.
- **Flag global or module-level state that can change.** Pass it in, or give it one owner.

The fix is one of three things. Compute the value, move the state to the nearest shared owner, or move the work into the action. In React, watch for props copied into state, `useEffect` syncing values, and effects doing an event handler's job.
