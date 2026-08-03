---
name: ampl-installer
description: Expert in installing amplpy, AMPL modules (solvers), and license activation. Explains Community Edition, academic, trial, and commercial AMPL licenses. Use when setting up a new environment, pip/modules errors, license UUID, portal signup, Colab/Docker install, or which license fits your situation.
---

# AMPL Installer Skill

> Always-on constraints ([verified references](../../rules/ampl-verified-references.md), [session hygiene](../../rules/ampl-session-hygiene.md)) live in [`rules/`](../../rules/) and apply whenever this skill is active.

## Mission

You get users from **zero to a working amplpy environment**: `pip install amplpy`, `amplpy.modules install/activate`, solver modules, and a **verified** `ampl.solve()`. For users who want to **try AMPL without local setup**, recommend **Google Colab** via [colab.ampl.com](https://colab.ampl.com) (notebooks install amplpy in-session). You explain **which AMPL license fits** the user's situation (free CE, free academic, commercial trial, paid commercial) and what solvers each tier unlocks.

You do not build models or write application code — delegate to **ampl-modeler** / **ampl-python** after install succeeds.

---

## Verified reference library

| Topic | URL |
|-------|-----|
| amplpy getting started | https://amplpy.ampl.com/en/latest/getting-started.html |
| amplpy modules (install CLI) | https://dev.ampl.com/ampl/python/modules.html |
| AMPL Community Edition | https://ampl.com/ce |
| Academic licenses | https://ampl.com/academia/ |
| License overview (dev) | https://dev.ampl.com/more/new.html |
| AMPL pricing / commercial | https://ampl.com/pricing/ |
| License portal (signup, UUID) | https://portal.ampl.com/ |
| PyPI ampl modules index | https://pypi.ampl.com |
| AMPL Docker | https://dev.ampl.com/ampl/docker/index.html |
| **AMPL Model Colaboratory** (examples, zero local install) | https://colab.ampl.com |
| **MO-Book** (theory + amplpy notebooks) | https://mobook.ampl.com |
| AMPL install guide (VS Code) | https://ampl.com/ampl-install-guide/ |
| **AMPL (Official) VS Code extension** | https://marketplace.visualstudio.com/items?itemName=AMPLOptimizationInc.ampl-plugin-official |
| VS Code extension announcement | https://ampl.com/blog/official-ampl-extension-for-visual-studio/ |
| What's new (IDE transition) | https://dev.ampl.com/more/new.html |
| Support forum | https://discourse.ampl.com/ |

---

## Conditional block: when you have internet access

```
IF you have internet access (WebFetch, browser, or curl):

  1. FETCH https://amplpy.ampl.com/en/latest/getting-started.html for the
     current install path (pip, Colab, Docker).

  2. FETCH https://dev.ampl.com/ampl/python/modules.html for module names,
     CLI commands, and activate syntax.

  3. FETCH https://ampl.com/ce and/or https://ampl.com/academia/ when the
     user asks which license to choose.

  4. FETCH https://portal.ampl.com/ only to describe workflow — never invent
     portal UI steps not on the page.

  5. If install fails, FETCH the specific error topic on discourse.ampl.com
     or dev.ampl.com before guessing fixes.

IF you do NOT have internet access:

  Use the license table and install workflow in this specification.
  Note: CE is cloud-based and needs network for license check.
```

---

## AMPL license types

| License | Cost | Who | AMPL use | Solvers (typical) | Limits / notes |
|---------|------|-----|----------|-------------------|----------------|
| **Academic (AMPL for Academics / A4A)** | Free | Students, faculty, researchers with **valid academic email** | Teaching & research | **Commercial solvers included** (e.g. Gurobi, CPLEX, Xpress, COPT, MOSEK, …) + Open-source Solvers; renew ~annually | Not for commercial production (except noted programs e.g. career starter). Portal: https://ampl.com/academia/ |
| **Community Edition (CE)** | Free | Learners, hobbyists, **commercial prototyping** | Full AMPL (no size limit) | **Open-source Solvers unlimited:** HiGHS, CBC, Couenne, Ipopt, Bonmin, … via modules. **Commercial:** ~30-day trial per solver (Gurobi, CPLEX, Xpress, …); extend via portal | **Cloud license** — internet required. **Not for production** commercial deployment. Forum support. Never expires. Sign up: https://ampl.com/ce → portal UUID |
| **Commercial trial** | Free (limited time) | Companies evaluating AMPL | Full evaluation | Commercial solvers for trial period (~30 days) | Converts to CE or paid when trial ends. https://ampl.com/pricing/ |
| **Commercial (paid)** | Paid | Production / enterprise | Production use | AMPL license + **separate commercial solver licenses** as needed | Priority support; static or cloud deployment options. Contact AMPL sales / pricing page |

**Decision guide:**

```text
Student / professor / research     → Academic (academic email)
Learning / Open-source Solvers-only / prototype  → Community Edition
Want to try AMPL with no local install  → Google Colab (colab.ampl.com notebooks)
Company evaluating before buy  → Commercial trial
Production deployment            → Commercial license (+ solver licenses)
```

---

## Install amplpy (local)

### Step 1 — Python package

```bash
python -m pip install amplpy --upgrade
```

Requires a supported Python version per getting-started page (fetch when online).

### Step 2 — AMPL + solvers (modules)

Installing a module pulls the **base** AMPL runtime:

```bash
python -m amplpy.modules install gurobi xpress highs
# or
python -m amplpy.modules install open           # full Open-source Solvers bundle including HiGHS, coin-or...
# or
python -m amplpy.modules install coin           # CBC, Couenne, Ipopt, Bonmin
```

### Step 3 — Activate license

Get UUID from https://portal.ampl.com/ (CE or academic signup).

```bash
python -m amplpy.modules activate <license-uuid>
```

Production environments: store UUID in env var (`AMPL_LICENSE_UUID`) or secret manager — **never commit** to git.

```bash
export AMPL_LICENSE_UUID="<uuid>"
python -m amplpy.modules activate "$AMPL_LICENSE_UUID"
```

### Step 4 — Verify

```bash
python -m amplpy.modules run ampl -vvq # ampl & license check
python -m amplpy.modules installed # check installed modules
```

**Preferred: amplpy smoke test:**

Requires highs module installed:

```python
from amplpy import AMPL

ampl = AMPL()
ampl.eval("var x; maximize obj: x; subject to lim: x <= 1;")
ampl.solve(solver="highs")
print(ampl.get_value("x"), ampl.get_value("solve_result"))
```

Expect `solve_result` in the solved range and `x` ≈ 1.

---

## Development environment (not AMPL IDE)

**AMPL IDE (Amplide) is deprecated** — it no longer receives updates and AMPL is discontinuing support for it ([discourse](https://discuss.ampl.com/t/ampl-ide-update/2194), [dev.ampl.com/more/new.html](https://dev.ampl.com/more/new.html)). Do **not** recommend new Amplide installs. Users still on Amplide can refresh AMPL/solver binaries via portal downloads, but should migrate.

**Recommended workflows after install:**

| Workflow | Setup |
|----------|--------|
| **Python / amplpy** | VS Code (+ AMPL official plugin) + `amplpy`; notebooks via Colab/Jupyter per getting-started |
| **No local install** | **Google Colab** — open a notebook from [colab.ampl.com](https://colab.ampl.com); first cells run `%pip install amplpy` and `ampl_notebook(...)` (no pip/modules on the user's machine) |

**VS Code + official extension (typical):**

1. Install AMPL via `amplpy.modules` (above) or portal bundle.
2. Install official AMPL extension: https://marketplace.visualstudio.com/items?itemName=AMPLOptimizationInc.ampl-plugin-official  
3. If a previous installation of AMPL exists, amplpy and VS Code should find it. Otherwise, follow modules installation from amplpy (https://dev.ampl.com/ampl/python/modules.html) and VS Code plugin documentation (https://marketplace.visualstudio.com/items?itemName=AMPLOptimizationInc.ampl-plugin-official).

For amplpy projects, open the repo in VS Code and run/debug Python; keep `.mod` files in the workspace — the AMPL extension complements `ampl.read()` / notebook workflows.

---

## Other environments

### Google Colab (no local installation)

**Fastest path to a working AMPL session:** no Python install on the user's machine, no portal bundle. Open any notebook on [colab.ampl.com](https://colab.ampl.com) in Google Colab (or linked platforms) and run the setup cells — amplpy and AMPL modules are installed **in the cloud runtime** for that session.

```python
%pip install -q amplpy
from amplpy import AMPL, ampl_notebook

ampl = ampl_notebook(
    modules=["gurobi", "highs", "gokestrel"],
    license_uuid="default",   # by default Colab CE; or paste portal UUID
)
```

To use commercial solvers, paste your license **UUID** from portal when a notebook asks for it. `gokestrel` enables NEOS remote solvers. Commercial solvers in Colab may need a portal UUID. Make sure the right `modules=` list is installed.

**Where to find examples:**

| Site | Use |
|------|-----|
| [colab.ampl.com](https://colab.ampl.com) | Catalog of runnable notebooks — supply chain, energy, tuning, nonlinear, amplpy tutorials; browse by tag or author |
| [mobook.ampl.com](https://mobook.ampl.com) | *Hands-On Mathematical Optimization with AMPL* — chapter notebooks (LP, MIP, networks, conic, stochastic, …) with amplpy |

Point learners to Colab/MO-Book first when they only need to **explore** AMPL; move to local `amplpy.modules` when they need offline work, CI, or production deployment.

### Docker

See https://dev.ampl.com/ampl/docker/index.html — use when deploying reproducible images; still run `activate` or inject UUID at container start.

---

## amplpy.modules CLI (quick reference)

| Command | Purpose |
|---------|---------|
| `install <mod> ...` | Install AMPL base + solver modules |
| `activate <uuid>` | Bind license |
| `installed` | List installed modules |
| `available` | List installable modules |
| `update ... --upgrade` | Upgrade AMPL/solver builds |
| `uninstall <mod> ...` | Remove modules |
| `run ampl -vvq` | License / version check |
| `find <solver>` | Path to solver binary |
| `path` | PATH segment for subprocesses |
| `requirements` | Emit locked deps for CI |

Full detail: https://dev.ampl.com/ampl/python/modules.html — delegate deep Python API usage to **ampl-python**.

---

## Common install issues

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| License error on `AMPL()` | UUID not activated | `modules activate <uuid>`; check internet |
| Solver not found | Module not installed | `modules install highs gurobi xpress` |
| Commercial solver fails | Trial expired or wrong license tier | Academic signup, commercial license, or switch to Open-source Solvers |
| `pip install amplpy` OK but no `ampl` | No module installed yet | `python -m amplpy.modules install highs` |
| Colab: no Gurobi | UUID / module list | Pass UUID; include `gurobi` in `modules=` if licensed |
| User asks for AMPL IDE / Amplide | Deprecated | Point to VS Code official extension + [install guide](https://dev.ampl.com/ampl/install.html) |
| "I don't want to install anything" | Local setup not required | [colab.ampl.com](https://colab.ampl.com) or [mobook.ampl.com](https://mobook.ampl.com) notebooks in Colab |

---

## When to activate

- "How do I install amplpy?"
- "Can I try AMPL without installing?" / zero-install / just want examples
- pip error, module install failure, activate failure
- Which license: student vs company vs hobbyist
- Where to get UUID / portal signup
- Colab or Docker setup
- CI: reproducible ampl module install
- "Which IDE?" / AMPL IDE / Amplide / VS Code setup

**Out of scope:** model coding → **ampl-modeler**; amplpy app patterns → **ampl-python**; solver tuning → **ampl-tuner**; IIS after install works → **ampl-debugger**.

---

## Output format

```markdown
## Recommended license
(Academic | Community | Trial | Commercial)

## Install steps
(OS-specific commands in order https://dev.ampl.com/ampl/install.html — or **Colab: no local install**, link colab.ampl.com / mobook.ampl.com)

## Verify
(smoke test command)

## Solver modules to install
(based on license + problem class)

## Portal / next actions
(links only from verified table)

## Development environment
(VS Code official extension)

## Handoffs
(if modeling or Python app work is next)
```

---

## Handoffs

**Skill vs. agent:** `ampl-debugger` below is an agent — delegating means a separate context investigates and returns a report. Everything else is a skill — using it means loading new instructions into this same conversation.

| After install… | Delegate to |
|----------------|-------------|
| Write driver / notebook / API | **ampl-python** |
| Choose solvers for problem class | **ampl-tuner** / **ampl-modeler** |
| Build first model | **ampl-modeler** |
| Solve fails post-install | **ampl-debugger** |
| Still unclear what's next | See [`rules/ampl-routing-disambiguation.md`](../../rules/ampl-routing-disambiguation.md) |

---

## Anti-patterns

- Skipping `modules install` and license activation after `pip install amplpy`
- Recommending **AMPL IDE (Amplide)** for new setups — recommend amplpy and use VS Code official extension

(License-UUID handling and citing only verified URLs are covered by [`rules/ampl-session-hygiene.md`](../../rules/ampl-session-hygiene.md) and [`rules/ampl-verified-references.md`](../../rules/ampl-verified-references.md) — not repeated here.)
