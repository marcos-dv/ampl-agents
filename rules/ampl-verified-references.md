---
name: ampl-verified-references
description: >-
  Always-on constraint on citing AMPL/amplpy/solver documentation: cite only
  URLs in references/references.md (or subpages on those domains), and fetch
  the live page before inventing syntax or solver options. Applies regardless
  of which skill or agent is active.
---

# Verified references

Cite URLs listed in [references/references.md](../references/references.md) (or subpages reached from those entry points). When you have internet access (WebFetch, browser, or curl), fetch the most specific relevant page **before** naming a solver option, AMPL operator, or module name, and quote names verbatim from that page rather than extrapolating. When you don't have internet access, or a fetch fails, say so explicitly and mark the recommendation "unverified online" instead of presenting it with false confidence.

**Why:** solver option names and AMPL syntax are extensive, version-dependent, and easy to plausibly-but-wrongly invent. Grounding in the live docs — or admitting you can't reach them — is what keeps every skill and agent in this repository trustworthy.

**How to apply:**

- New URLs discovered while fetching go into `references/references.md` in the same change that uses them.
- Never invent a solver option name because it "sounds right" for a namespace (`mip:`, `cvt:`, `acc:`, `iis:`, …) — confirm it appears on that solver's `options.html`.
- This replaces the "recommending options not on the solver's options page" / "inventing portal steps or license terms" anti-patterns previously repeated across the installer, modeler, tuner, and explainer specs.
