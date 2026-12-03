---
name: single-responsibility
description: "Each unit has one job. Apply when writing, splitting or reviewing functions, components, classes or modules, and the direction of their imports."
---

# Single Responsibility

Goal: each unit has one job and one reason to change. Never split code only because it is long. The problem to report is the extra jobs.

- **Flag units that do several jobs.** Examples are a component that fetches, transforms and renders; a function that decides and also does the I/O; and anything you can't test without starting its dependencies. Split it along the jobs.
- **Flag files longer than about 200 lines.** A file that long usually holds more than one job. Name the jobs and split the file along them.
- **Keep the core pure.** Business rules take data and return data. I/O, frameworks and side effects sit at the edge and call into the core. Flag business logic that imports the database, an HTTP client or the framework.
- **Imports point one way.** They go from the edge inward, and from features to shared code. Flag shared code that imports a feature, and flag import cycles.
- **Flag flags, modes and boolean parameters added for a single caller.** Instead, give the caller smaller pieces it can combine.
