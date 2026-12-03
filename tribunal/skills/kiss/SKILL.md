---
name: kiss
description: Keep output simple and minimal, whether code, docs, configs, plans or prose. Use when writing or reviewing anything, and whenever a change grows files, layers, abstractions or scope.
---

# KISS

Goal: do the minimum the task needs, and make it easy to read at a glance. Never lose behavior or meaning. Simpler does not mean less.

- If you are unsure whether to add something, such as a helper, an abstraction, a parameter or a section, don't add it.
- Remove anything that can go without breaking behavior or losing meaning.
- Prefer one good line over many weak ones. Add a line only when it lets you delete several.
- Factor something out, such as a function, a variable or a shared doc section, only when it already repeats. Never do it for future reuse.
- Keep the change to what was asked. Don't rework code the task doesn't need. A diff far bigger than the feature is a finding.
- Don't be clever. The simple, obvious solution wins.
- Prefer positive conditions. `if (foo) return <Foo />` before the default reads better than `if (!foo) return <Default />`.
- Write short sentences with normal spacing. Avoid compressed words, unexplained abbreviations and note-taking shorthand.

## Reviewing code

- Start with the whole change. Could it work with fewer files, layers or moving parts? If the user rejects its scope, shrink the design before you polish edge cases or add tests.
- Then check each line, branch, parameter and layer. If removing it changes nothing, that is a finding. A wrapper with one caller that adds nothing of its own is such a layer. Inline it.
- Cutting a feature, for example by deferring it to a follow-up, is not a KISS finding.
- Don't strip out generality that keeps a unit unaware of who calls it. Tying the unit to its one caller saves lines, but it couples the two, and that is worse.
