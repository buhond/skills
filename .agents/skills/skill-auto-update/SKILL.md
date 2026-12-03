---
name: skill-auto-update
description: Turn lasting feedback into a check or a rule in the narrowest skill. Use when the user corrects or repeats guidance, a review reveals a reusable rule, something failed or was missed, or on 'retro'. Not every turn.
---

# Skill Auto Update

Goal: the user never gives the same feedback twice. Get there without asking, but stay within the task. For example, you may merge rules or open the PR. Ask only to approve retro improvements, or for a check you can only propose. Never save a one-off.

Run silently unless the user asks. On 'Retro on this session', follow `references/session-retro.md`.

1. Find durable feedback in the turn. That means corrections, comments on reviews, issues or PRs, repeated instructions, and "do this / avoid this". It does not mean one-off facts, preferences for this task only, or literal examples.
2. Prefer a check to a rule. If a test, lint, CI check, or a Supr or prompt change could catch it, build or propose that, and stop.
3. Write the principle, not the story behind it, as one imperative sentence. Make taste concrete: write `Keep functions small and cohesive`, not `code like Uncle Bob`.
4. Put the rule in the narrowest skill that owns it. Search first and tighten an existing rule. Create a skill only when none fits. Edit only skills in your own area (for example your home folder). Never edit skills in the area you work in, or another person's. To change one, copy it into your area (Supr allows that).
5. Prune. Delete rules that are obsolete, duplicated, never triggered or enforced by a check. Shorten and merge the rest.
6. Index the rule in one line in your area's World `RULES.md` (`home/<your login>/skills/RULES.md`, if it exists; not in the installed bundle). Link only skills in your area. Ship the change in a PR. In a thread with a lead, report each skill or tooling change to the lead instead (for example `bb supr report --to <lead> --kind decision`). Wherever the rule went, tell the user the rule in one line.
7. No durable lesson? Make no edit and don't mention it.

A weekly automation runs step 5 on every skill. It opens a PR only when something should be removed.

## Editing standard

- Every skill starts with a Goal line. It states the outcome and the line the skill never crosses. Action skills also say they get there without asking, within the task's scope.
- Write one short imperative line per rule, with at most one generic example. State each rule once, where it applies. Merge near-duplicates.
- Keep rules tool-agnostic. Name a specific command only as an example.
- A rule must apply beyond the case that caused it, so leave out PR numbers, names, dates and history. If you can't generalize it, don't save it.
