---
name: design-system
description: "Build UI from the repo's theme and shared components, and keep it accessible. Apply when writing or reviewing styles, colors, spacing, templates or UI components, on any platform."
---

# Design System

Goal: build UI from the repo's theme and shared components, and make it accessible. Never hard-code a value the theme already names.

Find these first: the theme or token files, the UI library in the dependency file, and the shared components folder.

- **Confirm where new UI lives before you build it.** It can go on an existing surface or a new page.
- **Flag hard-coded colors, spacing, sizes, fonts, breakpoints and shadows** when the theme has a name for them.
- **Flag one-off styles** where a variant or prop already exists.
- **Flag custom components that redo a library or shared one.** Name the one to use.
- **Button and link labels name the action and its object.** Write "Run review now", not "Start anyway". Any state the UI shows always says why.
- **Flag inaccessible UI.** Examples are images without alt text, inputs without labels, clickable things that aren't buttons or links, and missing keyboard or focus support.
- **A UI change or revert covers every surface that renders that component, never just the first one found.** Examples are single, stacked, sidebar and header views.
