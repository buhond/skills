---
name: blast-radius
description: "Find what a change breaks outside its diff. Apply when reviewing a change to a signature, a shape, stored data, a config key, a flag or anything else other code reads."
---

# Blast Radius

Goal: everything that relies on what the change changed still works. Never report "might break callers" without naming one.

Grep finds the callers. Your job is to find what grep misses. First, name each thing the change alters that anything else relies on. It can be a signature, a return shape, a default, an error, an order, a column or key, a wire or file format, an env var, a flag or an event. Then find every reader of it:

- callers and subclasses, including tests and scripts;
- data already in the old shape. This includes stored rows, caches, queued jobs, messages and the old build still running during a deploy;
- code that reads it by name or as a string. This includes other services, other languages, config, templates and docs;
- the change that has to ship with it. This can be a migration, a config entry, a generated file or a doc.

Flag each reader that breaks. Give its `file:line` and say what goes wrong. A broken reader is a blocker, and so is a missing companion change.
