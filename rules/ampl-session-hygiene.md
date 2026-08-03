---
name: ampl-session-hygiene
description: >-
  Always-on constraint on amplpy session and license handling: one AMPL()
  per worker process, always ampl.close() in services, never commit license
  UUIDs. Applies regardless of which skill or agent is active.
---

# amplpy session hygiene

Use one `AMPL()` instance per worker process — not per request thread, and never shared across threads. Always release it (`ampl.close()` in a `try`/`finally` block or shutdown hook), especially in services and workers. Never commit a license UUID to git or a shared notebook; read it from an environment variable or a secret manager.

**Why:** these are the amplpy failure modes that surface in production rather than in prototyping — avoid thread-unsafe sessions and leaked commercial license credentials.

**How to apply:**

- Flag any `AMPL_LICENSE_UUID`-shaped literal string in source as a finding, not a style nit.
- This replaces the "no `ampl.close()` in service" / "hard-coded license UUID" / "committing license UUIDs to git" anti-patterns previously repeated across the installer, python, and supervisor specs.
