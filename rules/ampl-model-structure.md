---
name: ampl-model-structure
description: >-
  Always-on constraint on how AMPL model code is written and loaded: keep
  structure in .mod files, use ampl.eval() only for short fragments, and keep
  data separate from structure. Applies regardless of which skill or agent is
  active.
---

# Model structure and data separation

Put model structure in `model.mod` and load it with `ampl.read("model.mod")`. Use `ampl.eval()` only for fragments under roughly 15–20 lines — teaching snippets, quick probes — never for production models. Keep data (sets, parameters) separate from structure: load it via pandas, dicts, JSON, or `.dat` files. Never hard-code instance numbers inside `.mod` unless they are structural constants.

**Why:** `.mod` files are reviewable, diffable, and reusable across data instances. An `eval()` block of nontrivial size hides structure inside a Python string and defeats version control and code review.

**How to apply:**

- Any generated model over ~5–20 lines goes into a `.mod` file, not an `eval()` string.
- If existing code violates this (a large `eval()` monolith, model edits inside f-strings), flag it as a finding — don't silently rewrite it without calling it out.
- This replaces the "20-line `ampl.eval()`" / "production model in `eval()`" anti-patterns previously repeated across the modeler, python, and supervisor specs.
