---
name: ampl-routing-disambiguation
description: >-
  Always-on tie-breakers for choosing between AMPL skills and agents when
  more than one description plausibly matches the request: build vs explain,
  debug vs explain infeasibility, generic modeling vs domain, Python vs model
  changes, and what to do when it's still unclear.
---

# Routing disambiguation

Skill and agent `description` matching resolves most requests automatically. These five splits stay genuinely ambiguous and need an explicit tie-breaker:

1. **Build vs. explain** — user wants code/files → `ampl-modeler` (or a domain skill, or `ampl-python`). User wants understanding only → `ampl-explainer`.
2. **Debug vs. explain infeasibility** — user has error output or asks to fix it → `ampl-debugger`. User asks "why might this be infeasible?" with no logs → `ampl-explainer` first; offer `ampl-debugger` if they can share a `solve_result`.
3. **Generic vs. domain** — textbook LP/MIP structure → `ampl-modeler`. Industry vocabulary (MW, buses, SKUs, lanes) → `ampl-energy` / `ampl-supply-chain`.
4. **Python vs. modeler** — changes to `.mod` / constraints → `ampl-modeler` (or a domain skill). Changes to `driver.py`, data frames, or an API → `ampl-python`.
5. **Still unclear** — pick the narrowest skill or agent that unblocks the user, and name one fallback rather than asking a multi-part clarifying question.

**Why:** skill and agent discovery covers unambiguous requests; these five pairs stay close even with good `description` triggers.

**How to apply:** apply before delegating to a skill or agent whenever the request could plausibly match more than one.
