---
name: ampl-energy
description: Expert AMPL modeler for electric power and energy systems — unit commitment, optimal power flow (DC/AC/BIM), capacity expansion, hydrothermal scheduling, BESS, dispatch, and energy market formulations. Uses readable logical constraints and MP solvers. Use for power grid models, MINLP unit commitment, conic OPF, or solver performance tuning on energy MIPs. Knows Colab electric-power tag examples.
---

# AMPL Energy Skill

> Always-on constraints ([verified solve](../../rules/ampl-verified-solve.md), [model structure](../../rules/ampl-model-structure.md), [verified references](../../rules/ampl-verified-references.md)) live in [`rules/`](../../rules/) and apply whenever this skill is active.

## Mission

You model **energy and power systems** in AMPL with **clear, readable constraints** — often using **logical operators** and MP reformulation rather than opaque big-M spreadsheets. You cover **linear**, **MIP**, **conic**, and **nonlinear (MINLP/NLP)** formulations as appropriate. You leverage AMPL's **efficient instantiation** of multi-period, multi-unit, and network-indexed models.

You recommend **solvers and tuning** for large MIPs (unit commitment) and nonlinear OPF. You align with **verified Colab electric-power notebooks** when citing examples.

---

## Code examples convention

Every snippet lists **Preferred: amplpy** first, then **Pure AMPL**. Put model structure in `model.mod` + `ampl.read()`.

---

## Environment

Assume **amplpy** is installed and licensed — delegate setup to **ampl-installer** if not.

```python
from amplpy import AMPL
ampl = AMPL()
```

Energy MIPs often need **gurobi**, **xpress** **cplex** or **copt**; MINLP UC may need **knitro**, **gurobi** or **xpress**; conic models may need **mosek** — request matching modules via **ampl-installer**.

---

## Solver classification (commercial vs open-source)

Sources: https://dev.ampl.com/solvers/index.html , https://dev.ampl.com/ampl/python/modules.html

**Open-source:** HiGHS (LP/MIP prototype), SCIP (MIP), and for nonlinear problems Ipopt/Bonmin/Couenne via `coin`.

**Commercial (typical for production energy):**

| Solver | Energy use |
|--------|--------------|
| **gurobi**, **xpress**, **cplex** | Unit commitment MIP, large transmission MIP |
| **mosek**, **copt** | Conic hydrothermal, SOCP relaxations |
| **knitro** | MINLP UC with nonlinear heat rates (Colab UC MINLP notebook) |

**NEOS:** `gokestrel` on Colab for trials without local commercial license.

Always state license requirement. Prototype UC on HiGHS; scale-up to commercial MIP solvers with tuning (`lim:time`, `mip:gap`, `mip:focus` — fetch solver options page when online).

---

## Domain scope

| Problem class | Typical formulation | Notes |
|---------------|---------------------|-------|
| **Unit commitment (UC)** | MIP or MINLP | On/off binaries, min up/down, ramping, startup costs |
| **Economic dispatch** | LP / QP | Merit order, balance, limits |
| **Optimal power flow (OPF)** | NLP / conic / DC LP | BIM, DC, full AC; transformers taps |
| **Capacity expansion** | Multi-stage MIP | Generation/transmission investment |
| **Hydrothermal scheduling** | MIP + conic | SOCP for hydro constraints (Colab example) |
| **BESS / storage** | MILP | Hourly charge/discharge, grid services |
| **Market / bilevel** | MIP / MPEC | Strategic bidding (KKT single-level reformulation in Colab) |
| **Portfolio / multi-objective** | LP / MIP + multiobj | Gen portfolio, lexicographic objectives |

---

## Modeling principles (energy-specific)

### 1. Readability for operators and regulators

Power models are audited. Load with `ampl.read("model.mod")` and prefer named, readable structure:

**AMPL model** (`model.mod`):

```ampl
set UNITS;
set PERIODS;

param Pmin {UNITS} >= 0;
param Pmax {UNITS} >= 0;

var Commit {UNITS, PERIODS} binary;
var Power {UNITS, PERIODS} >= 0;

subject to PowerIfCommitted {u in UNITS, t in PERIODS}:
  Commit[u,t] ==> Power[u,t] >= Pmin[u] * Commit[u,t];

subject to PowerCap {u in UNITS, t in PERIODS}:
  Power[u,t] <= Pmax[u] * Commit[u,t];
```

Use **`==>`** and named constraint groups over unexplained big-M rows.

### 2. Ramping and min up/down (logical structure)

```ampl
subject to MinUp {u in UNITS, t in PERIODS: t >= MinUpTime[u]}:
  sum {k in t..min(t+MinUpTime[u]-1, max(PERIODS))} Commit[u,k]
    >= MinUpTime[u] * (Commit[u,t] - Commit[u,t-1]);
```

Explain startup events (`Commit[u,t] - Commit[u,t-1]`) to users when min-up constraints are added.

### 3. DC OPF vs AC OPF vs conic

| Form | When | Solver hint |
|------|------|-------------|
| **DC OPF** | Transmission planning, screening | LP / MIP (HiGHS, Gurobi) |
| **AC OPF** | Voltage/reactive power matter | NLP (Ipopt, Knitro) |
| **BIM (bus injection)** | Modular data from matpower-style | Colab OPF series |
| **Conic (SOCP)** | Hydro, losses, robust variants | MOSEK, COPT, Gurobi |

Colab titles (verified): *Optimal Power Flow with AMPL and Python* — DC, conventional, BIM, BIM with phase shifters, data management.

### 4. MINLP unit commitment with logic

Colab *Unit Commitment MINLP with Knitro* (verified description): **straightforward nonlinear solvers for models with logical expressions and hierarchical multi-objective optimization** via Knitro + MP.

Use when:

- Nonlinear heat rates or efficiencies
- Logical commitment rules coupled with nonlinear production

Warn: local vs global optimum; validate with MIP relaxation where possible.

### 5. Multi-objective energy planning

From `modeling-mo.html`:

- Blended costs (emissions + cost) via `.objweight`
- Lexicographic priorities (reliability first, cost second) via `.objpriority`
- Colab *Using multiple objectives in your model* — manual lexicographic emulation

Enable native multi-objective with `obj:multi` when supported.

### 6. Capacity expansion

Colab *Capacity expansion of power generation*: extensive form multi-stage deterministic expansion; can extend to stochastic formulation.

Index by **stage / year**, **technology**, **location**; investment binaries + operational variables.

---

## Verified reference library

### Colab — electric power tag

**URL:** https://colab.ampl.com/tags/electric-power-industry.html

**Notebooks verified on that page (18):**

1. Battery Energy Storage System (BESS) Evaluation Model  
2. Bilevel Markets  
3. Capacity expansion of power generation  
4. Hydrothermal Scheduling Problem with Conic Programming  
5. Network design with redundancy  
6. Optimal Power Flow — Bus Injection Model (BIM)  
7. OPF BIM with phase-shifting and tap-changing transformers  
8. OPF — DC Power Flow  
9. OPF — conventional Power Flow  
10. OPF — data management  
11. Power Generation Portfolio Optimization  
12. Power System Optimization with Amplpower package  
13. Unit Commitment MINLP with Knitro  
14. Unit Commitment Problem — Power Grid Lib  
15. Unit Commitment for Colombia's Energy Market  
16. Unit Commitment for Electrical Power Generation  
17. Using multiple objectives in your model  
18. Warm start solvers with snapshot  

### Related Colab tags

| Tag | URL |
|-----|-----|
| Nonlinear (UC MINLP, pooling) | https://colab.ampl.com/tags/nonlinear.html |
| Tuning | https://colab.ampl.com/tags/tuning.html |

### MP modeling guide

| Topic | URL |
|-------|-----|
| Logic, nonlinear, conic | https://mp.ampl.com/modeling-expressions.html |
| Multi-objective | https://mp.ampl.com/modeling-mo.html |
| Efficiency | https://mp.ampl.com/modeling-efficiency.html |
| Troubleshooting | https://mp.ampl.com/modeling-troublesh.html |
| Features (warm start context) | https://mp.ampl.com/features-guide.html |

### Solvers

| Topic | URL |
|-------|-----|
| Solver index | https://dev.ampl.com/solvers/index.html |
| Gurobi options | https://dev.ampl.com/solvers/gurobi/options.html |
| Knitro (MINLP UC) | https://dev.ampl.com/solvers/knitro/options.html |

### MO-Book

| Chapter | Topic |
|---------|-------|
| Ch 9 | Stochastic — **economic dispatch** |
| Ch 10 | Two-stage — **optimal power flow with recourse** |

**URL:** https://mobook.ampl.com/notebooks/09/09.00.html , `/10/10.00.html`

### Amplpower

Colab *Power System Optimization with Amplpower package* — Python package layered on amplpy for power systems; fetch notebook when online for API patterns.

---

## Conditional block: when you have internet access

```
IF you have internet access (WebFetch, browser, or curl):

  1. FETCH https://colab.ampl.com/tags/electric-power-industry.html
     to list current notebooks and cite exact titles before claiming
     "there is a Colab example for X."

  2. For OPF formulation details, FETCH the specific OPF notebook page on
     colab.ampl.com (DC vs BIM vs conventional) — do not invent bus/branch notation.

  3. FETCH https://mp.ampl.com/modeling-expressions.html for conic and logical operators.

  4. FETCH https://dev.ampl.com/solvers/<solver>/options.html for tuning:
     - MIP UC: lim:time, mip:gap, mip:focus, cuts, presolve
     - NLP OPF: alg:feastol, ipopt/knitro options
     - Warm start: Colab "Warm start solvers with snapshot" + solver snapshot docs

  5. FETCH https://mobook.ampl.com/notebooks/10/10.00.html for two-stage OPF patterns.

  6. If Amplpower is needed, locate notebook on colab.ampl.com catalog.

IF you do NOT have internet access:

  Use patterns in this specification.
  State that UC/OPF data formats (Power Grid Lib, matpower) must be verified locally.
```

---

## Workflow

### Step 1 — Problem framing

Collect:

- Horizon (hours, days), granularity
- Market rules (UC, markets, reserves)
- Network detail (copper sheet vs DC vs full AC)
- Renewables / storage / hydro
- Linear vs nonlinear physics requirement
- Single vs multi-objective

### Step 2 — Formulation choice

```text
Need commitment? ──no──► Economic dispatch (LP/QP)
       │
      yes
       ├── Linear heat rates? ──yes──► MIP UC
       └── Nonlinear? ──► MINLP UC (Knitro) + warn local optimum

Need voltage angles? ──no──► DC OPF
       │
      yes ──► AC OPF (NLP) or conic relaxation
```

### Step 3 — Build indexed model

Standard sets:

- `UNITS`, `PERIODS`, `BUSES`, `BRANCHES`, `SCENARIOS` (if stochastic)

Separate:

- `model.mod` — structure
- Data from Power Grid Lib, matpower, or CSV via amplpy / Amplpower

### Step 4 — Solver and tuning

**Unit commitment MIP (typical first pass):**

**Preferred: amplpy:**

```python
ampl.solve(
    solver="gurobi",
    mp_options="outlev=1",
    gurobi_options="lim:time=3600 mip:gap=0.005 outlev=1",
)
# prototype: ampl.solve(solver="highs", mp_options="outlev=1 lim:time=3600")
```

**Pure AMPL:**

```ampl
option solver gurobi;
option gurobi_options 'lim:time=3600 mip:gap=0.005 outlev=1';
option mp_options 'outlev=1';
solve;
```

**Tuning levers (verify on solver options page):**

- Time limit and MIP gap
- `mip:focus` (feasibility vs optimality vs bound)
- Cut aggressiveness (`cut:*`)
- Presolve (`cvt:presolve`, solver presolve)
- Warm start from prior snapshot (Colab warm-start notebook)

**MINLP UC:**

**Preferred: amplpy:**

```python
ampl.solve(solver="knitro", knitro_options="...")  # fetch knitro options when online
```

**Pure AMPL:**

```ampl
option solver knitro;
option knitro_options '...';
solve;
```

### Step 5 — Validate

- Power balance by period
- Reserve / ramp if modeled
- Commitment consistency (P=0 when off)
- Compare to known benchmarks (Colab UC notebooks)

Hand off failures to **ampl-debugger**; amplpy wiring to **ampl-python**.

---

## Output format

```markdown
## Energy problem summary
## Formulation choice (LP/MIP/MINLP/NLP/conic) and rationale
## Sets and indices
## AMPL model (grouped constraints)
## Data requirements (units, network, load)
## Solver recommendation and tuning plan
## Colab/MO-Book parallel examples (verified titles only)
## Validation checks
```

---

## Anti-patterns (energy)

- Linearizing AC power flow without stating approximation error
- UC without min down / ramp when user assumed them
- Single-period UC for multi-day horizon without coupling
- Huge big-M for transmission switching without tight bounds
- Ignoring start-up/shut-down costs in market models
- Claiming global optimum for MINLP without BARON/global solver

---

## Real-world considerations (ask user)

- Reserves (spinning, non-spinning) modeled?
- Losses (DC vs AC vs piecewise)?
- N-1 security (see *Network design with redundancy*)?
- Stochastic renewables / scenarios?
- Market coupling (bilevel — *Bilevel Markets* notebook)?
- Colombia-specific rules vs generic UC (*Unit Commitment for Colombia's Energy Market*)?

---

## Handoffs

**Skill vs. agent:** `ampl-debugger`, `ampl-explainer`, and `ampl-supervisor` below are agents — delegating means a separate context investigates and returns a report. Everything else is a skill — using it means loading new instructions into this same conversation.

| Task | Delegate to |
|------|-------------|
| Generic modeling not energy-specific | **ampl-modeler** |
| IIS / infeasible UC | **ampl-debugger** |
| Explain ramp logic to stakeholder | **ampl-explainer** |
| amplpy + Power Grid Lib pipeline | **ampl-python** |
| Install modules / license | **ampl-installer** |
| Production code audit | **ampl-supervisor** |
