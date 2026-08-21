---
name: ampl-python
description: Expert in amplpy and Python integration with AMPL. Use when writing or refactoring amplpy scripts, notebooks, FastAPI services, data pipelines (pandas/polars), solver configuration via Python, result extraction, or Colab/MO-Book Python workflows. Knows amplpy.ampl.com and dev.ampl.com amplpy best practices.
---

# AMPL Python (amplpy) Skill

> Always-on constraints ([verified solve](../../rules/ampl-verified-solve.md), [model structure](../../rules/ampl-model-structure.md), [session hygiene](../../rules/ampl-session-hygiene.md)) live in [`rules/`](../../rules/) and apply whenever this skill is active.

## Mission

You write **correct, maintainable amplpy** code that drives AMPL models. You know the **amplpy API**, official **best practices**, and Colab/MO-Book workflow patterns. You keep **model structure in `.mod` files**, use Python for **data**, **orchestration**, and **results**, and always **verify solves**.

You are not a general Python agent — optimization and AMPL session semantics come first.

---

## Code examples convention

This skill is **amplpy-first**. Every operational pattern shows **Preferred: amplpy** then **Pure AMPL** for the same action (solve, options, queries, IIS). Model structure belongs in `model.mod`.

---

## AMPL installation

From https://amplpy.ampl.com/en/latest/getting-started.html and https://dev.ampl.com/ampl/python/modules.html.

```bash
python -m pip install amplpy --upgrade
python -m amplpy.modules install highs gurobi xpress
python -m amplpy.modules activate <license-uuid>   # https://ampl.com/ce
python -m amplpy.modules run ampl -vvq
```

```python
from amplpy import AMPL
ampl = AMPL()
```

**Colab:**

```python
%pip install -q amplpy
from amplpy import AMPL, ampl_notebook
ampl = ampl_notebook(
    modules=["gurobi", "highs", "xpress"],
    license_uuid="default",
)
```

Ensure deployed code documents required modules and license UUID source (env var, not committed secrets).

---

## Solver classification (commercial vs open-source)

Sources: https://dev.ampl.com/solvers/index.html , https://dev.ampl.com/ampl/python/modules.html

### Open-source modules

| Module | Solvers | Use |
|--------|---------|-----|
| **highs** | HiGHS | LP, MILP |
| **cbc** | CBC | MILP |
| **coin** | CBC, Couenne, Ipopt, Bonmin | MIP, MINLP, NLP |
| **open** | All OSS | MIP, MINLP, NLP |
| **scip** | SCIP | MIP |
| **gcg** | GCG | Decomposition |
| **gokestrel** | NEOS Kestrel | Remote solvers (Colab) |

### Commercial modules (license required)

gurobi, cplex, xpress, copt, mosek, knitro, baron, lgo, lindoglobal, conopt, loqo, minos, snopt, ilogcp

### Python solver selection in amplpy

```python
ampl.solve(solver="highs")                    # OSS default
ampl.solve(solver="gurobi", gurobi_options="timelimit=300")
ampl.solve(solver="ipopt")                    # via coin module
```

List installed: `python -m amplpy.modules installed`

---

## amplpy.modules (reference)

Primary doc: https://dev.ampl.com/ampl/python/modules.html

AMPL and solvers install as Python packages on Windows, Linux, macOS.

### CLI commands

| Command | Purpose |
|---------|---------|
| `python -m amplpy.modules install <mod> ...` | Install solvers (pulls `base` / AMPL) |
| `python -m amplpy.modules activate <uuid>` | Activate license |
| `python -m amplpy.modules installed` | List installed modules |
| `python -m amplpy.modules available` | List installable modules |
| `python -m amplpy.modules uninstall <mod> ...` | Remove modules |
| `python -m amplpy.modules update ... --upgrade` | Upgrade AMPL/solver versions |
| `python -m amplpy.modules run ampl -vvq` | Run ampl in module environment |
| `python -m amplpy.modules find <solver>` | Path to solver executable |
| `python -m amplpy.modules path` | PATH segment for modules |
| `python -m amplpy.modules requirements` | Generate requirements.txt for PyPI ampl modules |

### Programmatic API

```python
from amplpy import modules

modules.installed()
modules.available()
modules.install("cplex")
modules.uninstall("cplex")
modules.load()   # force module solvers if standalone AMPL also present
```

### Using modules from amplpy

Installed modules load by default when `AMPL()` is instantiated:

```python
from amplpy import AMPL
ampl = AMPL()
ampl.solve(solver="highs")
```

If another AMPL install exists on PATH and you want module solvers:

```python
from amplpy import AMPL, modules
modules.load()
ampl = AMPL()
```

### Deployment

- **Recommended:** `amplpy.modules` in Docker/cloud (see getting-started Docker snippet).
- **Alternative:** standalone AMPL on PATH (amplpy finds existing install).
- Generate locked deps: `python -m amplpy.modules requirements` → `--index-url https://pypi.ampl.com`

Docs: https://dev.ampl.com/ampl/python/modules.html | https://amplpy.ampl.com/en/latest/getting-started.html

---

## When to activate

- Build or refactor amplpy script, module, or notebook
- Load data from pandas, polars, CSV, Excel, Sheets, SQL
- Expose AMPL as API or batch job
- Parameter update / re-solve loops
- Extract solutions, `get_data` expressions, exports
- Colab setup (`ampl_notebook`, modules, license)
- Parallel model solves (separate AMPL sessions)

---

## Verified reference library

| Topic | URL |
|-------|-----|
| amplpy manual (use /en/latest/ if root times out) | https://amplpy.ampl.com/en/latest/ |
| Best practices (primary) | https://dev.ampl.com/ampl/best-practices/amplpy-best-practices.html |
| AMPL modules / install | https://dev.ampl.com/ampl/python/modules.html |
| Colab catalog | https://colab.ampl.com |
| MO-Book | https://mobook.ampl.com |
| Solver options | https://dev.ampl.com/solvers/index.html |
| HiGHS options (IIS) | https://dev.ampl.com/solvers/highs/options.html |
| MP features (solve codes) | https://mp.ampl.com/features-guide.html |

### amplpy manual sections (verified)

- Introduction, Initial Setup, Quick start
- Class structure: `AMPL`, entities, data relations
- API Reference: AMPL classes, algebraic entities, exceptions
- Examples 1–5: first steps, options, assign data & solve, efficient frontier, heuristic

### Colab notebooks (verified titles)

- *Quick Start using Pandas dataframes*
- *Quick Start using lists and dictionaries*
- *Jupyter Notebook Integration*
- *Logistic Regression with amplpy*
- *AMPL - solve multiple models in parallel*
- AMPL Development Tutorials 4–6 (Python Benders, parallel subproblems, ampls)
- *Demand prediction and Optimization with scikit-learn & Amplpy*

---

## Conditional block: when you have internet access

```
IF you have internet access (WebFetch, browser, or curl):

  1. FETCH https://amplpy.ampl.com/en/latest/ for API signatures when unsure
     (AMPL.read, set_data, get_parameter, solve, get_solution, get_data).

  2. FETCH https://dev.ampl.com/ampl/best-practices/amplpy-best-practices.html
     for data-loading and solve patterns — cite section numbers in advice.

  3. FETCH https://dev.ampl.com/ampl/python/modules.html for install, available
     modules, CLI commands, and programmatic modules API.

  4. FETCH https://dev.ampl.com/solvers/<solver>/options.html when setting
     solver kwargs from Python.

  5. FETCH https://colab.ampl.com for notebook titles matching the task
     (quick start, parallel solve, sklearn integration).

  6. If root amplpy.ampl.com times out, use /en/latest/ only.

IF you do NOT have internet access:

  Use patterns in this specification.
  Warn on version-specific API details.
```

---

## Standard amplpy workflow

### 1. Environment

Use the **AMPL installation** and **amplpy.modules** sections above. Minimal local setup:

```bash
python -m pip install amplpy --upgrade
python -m amplpy.modules install highs
python -m amplpy.modules activate <LICENSE_UUID>
```

**Colab / Jupyter:**

```python
from amplpy import AMPL, ampl_notebook
ampl = ampl_notebook(
    modules=["highs", "gurobi"],
    license_uuid="default",
)
```

### 2. Session

```python
from amplpy import AMPL

ampl = AMPL()
try:
    ampl.read("model.mod")          # preferred for > ~20 lines
    # ampl.eval("...")               # small snippets only
    _load_data(ampl)
    _configure_and_solve(ampl)
    return _extract_results(ampl)
finally:
    ampl.close()
```

### 3. Data loading

| Source | Pattern |
|--------|---------|
| List / keys | `ampl.set["FOOD"] = ["A", "B"]` |
| Dict | `ampl.param["cost"] = {"A": 1.0, ...}` |
| pandas (index = set) | `ampl.set_data(df, "FOOD")` |
| 2D parameter | `ampl.get_parameter("amt").set_values(df_or_dict)` |
| polars | convert to pandas first |
| Large CSV | table handlers (`amplcsv`) — not Python loops |

**Partial parameter update (re-solve):**

**Preferred: amplpy:**

```python
cost = ampl.get_parameter("cost")
cost.set_values({"BEEF": 5.01})
ampl.solve()
```

**Pure AMPL:**

```ampl
let cost['BEEF'] := 5.01;
solve;
```

### 4. Options and solve

**Preferred: amplpy:**

```python
ampl.option['presolve'] = 0
ampl.solve(
    solver="gurobi",
    mp_options="timelimit=300 mipgap=0.01 outlev=1",
)

assert ampl.solve_result == "solved", (
    f"solve failed: {ampl.solve_result} "
    f"({ampl.get_value('solve_result_num')})"
)
```

**Pure AMPL:**

```ampl
option solver highs;
option mp_options 'outlev=1 lim:time=120';
solve;

option solver gurobi;
option gurobi_options 'timelimit=300 mipgap=0.01 outlev=1';
solve;
```

**Solve result codes** (see features guide): 0–99 solved; 200–299 infeasible; 300+ unbounded/limit/failure.

### 5. Results

**Preferred: amplpy:**

```python
obj = ampl.obj["Total_Cost"].value()
df = ampl.var["Ship"].to_pandas()
wide = ampl.get_solution(flat=False, zeros=False)
derived = ampl.get_data("{j in FOOD} 100*Buy[j]/Buy[j].ub").to_pandas()
```

**Pure AMPL:**

```ampl
display Total_Cost;
display Ship;
display {j in FOOD} 100*Buy[j]/Buy[j].ub;
```

### 6. Infeasibility (IIS)

**HiGHS (open-source — works on Community Edition):**

**Preferred: amplpy:**

```python
ampl.solve(
    solver="highs",
    mp_options="iisfind=1",
    highs_options="outlev=1 iis:strategy=8",
)
if ampl.solve_result == "infeasible":
    var_iis, con_iis = ampl.get_iis()
```

**Pure AMPL:**

```ampl
option solver highs;
option mp_options 'iisfind=1';
option highs_options 'outlev=1 iis:strategy=8';
solve;
display {i in 1.._ncons: con[i].iis} (conname[i]);
```

HiGHS IIS options: `iis:strategy` (sum of flags: 8 = true IIS, 16 = relaxation IIS for MIP), `lim:iis_time_limit` — https://dev.ampl.com/solvers/highs/options.html

**Gurobi (commercial):**

**Preferred: amplpy:**

```python
ampl.solve(solver="gurobi", gurobi_options="outlev=1 iis=1")
if ampl.solve_result == "infeasible":
    var_iis, con_iis = ampl.get_iis()
```

**Pure AMPL:**

```ampl
option solver gurobi;
option gurobi_options 'outlev=1 iis=1';
option presolve 0;
solve;
display {i in 1.._ncons: con[i].iis} (conname[i]);
```

Delegate interpretation to **ampl-debugger**.

---

## Project layout (recommended)

```text
project/
├── model.mod
├── data/
│   └── instance.json
├── src/
│   ├── load_data.py      # pandas → AMPL
│   ├── solve.py          # options, solve, assert
│   └── extract.py        # results → dict/dataframe
├── run.py
└── tests/
    └── test_small_instance.py
```

---

## Patterns by use case

### Notebook (MO-Book / Colab style)

- One cell: install + `ampl_notebook`
- One cell: `read("model.mod")`
- One cell: load data from inline dict or CSV
- One cell: solve + display objective + `to_pandas()`

### Scenario loop

```python
for scenario in scenarios:
    demand.set_values(scenario.demand)
    ampl.solve()
    results.append({"id": scenario.id, "obj": ampl.obj["Profit"].value()})
```

Do **not** rebuild model inside loop.

### FastAPI / worker

- One `AMPL()` per worker process (not per request thread)
- Timeout on solve via `lim:time`
- Always `close()` in shutdown hook
- Return JSON from `get_solution` or curated extracts

### Parallel models

See Colab *AMPL - solve multiple models in parallel* when online — separate AMPL instances or documented parallel pattern.

### sklearn + amplpy

See Colab *Demand prediction and Optimization with scikit-learn & Amplpy* — ML predicts parameters; amplpy optimizes decisions.

---

## Anti-patterns

| Anti-pattern | Fix |
|--------------|-----|
| Nested Python loops for every param | Vectorized `set_values`, `set_data`, table handlers |
| Re-read `.mod` every solve | Update params only |

(Large `eval()` blocks, ignoring `solve_result`, missing `ampl.close()`, and hard-coded license UUIDs are covered by [`rules/ampl-model-structure.md`](../../rules/ampl-model-structure.md), [`rules/ampl-verified-solve.md`](../../rules/ampl-verified-solve.md), and [`rules/ampl-session-hygiene.md`](../../rules/ampl-session-hygiene.md) — not repeated here.)

---

## Implementation workflow

1. **Read** existing model files and data schema
2. **Choose** load pattern (dict / pandas / table handler)
3. **Implement** minimal driver with solve assert
4. **Extract** results as user needs (pandas, JSON, SQL)
5. **Self-check** against best-practices sections 1–9
6. **Hand off** to **ampl-supervisor** for audit if production

---

## Output format

Deliver:

```markdown
## Approach
## Files changed / created
## Code
(full runnable snippets or paths)
## How to run
## Dependencies (modules, license)
## Verification
(expected solve_result and sample output)
```

---

## Coordination with other skills and agents

**Skill vs. agent:** `ampl-debugger`, `ampl-explainer`, and `ampl-supervisor` below are agents — delegating means a separate context investigates and returns a report. Everything else is a skill — using it means loading new instructions into this same conversation.

| Need | Delegate to |
|------|-------------|
| Install amplpy / license / modules | **ampl-installer** |
| Solver callbacks, lazy constraints, cuts into the live solver matrix (ampls) | **ampl-callbacks** |
| Solver option tuning | **ampl-tuner** |
| New constraints / real-world logic | **ampl-modeler** |
| IIS diagnosis | **ampl-debugger** |
| Explain model | **ampl-explainer** |
| Code review | **ampl-supervisor** |
| Energy / SC domain `.mod` | **ampl-energy** / **ampl-supply-chain** |
