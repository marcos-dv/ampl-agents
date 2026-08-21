---
name: ampl-routing-disambiguation
description: >-
  Always-on tie-breakers for choosing between AMPL skills and agents when
  more than one description plausibly matches the request: build vs explain,
  debug vs explain infeasibility, generic modeling vs domain, Python vs model
  changes, callbacks vs solver options, and what to do when it's still
  unclear.
---

# Routing disambiguation

Skill and agent `description` matching resolves most requests automatically. These six splits stay genuinely ambiguous and need an explicit tie-breaker:

1. **Build vs. explain** — user wants code/files → `ampl-modeler` (or a domain skill, or `ampl-python`). User wants understanding only → `ampl-explainer`.
2. **Debug vs. explain infeasibility** — user has error output or asks to fix it → `ampl-debugger`. User asks "why might this be infeasible?" with no logs → `ampl-explainer` first; offer `ampl-debugger` if they can share a `solve_result`.
3. **Generic vs. domain** — textbook LP/MIP structure → `ampl-modeler`. Industry vocabulary (MW, buses, SKUs, lanes) → `ampl-energy` / `ampl-supply-chain`.
4. **Python vs. modeler** — changes to `.mod` / constraints → `ampl-modeler` (or a domain skill). Changes to `driver.py`, data frames, or an API → `ampl-python`.
5. **Callbacks vs. options vs. formulation**: behaviour needed *during* branch and bound (lazy constraints, user cuts, custom stopping, cuts added to the live solver matrix) → `ampl-callbacks`. A limit or tolerance the solver already exposes (`lim:time`, `mip:gap`, `lim:nodes`) → `ampl-tuner`. A structural fix that removes the need for either → `ampl-modeler` or a domain skill. Default to the cheapest of the three that solves the problem: option, then formulation, then callback.
6. **Still unclear**: pick the narrowest skill or agent that unblocks the user, and name one fallback rather than asking a multi-part clarifying question.

**Why:** skill and agent discovery covers unambiguous requests; these six pairs stay close even with good `description` triggers.

**How to apply:** apply before delegating to a skill or agent whenever the request could plausibly match more than one.
