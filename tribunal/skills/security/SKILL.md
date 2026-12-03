---
name: security
description: "Treat every input from outside as hostile. Apply when writing or reviewing endpoints, actions, queries, file or URL handling, auth, secrets, logging or new dependencies."
---

# Security

Goal: treat every input from outside as hostile until it is checked. Outside input includes users, other services, files, URLs and data that users wrote earlier. Never let a path that can be exploited pass. It is a blocker.

Flag these:

- **Injection.** Input reaches SQL, a shell, HTML, a template, a file path, a regex or a redirect without parameters or escaping.
- **Missing access checks.** Every endpoint and action must check that this user may touch this record, not only that someone is logged in.
- **Mass assignment.** Request fields are copied straight onto a model.
- **Server requests to URLs the user controls** (SSRF).
- **Secrets** in code, logs, error messages, URLs or the client bundle.
- **Sensitive data** returned or logged beyond what the caller needs.
- **Weak crypto.** This means home-made crypto, fast hashes for passwords, secrets compared with `==` instead of a constant-time compare, and tokens that can be guessed.
- **Missing CSRF protection** on requests that change state in apps that use cookies.
- **No limits.** There is no cap on upload size, body size, page size, request rate or expensive work.
- **Risky new dependencies.** The dependency is unmaintained, unknown, or far bigger than the job needs.
