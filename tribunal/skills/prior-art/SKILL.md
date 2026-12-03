---
name: prior-art
description: "Search before you write anything new. Reuse the language, framework, dependencies and repo helpers, and follow the repo's existing shape. Apply when adding a helper, adapter, hook, form, schema, type, module or dependency."
---

# Prior Art

Goal: don't write anything that the language, the framework, a dependency or the repo already does. Shape new code like the most similar code already in the repo. Never solve an already solved problem in a new way.

Search before you write.

- **Flag code that redoes what the standard library, the framework, a dependency or a repo helper already does.** Name the replacement.
- **If nothing does the job yet, copy the most similar thing in the repo.** That might be the closest adapter, hook, form, schema, migration or module. Flag a solved problem that is solved in a new way, and name the file to copy.
- **Flag types and constants typed out again by hand** when the repo generates or declares them elsewhere. Import them from their source.
- **Flag a new dependency** added for something that a few lines, or a dependency already in use, can do.
