# AMPL Agent References

**Canonical reference library** for the ampl-agents project. Every URL cited in a skill, agent, or rule should appear in this file. Agents should cite links listed here (or subpages on the same domains reached from these entry points). When online, fetch the specific page before inventing syntax or solver options.

**Preferred runtime:** amplpy in Python (`ampl.read`, `ampl.solve`, `ampl.get_data`, …) — Python shown first, pure AMPL second, in every skill/agent that has code examples.

---

## 1. AMPL & amplpy (install, API, IDE, licenses)

| Reference | URL | Use for |
|-----------|-----|---------|
| AMPL Resources (dev hub) | https://dev.ampl.com/ | Docs, solvers, amplpy guides |
| What's new on dev.ampl.com | https://dev.ampl.com/more/new.html | VS Code extension, Amplide deprecation |
| amplpy manual | https://amplpy.ampl.com/en/latest/ | API: `AMPL`, entities, `read`, `solve`, `get_solution` |
| amplpy getting started | https://amplpy.ampl.com/en/latest/getting-started.html | Install, Colab, Docker, first test |
| amplpy best practices | https://dev.ampl.com/ampl/best-practices/amplpy-best-practices.html | `read()` vs `eval()`, data load, solve checks, IIS |
| AMPL modules for Python | https://dev.ampl.com/ampl/python/modules.html | `amplpy.modules install/activate`, OSS vs commercial modules |
| PyPI AMPL modules index | https://pypi.ampl.com | Locked solver deps (`requirements.txt`, `--index-url`) |
| AMPL options (global) | https://dev.ampl.com/ampl/options.html | `presolve`, `linelim`, `substout` |
| AMPL Docker | https://dev.ampl.com/ampl/docker/index.html | Container images, reproducible deploy |
| AMPL install guide (dev, OS-specific) | https://dev.ampl.com/ampl/install.html | Python/Colab/Windows/macOS/Linux install commands, license activation |
| AMPL install guide (marketing) | https://ampl.com/ampl-install-guide/ | VS Code, CLI, portal bundle, license activation |
| **AMPL (Official) VS Code extension** | https://marketplace.visualstudio.com/items?itemName=AMPLOptimizationInc.ampl-plugin-official | Syntax, diagnostics, run `.mod` / `.run` |
| VS Code extension announcement | https://ampl.com/blog/official-ampl-extension-for-visual-studio/ | Official extension features |
| AMPL license portal | https://portal.ampl.com/ | Signup, UUID, solver trials, downloads |
| AMPL academia | https://ampl.com/academia/ | Free academic license |
| AMPL Community Edition | https://ampl.com/ce | Free license, OSS solvers, commercial solver trials |
| AMPL pricing | https://ampl.com/pricing/ | Commercial licenses |
| AMPL homepage | https://ampl.com/ | Product overview |
| AMPL Support Forum | https://discourse.ampl.com/ | Community help, error-topic search |
| AMPL IDE (Amplide) deprecation thread | https://discuss.ampl.com/t/ampl-ide-update/2194 | Do not recommend new Amplide installs |

---

## 2. MP modeling guide (formulation, logic, debugging)

| Topic | URL | Use for |
|-------|-----|---------|
| MP site (root) | https://mp.ampl.com/ | Hub |
| Modeling guide index | https://mp.ampl.com/model-guide.html | Table of contents for MP docs |
| Expressions (logic, NLP, PL, counting) | https://mp.ampl.com/modeling-expressions.html | `==>`, `atleast`, `numberof`, conic, reformulation |
| Multiple objectives | https://mp.ampl.com/modeling-mo.html | `obj:multi`, `.objweight`, lexicographic suffixes |
| Efficiency | https://mp.ampl.com/modeling-efficiency.html | Logic simplification, subexpressions, bounds |
| Numerical accuracy | https://mp.ampl.com/modeling-numerics.html | Scaling, big-M, `cvt:bigM` |
| Tools & details | https://mp.ampl.com/modeling-tools.html | Reformulation explorer, solution check, `acc:*` |
| Reformulation explorer | https://mp.ampl.com/modeling-tools.html#explore-the-reformulations | `writegraph=*.jsonl`, logic → algebra |
| **MP2NL meta-driver** | https://mp.ampl.com/modeling-tools.html#meta-driver-mp2nl | Logic / multi-obj on NLP/MINLP solvers via `mp2nl` |
| Troubleshooting | https://mp.ampl.com/modeling-troublesh.html | Export model, presolve, support bundle |
| Features guide | https://mp.ampl.com/features-guide.html | IIS, unbounded rays, `solve_result` codes |
| Reference models | https://mp.ampl.com/models.html | Example models (including infeasible / IIS) |

---

## 3. Solvers (selection, options, capability matrix)

| Reference | URL | Use for |
|-----------|-----|---------|
| **Solver index** | https://dev.ampl.com/solvers/index.html | LP/MIP/NLP/MINLP/conic capability matrix |
| Solver docs (hub) | https://dev.ampl.com/solvers/ | Entry to all solver pages |
| Per-solver options (template) | https://dev.ampl.com/solvers/<solver>/options.html | Replace `<solver>` with name below |

### Open-source (via `amplpy.modules`)

| Module | Options page | Typical use |
|--------|--------------|-------------|
| **highs** | https://dev.ampl.com/solvers/highs/options.html | LP, MILP; **IIS** (`iis:strategy`, `lim:iis_time_limit`) |
| **cbc** | https://dev.ampl.com/solvers/cbc/options.html | MILP |
| **coin** | https://dev.ampl.com/solvers/coin/options.html | Bundle: CBC, Couenne, Ipopt, Bonmin |
| **scip** | https://dev.ampl.com/solvers/scip/options.html | MIP |
| **gcg** | https://dev.ampl.com/solvers/gcg/options.html | Column generation |
| **open** | https://dev.ampl.com/ampl/python/modules.html | All OSS modules |
| **gokestrel** | https://dev.ampl.com/ampl/python/modules.html (`gokestrel` module) | NEOS Server via Kestrel (Colab) |

Install: `python -m amplpy.modules install highs gurobi` — see [modules](https://dev.ampl.com/ampl/python/modules.html).

### Commercial (license required)

| Solver | Options page | Typical use |
|--------|--------------|-------------|
| **gurobi** | https://dev.ampl.com/solvers/gurobi/options.html | MIP, LP, QP, MIQCP, conic, logical (MP) |
| **cplex** | https://dev.ampl.com/solvers/cplex/options.html | LP, MIP, QP |
| **xpress** | https://dev.ampl.com/solvers/xpress/options.html | LP, MIP, QP, MIQCP |
| **copt** | https://dev.ampl.com/solvers/copt/options.html | LP, MIP, QP, conic, local NLP |
| **mosek** | https://dev.ampl.com/solvers/mosek/options.html | Conic, SOCP, QP |
| **knitro** | https://dev.ampl.com/solvers/knitro/options.html | NLP, MINLP (e.g. UC MINLP) |
| **ipopt** | https://dev.ampl.com/solvers/ipopt/options.html | NLP (local; `coin` module) |
| **baron** | https://dev.ampl.com/solvers/baron/options.html | Global NLP, MINLP |
| **conopt** | https://dev.ampl.com/solvers/conopt/options.html | Nonlinear (local) |
| **snopt** | https://dev.ampl.com/solvers/snopt/options.html | Nonlinear (local) |
| **minos** | https://dev.ampl.com/solvers/minos/options.html | Nonlinear (local) |
| **loqo** | https://dev.ampl.com/solvers/loqo/options.html | Nonlinear (local) |
| **lgo** | https://dev.ampl.com/solvers/lgo/options.html | Global optimization |
| **lindoglobal** | https://dev.ampl.com/solvers/lindoglobal/options.html | Global optimization |
| **ilogcp** | https://dev.ampl.com/solvers/ilogcp/options.html | Constraint programming |

### Meta-drivers

| Driver | Options page | Typical use |
|--------|--------------|-------------|
| **mp2nl** | https://dev.ampl.com/solvers/mp2nl/options.html | Reformulate MP logic / multi-obj for Knitro, Ipopt, Baron, … |

**IIS support (verify on options pages):** HiGHS, Gurobi, CPLEX, COPT, Xpress. Not typically: MOSEK, CBC, SCIP.

**Option namespaces (Gurobi example):** `acc:`, `alg:`, `bar:`, `cut:`, `cvt:`, `iis:`, `lim:`, `lp:`, `mip:` — see solver options doc.

---

## 4. ampls (AMPL Solver Libraries): solver callbacks

Python-only, commercial-solver-only layer that exposes the solver-level model for callbacks, lazy constraints, user cuts, and in-place cut addition. Used by **ampl-callbacks**.

| Reference | URL | Use for |
|-----------|-----|---------|
| **ampls docs root** | https://ampls.ampl.com/ | Hub |
| Python solver libraries index | https://ampls.ampl.com/en/latest/python/index.html | Install, reference pages |
| **Python examples (7, full source)** | https://ampls.ampl.com/en/latest/python/examples.html | `callbacks_first`, `callbacks_stopping`, `tsp_callback`, `pattern_generation`, `load_model`, `multiple_models`, `options` |
| `ampls` Python reference | https://ampls.ampl.com/en/latest/python/ref/ampls.html | `AMPLModel`, `GenericCallback`, `CBWhere`, `CutDirection`, `Status` |
| `amplpy_gurobi` reference | https://ampls.ampl.com/en/latest/python/ref/amplpy_gurobi.html | `GurobiModel`, `GurobiCallback`, `getGRBmodel` |
| `amplpy_cplex` reference | https://ampls.ampl.com/en/latest/python/ref/amplpy_cplex.html | `CPLEXModel`, `getCPXLP`, `setParam` |
| **PyPI project (per solver)** | `https://pypi.org/project/amplpy-<solver>/` | Live existence + current version (404 = no package) |
| amplpy methods injected by ampls | https://ampls.ampl.com/en/latest/python/ref/amplpy.html | `exportModel`, `exportGurobiModel`, `import_ampls_solution` |
| Python architecture | https://ampls.ampl.com/en/latest/python/architecture.html | What `import amplpy_<solver>` adds to `amplpy.AMPL` |
| **C++ reference (exhaustive enums)** | https://ampls.ampl.com/en/latest/cpp/reference.html | `Where::CBWhere`, `Value::CBValue`, `Status`, `enableLazyConstraints` |
| Usage (generic / solver-specific / native) | https://ampls.ampl.com/en/latest/general/usage.html | Choosing the portability level |
| Structure & architecture | https://ampls.ampl.com/en/latest/general/structure.html | `SolverDriver`, `AMPLModel`, `BaseCallback` tiers |
| Changelog | https://ampls.ampl.com/en/latest/cpp/changes.html | Renames per version (0.2.3 `import_ampls_solution`, 0.2.0 `add_constraint`) |
| C++ examples | https://ampls.ampl.com/en/latest/cpp/examples.html | Information callback, C++ equivalents |
| `amplpy.AMPL.to_ampls` | https://amplpy.ampl.com/en/latest/classes/ampl.html#amplpy.AMPL.to_ampls | `to_ampls(driver, options=None)` |
| `amplpy.AMPL.import_ampls_solution` | https://amplpy.ampl.com/en/latest/classes/ampl.html#amplpy.AMPL.import_ampls_solution | `(model, number, import_entities, keep_files)` |

**PyPI packages (check live, do not quote):** one project page per solver at `https://pypi.org/project/amplpy-<solver>/` (404 = no such package), or `python -m pip index versions amplpy-<solver>`. Snapshot on 2026-08-21: `amplpy-gurobi`, `amplpy-cplex`, `amplpy-xpress`, `amplpy-copt` at `0.2.4`; nothing for HiGHS, CBC, SCIP, GCG. When the package is installed, `dir()` on the module is more current than any doc page: the published Python reference omits enum members that the bindings carry.

### Colab notebooks using ampls

| Title | URL | Relevant skills |
|-------|-----|-----------------|
| *AMPL Development Tutorial 6/6 – Implementing Benders Decomposition with ampls* | https://ampl.com/colab/notebooks/ampl-development-tutorial-66-implementing-benders-decomposition-with-ampls.html | ampl-callbacks, ampl-python |
| *AMPL Development Tutorial 5/6 – Parallelizing Subproblem Solves in Benders Decomposition* | https://ampl.com/colab/notebooks/ampl-development-tutorial-56-parallelizing-subproblem-solves-in-benders-decomposition.html | ampl-callbacks, ampl-python |
| *AMPL Development Tutorial 4/6 – Benders Decomposition via PYTHON scripting* | https://ampl.com/colab/notebooks/ampl-development-tutorial-46-benders-decomposition-via-python-scripting.html | ampl-callbacks, ampl-python |

---

## 5. AMPL Model Colaboratory (examples & patterns)

| Reference | URL | Use for |
|-----------|-----|---------|
| **Catalog** | https://colab.ampl.com | All notebooks; zero-install Colab path |
| Supply chain tag | https://colab.ampl.com/tags/supply_chain.html | Network MIP, warehouse location |
| Electric power tag | https://colab.ampl.com/tags/electric-power-industry.html | UC, OPF, BESS, capacity expansion (18 notebooks — see below) |
| Nonlinear tag | https://colab.ampl.com/tags/nonlinear.html | NLP, MINLP, pooling, geometry, transportation |
| Solver tuning tag | https://colab.ampl.com/tags/tuning.html | Manual Xpress tuning, MP + amplpy |
| **mp2nl module** (3 notebooks) | https://colab.ampl.com/modules/mp2nl.html | MP2NL + Knitro examples |

### Electric power tag — full notebook list (verified, `ampl-energy`)

1. *Battery Energy Storage System (BESS) Evaluation Model*
2. *Bilevel Markets*
3. *Capacity expansion of power generation*
4. *Hydrothermal Scheduling Problem with Conic Programming*
5. *Network design with redundancy*
6. *Optimal Power Flow — Bus Injection Model (BIM)*
7. *OPF BIM with phase-shifting and tap-changing transformers*
8. *OPF — DC Power Flow*
9. *OPF — conventional Power Flow*
10. *OPF — data management*
11. *Power Generation Portfolio Optimization*
12. *Power System Optimization with Amplpower package*
13. *Unit Commitment MINLP with Knitro*
14. *Unit Commitment Problem — Power Grid Lib*
15. *Unit Commitment for Colombia's Energy Market*
16. *Unit Commitment for Electrical Power Generation*
17. *Using multiple objectives in your model*
18. *Warm start solvers with snapshot*

### Notebooks with direct URLs (cited in skills/agents)

| Title | URL | Relevant skills/agents |
|-------|-----|-----------------|
| *Unit Commitment MINLP with Knitro* | https://colab.ampl.com/notebooks/unit-commitment-minlp-with-knitro.html | ampl-tuner, ampl-energy, ampl-modeler |
| *Using multiple objectives in your model* | https://colab.ampl.com/notebooks/using-multiple-objectives-in-your-model.html | ampl-tuner, ampl-modeler, ampl-energy, ampl-explainer |
| *Pooling Problem with Nonlinear and Setup Costs* | https://colab.ampl.com/notebooks/pooling-problem-with-nonlinear-and-setup-costs.html | ampl-tuner, ampl-modeler |
| *A Party Scheduling Problem with FICO Xpress* | https://colab.ampl.com/notebooks/a-party-scheduling-problem-with-fico-xpress.html | ampl-tuner, ampl-modeler |
| *Paintshop Color Change Scheduling with FICO Xpress* | https://colab.ampl.com/notebooks/paintshop-color-change-scheduling-with-fico-xpress.html | ampl-tuner |

### Notebooks cited by title (search on [catalog](https://colab.ampl.com))

| Title | Relevant skills/agents |
|-------|-----------------|
| *Quick Start using Pandas dataframes* | ampl-python, ampl-supervisor |
| *Quick Start using lists and dictionaries* | ampl-python, ampl-supervisor |
| *Jupyter Notebook Integration* | ampl-python |
| *AMPL - solve multiple models in parallel* | ampl-python |
| *Demand prediction and Optimization with scikit-learn & Amplpy* | ampl-python |
| *Debugging Model Infeasibility* | ampl-debugger |
| *Diagnose infeasibility* | ampl-debugger |
| *Solution check: discontinuous objective function* | ampl-debugger |
| *Identifying active constraints with Ampl#* | ampl-debugger |
| *Supply chain network* | ampl-supply-chain, ampl-modeler |
| *Warehouse location and transport* | ampl-supply-chain, ampl-modeler |
| *Travelling Salesman Problem with subtour elimination* | ampl-supply-chain |
| *Vehicle Routing Problem with Fair Profits and Time Windows* | ampl-supply-chain |
| *Formula 1 Scheduling and Routing* | ampl-supply-chain |
| *Dynamic routing example* | ampl-supply-chain |
| *Nonlinear transportation model* | ampl-modeler |
| *Simple sudoku solver using logical constraints* | ampl-modeler, ampl-explainer |
| *CP-style scheduling model with the numberof operator* | ampl-modeler, ampl-explainer |
| *Introduction to Linear and Integer Programming* | ampl-explainer |
| AMPL Development Tutorials 1–6 | ampl-modeler, ampl-python (facility location → Benders, parallel subproblems, ampls) |

---

## 6. MO-Book (theory + amplpy notebooks)

| Reference | URL | Use for |
|-----------|-----|---------|
| Index | https://mobook.ampl.com | *Hands-On Mathematical Optimization with AMPL* |
| Ch 1 — Mathematical Optimization | https://mobook.ampl.com/notebooks/01/01.00.html | Intro |
| Ch 2 — Linear Optimization | https://mobook.ampl.com/notebooks/02/02.00.html | LP |
| Ch 3 — Mixed Integer Linear Optimization | https://mobook.ampl.com/notebooks/03/03.00.html | MIP |
| Ch 4 — Network Optimization | https://mobook.ampl.com/notebooks/04/04.00.html | Networks (**ampl-supply-chain**) |
| Ch 5 — Convex Optimization | https://mobook.ampl.com/notebooks/05/05.00.html | Convex NLP |
| Ch 6 — Conic Optimization | https://mobook.ampl.com/notebooks/06/06.00.html | Conic |
| Ch 7 — Uncertainty | https://mobook.ampl.com/notebooks/07/07.00.html | Optimization meets reality |
| Ch 8 — Robust Optimization | https://mobook.ampl.com/notebooks/08/08.00.html | Robust |
| Ch 9 — Stochastic Optimization (economic dispatch) | https://mobook.ampl.com/notebooks/09/09.00.html | Stochastic (**ampl-energy**) |
| Ch 10 — Two-Stage Problems (OPF with recourse) | https://mobook.ampl.com/notebooks/10/10.00.html | Two-stage OPF (**ampl-energy**) |

Chapter URL pattern: `https://mobook.ampl.com/notebooks/<NN>/<NN>.00.html` for `NN` = `01` … `10`.

---

## 7. Skill/agent → reference map

Which sections matter most per skill or agent (full URLs are in §1–§6 above). `ampl-debugger`, `ampl-explainer`, and `ampl-supervisor` are [agents](../agents/); the rest are [skills](../skills/) — see the [root README](../README.md) for the distinction.

| Skill/agent | Primary references |
|-------|-------------------|
| **ampl-installer** | §1 (install, CE, academia, portal, Docker, VS Code, Amplide deprecation, support forum); §5 catalog + §6 MO-Book (zero-install path) |
| **ampl-modeler** | §2 MP guide; §3 solver index + options; §5 tags + notebooks; §6 MO-Book |
| **ampl-debugger** | §2 features-guide, troubleshooting, tools; §3 HiGHS + commercial IIS options; §5 debugging notebooks |
| **ampl-explainer** | §2 expressions, tools (reformulation explorer), MO; §3 HiGHS IIS; §5–§6 Colab + MO-Book; §1 best practices |
| **ampl-supervisor** | §1 best practices + API; §2 efficiency, expressions, numerics, tools; §3 solver index; §5 Quick Start notebooks |
| **ampl-tuner** | §3 all solver + mp2nl options; §2 MP2NL, modeling-mo, numerics; §5 tuning tag, mp2nl module, Party/Paintshop/UC notebooks |
| **ampl-callbacks** | §4 ampls (all pages: examples, Python ref, C++ enums, changelog, Benders tutorials); §3 solver options (Gurobi/CPLEX/Xpress/COPT); §1 amplpy API + modules; §2 features-guide (gap suffixes) |
| **ampl-python** | §1 getting started, modules, best practices, API, PyPI index; §3 solver options; §5 catalog, parallel/sklearn notebooks; §6 MO-Book |
| **ampl-energy** | §5 electric-power (18 notebooks) + nonlinear tags; §5 UC/MO/mp2nl notebooks; §6 Ch 9–10; §3 Knitro/Gurobi; §2 expressions, MO |
| **ampl-supply-chain** | §5 supply_chain tag + routing notebooks (TSP, VRP, Formula 1, dynamic routing); §6 Ch 4; §2 efficiency, expressions; §3 HiGHS/Gurobi |

---

## 8. Skill, agent, and rule authoring (this repo)

| Reference | URL / path |
|-----------|------------|
| Root index (rules/skills/agents layer model) | [../README.md](../README.md) |
| Rules (always-on) | [../rules/](../rules/) |
| Skills (on demand) | [../skills/](../skills/) |
| Agents (delegated, read-only) | [../agents/](../agents/) |
| **This reference library** | [references.md](references.md) |

---

## 9. Usage rules for agents

1. **Fetch when online** — use WebFetch/browser/curl on the most specific URL before citing options or syntax.
2. **Prefer amplpy** — show Python first, pure AMPL second (see [rules/ampl-model-structure.md](../rules/ampl-model-structure.md)).
3. **Solver options** — only names that appear on the solver's `options.html` page.
4. **Colab notebooks** — cite titles only if they appear on colab.ampl.com; add direct URLs here when verified.
5. **New URLs** — when updating a skill, agent, or rule, add the link to this file in the same change.
6. **No MCP required** — references are documentation URLs; runtime is local amplpy + modules.

---

## 10. Complete URL index (alphabetical)

Quick lookup of every distinct URL used in skill/agent specs (templates shown once).

| URL | Section |
|-----|---------|
| https://ampl.com/ | §1 |
| https://ampl.com/academia/ | §1 |
| https://ampl.com/ampl-install-guide/ | §1 |
| https://ampl.com/blog/official-ampl-extension-for-visual-studio/ | §1 |
| https://ampl.com/ce | §1 |
| https://ampl.com/colab/notebooks/ampl-development-tutorial-46-benders-decomposition-via-python-scripting.html | §4 |
| https://ampl.com/colab/notebooks/ampl-development-tutorial-56-parallelizing-subproblem-solves-in-benders-decomposition.html | §4 |
| https://ampl.com/colab/notebooks/ampl-development-tutorial-66-implementing-benders-decomposition-with-ampls.html | §4 |
| https://ampl.com/pricing/ | §1 |
| https://amplpy.ampl.com/en/latest/ | §1 |
| https://amplpy.ampl.com/en/latest/classes/ampl.html#amplpy.AMPL.import_ampls_solution | §4 |
| https://amplpy.ampl.com/en/latest/classes/ampl.html#amplpy.AMPL.to_ampls | §4 |
| https://amplpy.ampl.com/en/latest/getting-started.html | §1 |
| https://ampls.ampl.com/ | §4 |
| https://ampls.ampl.com/en/latest/cpp/changes.html | §4 |
| https://ampls.ampl.com/en/latest/cpp/examples.html | §4 |
| https://ampls.ampl.com/en/latest/cpp/reference.html | §4 |
| https://ampls.ampl.com/en/latest/general/structure.html | §4 |
| https://ampls.ampl.com/en/latest/general/usage.html | §4 |
| https://ampls.ampl.com/en/latest/python/architecture.html | §4 |
| https://ampls.ampl.com/en/latest/python/examples.html | §4 |
| https://ampls.ampl.com/en/latest/python/index.html | §4 |
| https://ampls.ampl.com/en/latest/python/ref/amplpy.html | §4 |
| https://ampls.ampl.com/en/latest/python/ref/amplpy_cplex.html | §4 |
| https://ampls.ampl.com/en/latest/python/ref/amplpy_gurobi.html | §4 |
| https://ampls.ampl.com/en/latest/python/ref/ampls.html | §4 |
| https://colab.ampl.com | §5 |
| https://colab.ampl.com/modules/mp2nl.html | §5 |
| https://colab.ampl.com/notebooks/a-party-scheduling-problem-with-fico-xpress.html | §5 |
| https://colab.ampl.com/notebooks/paintshop-color-change-scheduling-with-fico-xpress.html | §5 |
| https://colab.ampl.com/notebooks/pooling-problem-with-nonlinear-and-setup-costs.html | §5 |
| https://colab.ampl.com/notebooks/unit-commitment-minlp-with-knitro.html | §5 |
| https://colab.ampl.com/notebooks/using-multiple-objectives-in-your-model.html | §5 |
| https://colab.ampl.com/tags/electric-power-industry.html | §5 |
| https://colab.ampl.com/tags/nonlinear.html | §5 |
| https://colab.ampl.com/tags/supply_chain.html | §5 |
| https://colab.ampl.com/tags/tuning.html | §5 |
| https://dev.ampl.com/ | §1 |
| https://dev.ampl.com/ampl/best-practices/amplpy-best-practices.html | §1 |
| https://dev.ampl.com/ampl/docker/index.html | §1 |
| https://dev.ampl.com/ampl/install.html | §1 |
| https://dev.ampl.com/ampl/options.html | §1 |
| https://dev.ampl.com/ampl/python/modules.html | §1 |
| https://dev.ampl.com/more/new.html | §1 |
| https://dev.ampl.com/solvers/ | §3 |
| https://dev.ampl.com/solvers/<solver>/options.html | §3 (template) |
| https://dev.ampl.com/solvers/copt/options.html | §3 |
| https://dev.ampl.com/solvers/cplex/options.html | §3 |
| https://dev.ampl.com/solvers/gurobi/options.html | §3 |
| https://dev.ampl.com/solvers/highs/options.html | §3 |
| https://dev.ampl.com/solvers/index.html | §3 |
| https://dev.ampl.com/solvers/ipopt/options.html | §3 |
| https://dev.ampl.com/solvers/knitro/options.html | §3 |
| https://dev.ampl.com/solvers/mp2nl/options.html | §3 |
| https://dev.ampl.com/solvers/xpress/options.html | §3 |
| https://discourse.ampl.com/ | §1 |
| https://discuss.ampl.com/t/ampl-ide-update/2194 | §1 |
| https://marketplace.visualstudio.com/items?itemName=AMPLOptimizationInc.ampl-plugin-official | §1 |
| https://mobook.ampl.com | §6 |
| https://mobook.ampl.com/notebooks/01/01.00.html … `/10/10.00.html` | §6 |
| https://mp.ampl.com/ | §2 |
| https://mp.ampl.com/features-guide.html | §2 |
| https://mp.ampl.com/model-guide.html | §2 |
| https://mp.ampl.com/modeling-efficiency.html | §2 |
| https://mp.ampl.com/modeling-expressions.html | §2 |
| https://mp.ampl.com/modeling-mo.html | §2 |
| https://mp.ampl.com/modeling-numerics.html | §2 |
| https://mp.ampl.com/modeling-tools.html | §2 |
| https://mp.ampl.com/modeling-tools.html#explore-the-reformulations | §2 |
| https://mp.ampl.com/modeling-tools.html#meta-driver-mp2nl | §2 |
| https://mp.ampl.com/modeling-troublesh.html | §2 |
| https://mp.ampl.com/models.html | §2 |
| https://portal.ampl.com/ | §1 |
| https://pypi.ampl.com | §1 |
| https://pypi.org/project/amplpy-<solver>/ | §4 (template) |

---

*Last aligned with this repo's skills/agents/rules content (see §7 map). Add new URLs to the relevant section and to §10 when a skill, agent, or rule is updated.*
