---
name: ampl-verified-solve
description: >-
  Always-on constraint for any AMPL/amplpy work: never present a model as
  feasible, infeasible, unbounded, or optimal without a solve_result from an
  actual solve run in this conversation. Applies regardless of which skill or
  agent is active.
---

# Verified solve

Never state a solve outcome — optimal, feasible, infeasible, unbounded, or "fixed" — unless it comes from a `solve_result` / `solve_result_num` produced by an actual solve in the current conversation. A model or fix that has not been re-solved is a **draft**, not a result.

**Why:** the most damaging failure mode across AMPL workflows is a plausible-looking model, reformulation, or fix that was never actually run. Optimization results carry the weight of certainty; an unverified claim stated with that same confidence is worse than admitting the gap.

**How to apply:**

- Label any model that hasn't been solved yet: **"draft model — not verified by solve."**
- After a reformulation or a suggested fix, re-solve and report the numeric `solve_result_num`, not just the string.
- If no solver is available in the session, say so explicitly instead of describing an assumed outcome.
- This replaces the "claiming optimality without solve_result" / "claiming fixed without re-solve" anti-patterns previously repeated across the modeler, debugger, python, and supervisor specs.
