---
name: no-comments
description: "Replace comments with code that explains itself. Apply when writing or reviewing code that has comments, commented-out code or lint suppressions."
---

# No Comments

Goal: code explains itself. If a comment explains what the code does, the code failed to say it. Fix the code with a better name, a smaller function, a type or a test. Never write a better comment instead.

A comment needs a reason to exist that the code can't give. Keep only these:

- license headers;
- a reason the code can't show. Examples are a bug in a dependency, a platform quirk, or a constraint from outside the repo;
- doc comments on a public API. Public means what other packages import, like a published library's exports. An app, plugin or service has almost none. An `export` used only inside its own package is not public;
- links to an issue or a spec.

Delete everything else, including doc comments. That covers comments that repeat the code or its name, docstrings on internal functions, types and fields, section banners and commented-out code. It also covers notes that defend a workaround; fix the workaround instead. If you're not sure, delete it. Deleting a comment is never a matter of taste.

A repo that comments everything does not set a convention to follow. Flag the comments in the diff anyway. Report each file's unneeded comments as one finding. Put the finding at the first comment and list all their lines.

Lint and type suppressions count too: `eslint-disable`, `@ts-ignore`, `# noqa`, `# type: ignore`, `rubocop:disable`, `//nolint`. Keep a suppression only for a rule that is purely about style. If it hides a real bug, fix the bug.
