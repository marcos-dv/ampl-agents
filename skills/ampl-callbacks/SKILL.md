---
name: ampl-callbacks
description: Expert in AMPL solver callbacks via ampls (AMPL Solver Libraries): amplpy_gurobi, amplpy_cplex, amplpy_xpress, amplpy_copt. Use for GenericCallback, lazy constraints, user cuts, subtour elimination, Benders cuts added to the solver matrix, heuristic solution injection, custom stopping criteria, and solve monitoring. Knows ampls.ampl.com API, to_ampls / import_ampls_solution, and the Where / Value / CutDirection enums.
---

# AMPL Callbacks Skill (ampls)

> Always-on constraints ([verified solve](../../rules/ampl-verified-solve.md), [model structure](../../rules/ampl-model-structure.md), [session hygiene](../../rules/ampl-session-hygiene.md), [verified references](../../rules/ampl-verified-references.md)) live in [`rules/`](../../rules/) and apply whenever this skill is active.

## Mission

**ampls** (AMPL Solver Libraries) hands you the *solver-level* model built from an AMPL `.nl` file, lets you register a callback that runs inside branch and bound, and imports the result back into AMPL. It is Python-only: AMPL script `solve;` has no callback hook.

Use it for the five things AMPL scripting cannot do:

1. **Lazy constraints**: added only when a candidate integer solution violates them (subtour elimination, connectivity, no-goods).
2. **User cuts**: strengthen node relaxations (max-flow/min-cut, covers, custom cuts).
3. **Custom termination**: stop on a business criterion the solver cannot express.
4. **In-place cuts across iterations**: Benders / column generation adding rows or columns to the *same* matrix instead of re-solving a rebuilt model.
5. **Heuristic solution injection**: hand the solver a solution your own code built.

Model structure stays in `.mod`; only the algorithm is Python.

**Challenge the premise first.** Most "I need a callback" requests are a solver option (`lim:time`, `mip:gap`, `lim:nodes` → **ampl-tuner**) or a reformulation (**ampl-modeler**). Callbacks cost portability, thread-safety, and debuggability. Recommend the cheapest of the three that works, and say so out loud.

---

## Install and solver support

**The roster and versions change, so check them; never quote this file.** One `amplpy-<solver>` package per solver, alongside `amplpy`:

| Package | Solver | Import alias | Check live |
|---------|--------|--------------|------------|
| `amplpy-gurobi` | Gurobi | `import amplpy_gurobi as ampls` | https://pypi.org/project/amplpy-gurobi/ |
| `amplpy-cplex` | CPLEX | `import amplpy_cplex as ampls` | https://pypi.org/project/amplpy-cplex/ |
| `amplpy-xpress` | Xpress | `import amplpy_xpress as ampls` | https://pypi.org/project/amplpy-xpress/ |
| `amplpy-copt` | COPT | `import amplpy_copt as ampls` | https://pypi.org/project/amplpy-copt/ |

```bash
python -m pip install amplpy amplpy-gurobi        # One package per solver
python -m pip index versions amplpy-copt          # Existence + versions, no install
```

Verify before promising any solver, especially one absent from the table (a package may have been added since): the project page `https://pypi.org/project/amplpy-<solver>/` 404s if none exists; [the ampls Python index](https://ampls.ampl.com/en/latest/python/index.html) shows which packages the docs cover; [the changelog](https://ampls.ampl.com/en/latest/cpp/changes.html) shows what changed per version.

*Snapshot while writing this skill (2026-08-21): the four above existed at `0.2.4`; `amplpy-highs`, `-scip`, `-cbc`, `-mosek`, `-gcg`, and a bare `ampls` did not. Re-check rather than repeating it.*

**Facts to state, not guess:**

- Callbacks need a **commercial solver license**. At that snapshot no open-source solver (HiGHS, CBC, SCIP, GCG) had an ampls package. Re-check before telling a user their solver is unsupported; point them at [AMPL CE](https://ampl.com/ce) for trials.
- `pip install ampls` is **not** a thing. `ampls` is the *alias* convention in the official examples; the symbols come from whichever `amplpy_<solver>` package you imported.
- Only `amplpy_gurobi` and `amplpy_cplex` have published reference pages. Xpress and COPT ship packages and appear in the examples, but treat their **solver-specific** (non-generic) methods as unverified unless you can `dir()` the module.

---

## The four-step workflow

```python
import amplpy_gurobi as ampls                       # ampls layer for the chosen solver

ampl = AMPL()                                       # One AMPL session per worker process
try:
    ampl.read("model.mod")                          # Structure in .mod, data from Python
    model = ampl.to_ampls("gurobi")                 # 1. Export to the solver-level model
    model.enable_lazy_constraints()                 # Before optimize; for lazies only
    model.set_callback(MyCallback())                # 2. Register the callback
    model.optimize()                                # 3. Solve via the native solver API
    if model.get_status() == ampls.Status.OPTIMAL:  # Verified outcome comes from HERE
        ampl.import_ampls_solution(model)           # 4. Solution back into AMPL
finally:
    ampl.close()                                    # Always release the session
```

- `ampl.to_ampls(driver, options=None)`: `options` is a list of AMPL driver options, e.g. `["outlev=1", "mip:return_gap=7"]`.
- `ampl.import_ampls_solution(model, number=None, import_entities=False, keep_files=False)`: `import_entities=True` brings ampls-added constraints back into the amplpy model; `keep_files=True` keeps the `.nl`/`.row`/`.col` files for debugging name mapping.
- **Legacy names are gone, not deprecated.** Verified on amplpy `0.16.0` + amplpy_gurobi `0.2.2`: `amplpy.AMPL` has `to_ampls` and `import_ampls_solution` but **no** `exportGurobiModel`, `export_gurobi_model`, or `import_solution` (renamed in ampls 0.2.3). Scripts using those need updating before anything runs.

### Verified solve, ampls edition

`optimize()` bypasses `solve;`, so **`ampl.solve_result` is not the authority here.** Report `model.get_status()` against `ampls.Status` (`OPTIMAL`, `INFEASIBLE`, `UNBOUNDED`, `LIMIT_ITERATION`, `LIMIT_NODE`, `LIMIT_TIME`, `LIMIT_SOLUTION`, `INTERRUPTED`, `UNKNOWN`, `NOTMAPPED`), plus `model.get_obj()`. A callback returning `-1` yields `INTERRUPTED`, **not** a proven optimum; never call that "optimal".

To carry the gap into AMPL after an interrupted solve, call `model.set_option("mip:return_gap", 7)` before `optimize()`, then read `ampl.get_value("Initial.relmipgap")` once the solution is imported (from the `callbacks_stopping` example).

---

## API surface

Confirmed against the published reference **and** `dir()` on an installed `amplpy_gurobi 0.2.2`. Where they disagree, the installed module wins.

### `ampls.AMPLModel`: the solver-level model

| Method | Purpose |
|--------|---------|
| `optimize()` / `get_status()` / `get_obj()` | Solve; status; objective |
| `set_callback(cb)` | Register a callback (before `optimize`) |
| `enable_lazy_constraints()` | **Once, before `optimize`**, if the callback adds lazies |
| `get_solution_vector()` / `get_solution_dict()` | Solution as list / `{name: value}` |
| `get_var_map()` / `get_var_map_inverse()` / `get_var_map_filtered(prefix)` | AMPL instance name ↔ column index; use the filtered form instead of pulling a huge map |
| `get_con_map()` / `get_con_map_inverse()` / `get_con_map_filtered(prefix)` | Same for rows |
| `get_num_vars()` / `get_num_cons()` | Sizes |
| `set_option(name, value)`, `get_int_option`, `get_double_option`, `get_string_option`, `get_options()` | AMPL **driver** options (names from `dev.ampl.com/solvers/<solver>/options.html`) |
| `set_ampl_parameter`, `get_ampl_int_parameter`, `get_ampl_double_parameter` | Portable parameter aliases |
| `add_constraint(vars, coeffs, direction, rhs, name="")` | Add a row outside a callback (0.2.0+); takes names or column indices |
| `add_variable(...)` | Add a column; the column-generation counterpart |
| `record(entity)` / `get_recorded_entities(export_to_ampl=True)` | Track ampls-added rows/columns so AMPL can be told |
| `write_sol(path)`, `get_file_name()`, `print_model_vars(only_non_zero)`, `refresh()`, `error(code)`, `get_dual_vector()` | Output and diagnostics |

Solver-native escape hatches: `get_grb_model()`, `get_grb_env()`, `get_double_attr`, `get_int_attr`, `set_param` (Gurobi); `get_cpxlp()`, `get_cpxenv()`, `set_param` (CPLEX).

### `ampls.GenericCallback`: subclass this

Override **`run()`**; return `0` to continue, `-1` to interrupt.

| Method | Purpose |
|--------|---------|
| `get_ampl_where()` | Mapped stage; compare against `ampls.Where.*` |
| `get_where()` / `get_where_string()` | Raw solver stage code / name (for `NOTMAPPED` diagnostics) |
| `get_value(ampls.Value.X)` / `get_value_array(...)` | Mapped scalar / vector |
| `get_obj()` / `get_solution_vector()` / `get_solution_dict()` | Incumbent and candidate solution (stage-dependent) |
| `get_var_map()` / `get_var_map_inverse(prefix)` | Name ↔ index inside the callback |
| `add_lazy(vars, coeffs, direction, rhs)` | Lazy constraint by **AMPL variable names** |
| `add_cut(vars, coeffs, direction, rhs)` | User cut by AMPL variable names |
| `add_lazy_indices(...)` / `add_cut_indices(...)` | Same by column index, faster in hot loops. Note singular `cut`; argument lists shift between versions, so check `help()` |
| `set_heuristic_solution(nvars, indices, values)` | Inject a solution you computed yourself |
| `add_variable(...)` / `record(entity)` | Add a column mid-solve / track it |
| `set_debug_cuts(flag)` | Log submitted cuts; the first switch to flip when a cut misbehaves |
| `get_message()` | Text the solver was about to print (only at `Where.MSG`) |
| `can_do(ampls.CanDo.X)` | Whether an action is available at this stop: `GET_MIP_SOLUTION`, `GET_LP_SOLUTION`, `IMPORT_SOLUTION`, `ADD_LAZY_CONSTRAINT`, `ADD_USER_CUT` |

## Pattern 1: Monitor, and stop on your own criterion

Return `-1` to interrupt. Both criteria below come from the official `callbacks_stopping` example.

```python
class StoppingCallback(ampls.GenericCallback):               # Monitor + custom termination
    last_obj = last_time = None                              # Incumbent tracking

    def run(self):
        if self.get_ampl_where() != ampls.Where.MIPSOL:      # Judge at new solutions only
            return 0
        if self.get_value(ampls.Value.MIP_RELATIVEGAP) < 0.01:   # Gap good enough
            return -1                                        # -1 interrupts the solve
        obj = self.get_obj()                                 # Current incumbent
        if obj != self.last_obj:                             # Improved: reset the clock
            self.last_obj, self.last_time = obj, time.time()
        elif time.time() - self.last_time > 10:              # Stalled too long
            return -1
        return 0
```

For pure logging, use `Where.MSG` + `get_message()` to route solver output into `logging`; filter noise by only printing when `Value.MIP_OBJBOUND` changes. For gap/time/node limits the solver already has, use options (**ampl-tuner**); a callback earns its place only for criteria like "stalled improvement" or "an external queue said stop".

---

## Pattern 2: Lazy constraints and user cuts

Same shape, different stage and method. From the official `tsp_callback` example.

| | Lazy constraint | User cut |
|--|-----------------|----------|
| Stage | `Where.MIPSOL` (integer candidate) | `Where.MIPNODE` (fractional relaxation) |
| Method | `add_lazy(...)` | `add_cut(...)` |
| Semantics | **Required for correctness** | Valid but optional; the solver may discard it |

```python
class SubtourCallback(ampls.GenericCallback):                # xvars: column index -> arc
    def run(self):
        if self.get_ampl_where() != ampls.Where.MIPSOL:      # Lazies at MIPSOL only
            return 0
        try:
            sol = self.get_solution_vector()                 # Candidate integer solution
            arcs = {xvars[i]: sol[i] for i in xvars if abs(sol[i]) > 1e-5}
            for grp in connected_components(arcs)[1:]:       # >1 component = violated
                names = [ampls.tuple2var("Assign", i, j)     # AMPL instance names
                         for i in grp for j in grp if i != j]
                self.add_lazy(names, [1] * len(names),       # sum of internal arcs
                              ampls.CutDirection.LE, len(grp) - 1)   # <= |S| - 1
            return 0
        except Exception as exc:                             # Never let one escape
            print("callback error:", exc)                    # Tracebacks are swallowed
            return 1
```

Wiring, with the two easy-to-miss steps:

```python
model.enable_lazy_constraints()                      # MANDATORY before optimize for lazies
xvars = {idx: ampls.var2tuple(name)[1:]              # index -> index tuple, name dropped
         for name, idx in model.get_var_map_filtered("Assign").items()}
if SOLVER == "cplex":                                # CPLEX callbacks are not thread-safe
    model.set_option("threads", 1)                   # by default, so serialize here
```

Use `ampls.tuple2var("Assign", i, j)` → `Assign[i,j]` and `ampls.var2tuple(...)` to reverse it, never hand-built f-strings, since the names must match AMPL's exactly. For cuts, cap the separation rounds (the official example returns after 1000 node calls) and only submit a violation above tolerance.

---

## Pattern 3: Benders / column generation on one matrix

The reason ampls exists for decomposition: **add rows to the live matrix** instead of rebuilding the master. From *AMPL Development Tutorial 6/6*.

```python
solver_master = master.to_ampls(SOLVER)              # Export master once, keep it alive
while True:                                          # Benders iterations
    solver_master.optimize()                         # Re-solve warm from previous basis
    duals = solve_subproblems(solver_master.get_solution_vector())
    if converged(duals):
        break
    cut = solver_master.add_constraint(indices, coeffs,   # Row into the live matrix
                                      ampls.CutDirection.GE, rhs)
    solver_master.record(cut)                        # Remember it for the AMPL side

master.import_ampls_solution(solver_master, keep_files=True)  # Solution back to AMPL
master.eval(solver_master.get_recorded_entities())   # Replay added rows into AMPL
```

- Build the indices **once** with `get_var_map_filtered("FacilityOpen")`, not per iteration.
- `record()` + `get_recorded_entities()` (or `import_entities=True`) is how AMPL learns about rows created outside it. Skip it and the AMPL model no longer matches what was solved.
- The win is the warm start: basis, cuts, and node information survive across iterations. Compare against Tutorials 3–5 first: this is the most complex option and only pays when master re-solves dominate runtime. The `pattern_generation` example applies the same idea to cutting-stock column generation.

---

## Pattern 4: Inject a heuristic solution

`set_heuristic_solution(nvars, indices, values)` pushes in a solution your own code built: a greedy assignment, a repaired previous-day plan, a rounded relaxation. A good early incumbent prunes the tree while the solver still owns the optimality proof.

```python
    def run(self):                                          # Inside a GenericCallback
        if self.injected or not self.can_do(ampls.CanDo.IMPORT_SOLUTION):
            return 0                                        # One shot; stop may refuse
        sol = greedy_heuristic()                             # {instance name: value}
        cols = [self.col_of[n] for n in sol]                 # Columns to set
        self.set_heuristic_solution(len(cols), cols, [sol[n] for n in sol])
        self.injected = True                                # Do not repeat the work
        return 0
```

An infeasible injection is discarded silently, so validate in Python first and guard with `can_do`.

---

## Gotchas

| Gotcha | What to do |
|--------|------------|
| Forgot `enable_lazy_constraints()` | Call it once, before `optimize()`; lazies without it are undefined behaviour |
| CPLEX + callbacks + threads | CPLEX does not disable multithreading for callbacks, so `model.set_option("threads", 1)` or make the callback genuinely thread-safe (changelog: "implementation needs extra care") |
| Exception inside `run()` | `try/except`, log, `return 1`. An escaping exception loses the traceback at best |
| Variable name not in the map | Check `get_var_map_filtered(prefix)` is non-empty and holds the instances you expect before building cuts; `keep_files=True` lets you read the `.col` file |
| `get_solution_vector()` looks wrong | Stage-dependent: meaningful at `MIPSOL` (integer) and `MIPNODE` (fractional); at `Where.MIP` check `can_do(ampls.CanDo.GET_MIP_SOLUTION)` first |
| Cut submitted, nothing changes | `set_debug_cuts(True)` to see what was actually sent, then check direction and rhs sign |
| Heuristic solution ignored | Infeasible, or the stop disallowed it; guard with `can_do(...IMPORT_SOLUTION)` and validate in Python |
| Interrupted solve called optimal | `-1` gives `Status.INTERRUPTED`; report the gap, not optimality |
| A cut the model needs for correctness | Must be `add_lazy`, never `add_cut` |
| Callback doing an option's job | Delegate to **ampl-tuner** |
| Solver-specific method on Xpress/COPT | Generic methods are safe; solver-native ones are documented only for Gurobi and CPLEX, so `dir()` before promising |
| Model built with `ampl.eval()` | Structure belongs in `.mod` ([rule](../../rules/ampl-model-structure.md)); callbacks need stable instance names |

---

## Conditional block: when you have internet access

```
IF the package is installed, dir()/help() outranks every doc page below;
the docs omit Value members and CutDirection.EQ that the bindings carry.

IF you have internet access (WebFetch, browser, or curl), FETCH before naming
anything:

  - python/examples.html: the seven official examples; copy the closest shape.
  - python/ref/ampls.html: AMPLModel / GenericCallback methods.
    python/ref/amplpy_gurobi.html or amplpy_cplex.html: solver-native methods.
  - cpp/reference.html: enum definitions.
    cpp/changes.html: renames vs the user's version (0.2.3 renamed
    import_solution -> import_ampls_solution; 0.2.0 added add_constraint).
  - pypi.org/project/amplpy-<solver>/ or `pip index versions amplpy-<solver>`:
    before claiming a package exists, a solver is unsupported, or a version.
  - dev.ampl.com/solvers/<solver>/options.html: before suggesting any option
    for to_ampls(..., options) or model.set_option().

  (ampls pages are under https://ampls.ampl.com/en/latest/; see the reference
  library below for full URLs.)

IF you do NOT have internet access:

  Use the API tables here (verified against ampls.ampl.com, PyPI, and dir() on
  amplpy_gurobi 0.2.2). Mark anything outside them "unverified online". Never
  quote a version from this file; call it a snapshot and give the user the
  command to check.
```

---

## Implementation workflow

1. **Challenge the premise**: solver option (**ampl-tuner**) or formulation fix (**ampl-modeler**)? Say so if it is.
2. **Confirm solver and package**: Gurobi, CPLEX, Xpress, or COPT, licensed, with an `amplpy-<solver>` package that exists. On HiGHS/CBC/SCIP, callbacks are unavailable; offer the option/reformulation path.
3. **Keep the model in `.mod`**, data from Python.
4. **Pick the stage**: `MIPSOL` for lazies and stopping, `MIPNODE` for cuts and injection, `MSG`/`PRESOLVE` for monitoring.
5. **Build the name/index map once**, outside the callback.
6. **Write `run()` defensively**: one stage check, violation tolerance, `try/except`, explicit return code.
7. **Wire it**: `to_ampls` → `enable_lazy_constraints` (if needed) → `threads=1` for CPLEX → `set_callback` → `optimize`.
8. **Verify**: report `get_status()` and `get_obj()` from the actual run, then `import_ampls_solution`.
9. **Compare against the no-callback baseline**: a callback that does not beat plain `ampl.solve()` on the user's instances is not worth its maintenance cost. Report both times.

---

## Output format

Sections, in order: **Approach** (why a callback, and what an option or reformulation would have done) · **Files changed/created** · **Code** (`model.mod` + driver, runnable) · **How to run** (packages, solver, license) · **Verification** (ampls `Status` + objective from the actual `optimize()`, plus the baseline comparison) · **Caveats** (thread settings, lazy vs cut, portability across the four solvers).

---

## Verified reference library

Full URL list in [`references/references.md` §4](../../references/references.md), the canonical library for this repo. Most-used entries:

| Topic | URL |
|-------|-----|
| Python examples (7, full source) | https://ampls.ampl.com/en/latest/python/examples.html |
| `ampls` Python reference | https://ampls.ampl.com/en/latest/python/ref/ampls.html |
| `amplpy_gurobi` / `amplpy_cplex` reference | https://ampls.ampl.com/en/latest/python/ref/amplpy_gurobi.html |
| C++ reference (fullest enum docs) | https://ampls.ampl.com/en/latest/cpp/reference.html |
| Changelog (renames per version) | https://ampls.ampl.com/en/latest/cpp/changes.html |
| Usage: generic / specific / native | https://ampls.ampl.com/en/latest/general/usage.html |
| `to_ampls` / `import_ampls_solution` | https://amplpy.ampl.com/en/latest/classes/ampl.html#amplpy.AMPL.to_ampls |
| Benders with ampls (Tutorial 6/6) | https://ampl.com/colab/notebooks/ampl-development-tutorial-66-implementing-benders-decomposition-with-ampls.html |
| PyPI project (per solver) | `https://pypi.org/project/amplpy-<solver>/` |
| Solver options | https://dev.ampl.com/solvers/index.html |

**Official examples, by what they show:** `callbacks_first` (every stage, `Where`/`Value`/`CanDo`) · `callbacks_stopping` (gap and stall interrupts, `mip:return_gap`) · `tsp_callback` (lazy subtours, max-flow cuts, `tuple2var`) · `pattern_generation` (cutting stock, callback termination) · `load_model` (`to_ampls`, solution access) · `multiple_models` (several models, native APIs) · `options` (driver vs solver parameters).

---

## Coordination with other skills and agents

`ampl-debugger`, `ampl-explainer`, and `ampl-supervisor` are agents: a separate context investigates and reports. The rest are skills, loaded into this conversation.

| Need | Delegate to |
|------|-------------|
| A solver option instead of a callback | **ampl-tuner** |
| Reformulate so no callback is needed | **ampl-modeler** (or **ampl-energy** / **ampl-supply-chain** for domain models that motivate subtours, Benders, or custom stopping) |
| Install packages, license the solver | **ampl-installer** |
| General amplpy driver, data, results, parallel solves | **ampl-python** |
| Callback runs but the model is infeasible | **ampl-debugger** |
| Explain why a cut is valid or a relaxation weak | **ampl-explainer** |
| Review a callback-driven production workflow | **ampl-supervisor** |
