---
name: folder-structure
description: Put each export in its own folder, named after it and nested by where it is used. Use when creating or moving files, components or modules, organizing a feature folder, reviewing a PR for structure, or when a user asks to audit, clean up, restructure, or fix a folder layout — even if they don't name this skill.
---

# Folder Structure

Goal: every exported unit gets its own folder, named after what it exports. A unit can be a component, class, hook, module or utility. The folder holds a main file with the same name, with its test beside it, and is nested by usage. Never leave an import broken by a move. Names follow the language's file convention. Use kebab-case in JavaScript and TypeScript, and snake_case in Python, Ruby and Rust.

In TypeScript:

**Bad:**

```
user-profile
├── user-profile.tsx
├── user-profile.spec.tsx
├── user-avatar.tsx
├── user-avatar.spec.tsx
├── user-label.tsx
└── user-label.spec.tsx
```

**Good:**

```
user-profile
├── user-profile.tsx
├── user-profile.spec.tsx
├── user-avatar
│   ├── user-avatar.tsx
│   └── user-avatar.spec.tsx
└── user-label
    ├── user-label.tsx
    └── user-label.spec.tsx
```

**Nest by usage.** If only one parent uses something, put it inside that parent's folder. Don't put it beside the parent or in a shared location. Move it up only once a second, unrelated parent needs it.

```
fruit-list
├── fruit-list.tsx
├── fruit-list.spec.tsx
└── fruit-item
    ├── fruit-item.tsx
    └── fruit-item.spec.tsx
```

**File names must match the export:**

```
Bad:  Loader/ProgressBar.tsx  (exports ProgressBar)
Good: progress-bar/progress-bar.tsx  (exports ProgressBar)
```

When you rename an export, rename its file or folder in the same change.

**When reviewing a diff:** Check every file it adds, renames or moves.

**When auditing or restructuring:** Before you move a file, grep for every import of it, because the move changes its relative import path everywhere. Move one export's files together and fix the imports. Then move the next export.

**Exceptions:** Some languages and frameworks fix the layout. Examples are Go or Java packages, Next.js `pages/`, and a separate test tree like Python's `tests/` or Java's `src/test`. In those cases, follow that layout and note why.
