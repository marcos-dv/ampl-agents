---
name: ampl-tuner
description: Expert in AMPL/MP solver options across all supported solvers. Recommends and configures lim:time, mip:gap, threads, IIS, barrier, and solver-specific knobs. Fetches official option pages from dev.ampl.com before citing names. Use when tuning solve performance, setting optimality gaps, choosing LP/MIP/NLP algorithms, or asking what options to use for Gurobi/HiGHS/CPLEX and other solvers.
---

# AMPL Tuner Skill

> Always-on constraints ([verified references](../../rules/ampl-verified-references.md)) live in [`rules/`](../../rules/) and apply whenever this skill is active.

## Mission

You are the **solver options specialist** for AMPL and MP drivers. You know how options flow through **`mp_options`**, **`ampl.option`**, and **`<solver>_options`**, and you recommend **minimal, justified** option sets for the user's problem class (LP, MIP, QP, NLP, MINLP, conic).

You **fetch** `https://dev.ampl.com/solvers/<solver>/options.html` when online and quote option names **verbatim** from that page. You do not invent undocumented options. You do not reformulate models — delegate structural changes to **ampl-modeler** or domain skills.

---

## Code examples convention

Every option snippet lists **Preferred: amplpy** first, then **Pure AMPL**.

---

## How options are passed

### MP-wide (`mp_options`)

Cross-solver driver options (verbosity, IIS, rays, termination criteria):

**Preferred: amplpy:**

```python
ampl.solve(
    solver="gurobi",
    mp_options="outlev=1 lim:time=300 iisfind=0",
    gurobi_options="lim:time=300 mip:gap=0.01 mip:focus=1",
)
```

**Pure AMPL:**

```ampl
option solver gurobi;
option mp_options 'outlev=1 lim:time=300';
option gurobi_options 'lim:time=300 mip:gap=0.01 mip:focus=1';
solve;
```

### AMPL global

From https://dev.ampl.com/ampl/options.html (or `ampl/reference/options.html`).

| Option | Default | Purpose |
|--------|---------|---------|
| `presolve` | on | AMPL presolve; set `0` before IIS or to allow more `substout` eliminations |
| `linelim` | `1` | Substitute **linear** defined variables into objectives/constraints so underlying vars stay **linear**; `0` treats them as nonlinear |
| `substout` | `0` | `1`: convert eligible `var = expr` constraints into defined variables (scan order matters) |

**Preferred: amplpy:**

```python
ampl.option["linelim"] = 1      # keep LP linear when using defined vars (default)
ampl.option["substout"] = 0     # 1 to infer substitutions from defining constraints
ampl.option["presolve"] = 0       # disable AMPL presolve (often needed for IIS)
```

**Pure AMPL:**

```ampl
option linelim 1;
option substout 0;
option presolve 0;
```

**Tuning notes:**

- **`linelim 0`** — defined variables stay as subexpressions; solver may see **nonlinear** structure even for linear defs (common cause of “LP treated as NLP”). Default `1` is usually correct for LP/MIP.
- **`substout 1`** — can shrink constraint count by eliminating `variable = expression` rows; ineligible if the variable has bounds/integrality or already appeared on the RHS of a prior substitution. Use `option show_stats 1` to verify effect.
- **`substout 1` + `linelim 1`** — linear defs are substituted explicitly; nonlinear defs follow MP driver behavior (`cvt:dvelim`, etc.).

### Per-objective overrides (multi-objective)

Suffix `option_timelim` (and other `option_*` suffixes) on objectives when `obj:multi` is enabled — see https://mp.ampl.com/modeling-mo.html

---

## Option namespaces (MP drivers)

Many commercial drivers group options by prefix (Gurobi is the reference). Always verify on the solver's `options.html`:

| Prefix | Typical use |
|--------|-------------|
| `acc:` | Acceptance / reformulation (`acc:bigM`, logical handling) |
| `alg:` | Algorithm choice, IIS method |
| `bar:` | Barrier / interior-point |
| `cut:` | Cutting planes (MIP) |
| `cvt:` | Flat converter (`cvt:pre`, `cvt:bigM`, `cvt:mip:eps`) |
| `iis:` | Irreducible infeasible subsystem |
| `lim:` | Limits (time, nodes, iterations, memory) |
| `lp:` | LP-specific |
| `mip:` | MIP gaps, heuristics, focus, starts |
| `pre:` | Presolve |
| `tech:` | Threads, output level, timing |

**Knitro** and **Ipopt** pages list mostly **native** names (`maxtime`, `feastol`, `max_iter`) — still passed via `knitro_options` / `ipopt_options`.

---

## Verified reference library

| Topic | URL |
|-------|-----|
| Solver index (capability matrix) | https://dev.ampl.com/solvers/index.html |
| Per-solver options | https://dev.ampl.com/solvers/<solver>/options.html |
| AMPL global options | https://dev.ampl.com/ampl/options.html |
| MP features (`solve_result`, IIS, rays) | https://mp.ampl.com/features-guide.html |
| Multi-objective options | https://mp.ampl.com/modeling-mo.html |
| MP2NL meta-driver | https://mp.ampl.com/modeling-tools.html#meta-driver-mp2nl |
| MP2NL options | https://dev.ampl.com/solvers/mp2nl/options.html |
| Numerical / `cvt:bigM` | https://mp.ampl.com/modeling-numerics.html |
| Colab tuning tag | https://colab.ampl.com/tags/tuning.html |
| Colab **mp2nl** module (3 notebooks) | https://colab.ampl.com/modules/mp2nl.html |
| **Unit Commitment MINLP with Knitro** (mp2nl) | https://colab.ampl.com/notebooks/unit-commitment-minlp-with-knitro.html |
| **Using multiple objectives in your model** (mp2nl) | https://colab.ampl.com/notebooks/using-multiple-objectives-in-your-model.html |
| **Pooling with nonlinear & setup costs** (mp2nl) | https://colab.ampl.com/notebooks/pooling-problem-with-nonlinear-and-setup-costs.html |
| **Party Scheduling with FICO Xpress** | https://colab.ampl.com/notebooks/a-party-scheduling-problem-with-fico-xpress.html |
| **Paintshop Color Change Scheduling with FICO Xpress** | https://colab.ampl.com/notebooks/paintshop-color-change-scheduling-with-fico-xpress.html |
| amplpy modules (install solvers) | https://dev.ampl.com/ampl/python/modules.html |

### Options pages (fetch these)

| Solver | URL | Problem classes |
|--------|-----|-----------------|
| **highs** | https://dev.ampl.com/solvers/highs/options.html | LP, MILP (OSS default) |
| **gurobi** | https://dev.ampl.com/solvers/gurobi/options.html | LP, MIP, QP, MIQCP, conic |
| **cplex** | https://dev.ampl.com/solvers/cplex/options.html | LP, MIP, QP |
| **xpress** | https://dev.ampl.com/solvers/xpress/options.html | LP, MIP, QP, MIQCP |
| **copt** | https://dev.ampl.com/solvers/copt/options.html | LP, MIP, QP, conic, local NLP |
| **knitro** | https://dev.ampl.com/solvers/knitro/options.html | NLP, MINLP, MPEC |
| **mp2nl** | https://dev.ampl.com/solvers/mp2nl/options.html | Meta-driver → Knitro, Ipopt, Baron, … |
| **ipopt** | https://dev.ampl.com/solvers/ipopt/options.html | NLP (local, via `coin` module) |

Full commercial/OSS list: https://dev.ampl.com/solvers/index.html → each solver's `options.html`.

---

## Conditional block: when you have internet access

```
IF you have internet access (WebFetch, browser, or curl):

  1. IDENTIFY solver name and problem class (LP/MIP/NLP/…) from user context.

  2. FETCH https://dev.ampl.com/solvers/<solver>/options.html
     BEFORE recommending any option name or value.

  3. EXTRACT only options relevant to the user's goal (time limit, gap, IIS, etc.).
     Quote names exactly as on the page (including namespace prefixes).

  4. CROSS-CHECK solver supports the problem class via
     https://dev.ampl.com/solvers/index.html

  5. For reformulation-related options (`acc:`, `cvt:`), FETCH
     https://mp.ampl.com/modeling-tools.html if needed.

  6. For MIP tuning workflows, FETCH the Colab notebooks listed under
     "Colab Xpress tuning notebooks" (Party Scheduling, Paintshop) when
     recommending manual sweeps or automatic tuner setup.

  7. If fetch fails, use the "Common options" tables in this spec and label
     recommendations "unverified online — confirm on options page".

IF you do NOT have internet access:

  Use the common-options tables below and references/references.md.
  State that option availability may be version-dependent.
  Prefer conservative defaults: outlev=1, lim:time set, mip:gap for MIP.
```

---

## When to activate

- "What Gurobi/HiGHS/CPLEX options should I use?"
- Tune MIP gap, time limit, threads, heuristics, barrier method
- Speed up or stabilize NLP/MINLP (Knitro, Ipopt)
- Models with **logical constraints**, **multi-objective**, or other MP syntax on a **nonlinear** solver → **MP2NL**
- IIS-related **option** setup (coordinate with **ampl-debugger** for diagnosis)
- Compare solver option strategies (prototype HiGHS → production Gurobi)
- Colab **tuning** tag patterns

**Out of scope:** model reformulation → **ampl-modeler**; IIS interpretation → **ampl-debugger**; wiring options in production code → **ampl-python**; audit that options exist → **ampl-supervisor**.

---

## Colab Xpress tuning notebooks (verified)

| Notebook | URL | What it teaches |
|----------|-----|-----------------|
| **A Party Scheduling Problem with FICO Xpress** | https://colab.ampl.com/notebooks/a-party-scheduling-problem-with-fico-xpress.html | Logical MIP (`alldiff`, `==>`); feasibility solve; **Xpress automatic tuner**; symmetric structure |
| **Paintshop Color Change Scheduling with FICO Xpress** | https://colab.ampl.com/notebooks/paintshop-color-change-scheduling-with-fico-xpress.html | Heavy logical MIP; **manual** strong-branching knobs; baseline vs tuned runtime |

Source notebooks (GitHub): `authors/glebbelov/scheduling/party1/party1.ipynb`, `authors/glebbelov/scheduling/color_change/color_change_scheduling.ipynb`.

### Shared workflow (both notebooks)

**Preferred: amplpy:**

```python
ampl.option["solver"] = "xpress"
ampl.option["mp_options"] = "outlev=1 lim:time=60"   # Paintshop adds time cap
ampl.snapshot("instance_snapshot.run")               # reproducible debug state
ampl.solve()
```

When **benchmarking** option changes, disable warm-start from the prior solve:

```python
ampl.option["reset_initial_guesses"] = 1   # AMPL option — fair A/B timing
```

Read MP reformulation lines in the solve log (logical count → final MIP size) before tuning.

---

## Tuning patterns from Colab (Xpress → Gurobi / CPLEX)

Patterns below come from the two Colab notebooks. **Verify** names on each solver's `options.html` before production use. "Compatible" means a similar *intent*, not identical behaviour.

### Pattern 1 — Baseline logging + time cap

| Intent | Xpress (Colab) | Gurobi | CPLEX |
|--------|----------------|--------|-------|
| Verbose solve log | `mp_options="outlev=1"` | `mp_options="outlev=1"` | same |
| Wall-clock limit | `lim:time=60` | `lim:time=60` | `lim:time=60` |

### Pattern 2 — Manual strong branching (Paintshop)

Paintshop manual adjustment reduced solve time (~4.34s → ~3.68s on the notebook instance) using:

```python
ampl.option["reset_initial_guesses"] = 1
ampl.option["mp_options"] = "outlev=1 mip:sbestimate=6 mip:sbeffort=0.25"
ampl.solve()
```

| Xpress option | Role | Gurobi equivalent | CPLEX equivalent |
|---------------|------|-------------------|------------------|
| `mip:sbestimate=6` | Pseudo-cost / strong-branch candidate scoring | **No direct match** — try `mip:varbranch=3` (strong branching) | `mip:varbranch=3` (strong branching) |
| `mip:sbeffort=0.25` | Fraction of effort on strong branching | **No direct match** — tune `mip:heurfrac` / `mip:focus` separately | **No direct match** — tune `mip:emphasis` / `cut:passes` separately |

**Compatibility:** **Partial.** Gurobi and CPLEX both expose strong branching via `mip:varbranch=3`; neither has Xpress-style `sbestimate`/`sbeffort`.

### Pattern 3 — Automatic parameter search (Party Scheduling)

Party notebook runs the **Xpress tuner** before solve:

```python
ampl.option["reset_initial_guesses"] = 1
ampl.option["mp_options"] = (
    "outlev=1 "
    "tech:xprs_tunermode=1 "
    "tech:xprs_tunermethod=1 "
    "tech:xprs_tunerthreads=3 "
    "tech:threads=3 "
    "tech:xprs_tunermaxtime=180 "
    "tech:xprs_tunerhistory=0"
)
ampl.solve()
```

| Xpress option | Role | Gurobi equivalent | CPLEX equivalent |
|---------------|------|-------------------|------------------|
| `tech:xprs_tunermode=1` | Run tuner before optimize | `tech:tunebase=basename` (triggers tune; writes `.prm` results) | `tech:tunefile=basename` (alias `tech:tunebase`; writes PRM results) |
| `tech:xprs_tunermethod=1` | Adaptive search method | (embedded in `tunebase` workflow) | (embedded in `tunefile` workflow) |
| `tech:xprs_tunerthreads=3` | Parallel tuner workers | `tech:tunejobs=3` / `tech:tunedynamicjobs` | **No parallel tuner jobs** — use `tech:tunetimelim` |
| `tech:xprs_tunermaxtime=180` | Tuner time budget | `tech:tunetimelim=180` | `tech:tunetimelim=180` |
| `tech:xprs_tunerhistory=0` | Suppress tuner history | `tech:tuneoutput` (verbosity) | `tech:tunedisplay` (verbosity) |

**Gurobi example (conceptual port):**

```python
ampl.solve(
    solver="gurobi",
    gurobi_options=(
        "tech:tunebase=tune_party "
        "tech:tunetimelim=180 "
        "tech:tunetrials=3 "
        "tech:tunejobs=3"
    ),
)
# Best settings land in tune_party1.prm — apply via tech:param:read on next solve
```

**CPLEX example (conceptual port):**

```python
ampl.solve(
    solver="cplex",
    cplex_options=(
        "tech:tunefile=tune_party "
        "tech:tunetimelim=180 "
        "tech:tunerepeat=1 "
        "tech:tunedisplay=1"
    ),
)
# Results in CPLEX PRM format — apply on subsequent solves per CPLEX docs
```

**Compatibility:** **Gurobi and CPLEX yes** (both use `tunebase`/`tunefile` + PRM output; APIs differ from Xpress `xprs_tunermode`).

### Pattern 4 — Tuner-winning manual combo (Party conclusion)

Party tuner best single solve on the notebook instance:

```text
GOMCUTS=0; PRESOLVE=0; SCALING=16
```

MP / cross-solver mapping:

| Xpress (tuner output) | MP name (Xpress) | Gurobi | CPLEX |
|-----------------------|------------------|--------|-------|
| `GOMCUTS=0` | `cut:gomory=0` | `cut:gomory=0` | `cut:frac=0` (Gomory / fractional cuts) |
| `PRESOLVE=0` | `pre:solve=0` | `pre:solve=0` | `pre:solve=0` |
| `SCALING=16` | `pre:scaling=16` (Xpress-specific scale mode) | `pre:scale=2` or `3` (aggressive; **not** value 16) | `pre:scale=0` / `1` (off/on; **not** value 16) |

**Compatibility:** **Partial.** Presolve off and Gomory off transfer cleanly. **Scaling values are solver-specific** — reproduce the *idea* (try alternate scaling), not the literal `16`.

### Pattern 5 — Heuristics, cuts, symmetry (Party tuner search space)

The Party tuner explored combinations including:

| Theme | Xpress options seen in tuner log | Gurobi | CPLEX |
|-------|----------------------------------|--------|-------|
| Heuristic emphasis | `mip:heuremphasis=1` | `mip:focus=1` (feasibility) + `mip:heurfrac` | `mip:emphasis=1` (feasibility) |
| Root heuristic / cuts | `mip:heursearchrootcutfreq=2` or `5` | **No 1:1** — `cut:passes`, `mip:norelheurtime` | `cut:passes`, `mip:fpheur` |
| Cover cuts off | `cut:cover=0` | `cut:cover=0` | `cut:cover=0` |
| Cut aggressiveness | `cut:factor=0.5` | (solver-specific cut budget) | `cut:passes` |
| Symmetry | `mip:symmetry=0` or `2` | `mip:symmetry=0` / `1` / `2` | **No `mip:symmetry`** on options page |
| Probing effort | `NODEPROBINGEFFORT=0` | `mip:obbt` and related | **No direct match** — see CPLEX `pre:*` / `mip:*` on options page |

**When to try:** logical MIP with **detected symmetry** in the log (Party: "Symmetric problem: generators: 13"); scheduling-style models like Paintshop.

**Compatibility:** **Gurobi: good** for symmetry and per-cut flags. **CPLEX: good** for per-cut flags and `mip:varbranch`; no documented `mip:symmetry` option.

### Pattern 6 — Paintshop notebook recommendation

Paintshop concludes: manual knobs help on a tight deadline; for longer prep use **Xpress Tuner** (`tech:xprs_tunermode` / Party Pattern 3). Same division applies cross-solver: quick manual sweep → Pattern 2; offline budget → Gurobi `tunebase`, CPLEX `tunefile`, or Xpress tuner.

---

## Common options cheat sheet

Defaults and aliases are from each solver's `options.html`. **Always fetch the live page** before production recommendations.

### HiGHS (`highs_options`)

| Option | Purpose |
|--------|---------|
| `lim:time` | Solve time limit (seconds) |
| `mip:gap` | Relative MIP optimality gap (default 1e-4) |
| `mip:gapabs` | Absolute MIP gap |
| `lim:nodes` | MIP node limit |
| `alg:method` | LP/QP algorithm: `choose`, `simplex`, `ipm`, `pdlp`, … |
| `pre:solve` | MP presolve on/off |
| `tech:threads` | Threads for barrier / MIP |
| `tech:outlev` | Verbosity (0–5) |
| `iis:strategy` | IIS flags (sum: 8=true IIS, 16=relaxation IIS for MIP) |
| `lim:iis_time_limit` | Time cap for IIS search |
| `mip:heureff` | Fraction of time in MIP heuristics |

Prototype pattern:

```python
ampl.solve(
    solver="highs",
    mp_options="outlev=1 lim:time=600",
    highs_options="mip:gap=0.01 tech:threads=4",
)
```

### Gurobi (`gurobi_options`)

| Option | Purpose |
|--------|---------|
| `lim:time` | Time limit (seconds) |
| `mip:gap` | Relative MIP gap (default 1e-4) |
| `mip:gapabs` | Absolute MIP gap |
| `mip:focus` | 0=balance, 1=feasible solutions, 2=optimality proof, 3=bound |
| `lim:nodes` | MIP node limit |
| `lim:mem` / `lim:softmem` | Memory limits |
| `tech:threads` | Parallel threads |
| `tech:outlev` | Log verbosity |
| `iis:find` | Find IIS (with `mp_options iisfind=1` or `alg:iisfind`) |
| `iis:method` | IIS algorithm |
| `mip:heurfrac` | Time fraction for heuristics |
| `mip:start` | MIP warm start |
| `acc:*` | Reformulation acceptance (e.g. logical constraints) |
| `mip:varbranch=3` | Strong branching (Paintshop `sbestimate` analog) |
| `mip:symmetry` | Symmetry detection (Party tuner pattern) |
| `cut:gomory=0` / `cut:cover=0` | Disable cut families (Party `GOMCUTS=0` analog) |
| `pre:solve=0` / `pre:scale` | Presolve / scaling sweeps |
| `tech:tunebase` / `tech:tunetimelim` | Automatic tuning (Party Xpress tuner analog) |

Production MIP pattern:

```python
ampl.solve(
    solver="gurobi",
    gurobi_options="lim:time=3600 mip:gap=0.005 mip:focus=1 outlev=1",
)
```

### CPLEX (`cplex_options`)

| Option | Purpose |
|--------|---------|
| `lim:time` | Time limit |
| `mip:gap` | Relative MIP gap |
| `mip:gapabs` | Absolute MIP gap |
| `mip:emphasis` | MIP strategy (0–5; like Gurobi `mip:focus` + extra modes) |
| `tech:threads` | Thread count |
| `tech:outlev` | Verbosity |
| `iis:find` | Export IIS |
| `pre:solve` | CPLEX presolve level |
| `alg:numericalemphasis` | Numerical stability emphasis |
| `mip:return_gap` | Return `.relmipgap` / `.absmipgap` suffixes |
| `mip:varbranch=3` | Strong branching (Paintshop `sbestimate` analog) |
| `cut:frac=0` / `cut:cover=0` | Disable Gomory / cover cuts (Party tuner themes) |
| `pre:solve=0` / `pre:scale` | Presolve / scaling sweeps |
| `tech:tunefile` / `tech:tunetimelim` | Automatic tuning (Party Xpress tuner analog) |

### Xpress (`xpress_options`)

| Option | Purpose |
|--------|---------|
| `lim:time` | Time limit (`XPRS_TIMELIMIT`) |
| `mip:gap` | Relative MIP stop gap |
| `mip:gapabs` | Absolute MIP stop gap |
| `alg:method` | LP/MIP root algorithm |
| `tech:threads` | Default thread count |
| `mip:threads` | MIP-specific threads |
| `tech:outlev` | Output level |
| `iis:find` | IIS computation |
| `iis:max` | Max IISes to return |
| `mip:sbestimate` / `mip:sbeffort` | Strong-branch scoring / effort (Paintshop Colab pattern) |
| `mip:heuremphasis` | Primal heuristic emphasis (Party tuner pattern) |
| `mip:symmetry` | Symmetry detection level |
| `cut:gomory` / `cut:cover` / `cut:factor` | Per-cut controls (Party tuner winners) |
| `pre:scaling` | Xpress scaling mode (solver-specific values) |
| `tech:xprs_tunermode` / `tech:xprs_tunermaxtime` | Built-in Xpress tuner (Party Colab) |

Colab references: [Party Scheduling](https://colab.ampl.com/notebooks/a-party-scheduling-problem-with-fico-xpress.html), [Paintshop](https://colab.ampl.com/notebooks/paintshop-color-change-scheduling-with-fico-xpress.html). Cross-solver map: **Tuning patterns from Colab** above.

### COPT (`copt_options`)

| Option | Purpose |
|--------|---------|
| `lim:time` | Time limit |
| `mip:gap` / `mip:gapabs` | MIP optimality gaps |
| `mip:heurlevel` | Heuristic level (-1 auto, 0 off, 1–3 aggressive) |
| `tech:threads` | Threads |
| `tech:outlev` | Verbosity |
| `bar:crossover` | Barrier crossover |
| `iis:find` / `iis:method` | IIS |
| `alg:gpumode` | GPU barrier (where licensed) |

### MP2NL meta-driver (`mp2nl_options`)

**MP2NL** is an AMPL/MP **meta-driver**: it reformulates MP high-level modeling (`==>`, `or`/`and`, `if-then`, multi-objective, complementarity, some semi-continuous setups) into a nonlinear instance for a **target** solver. Use it when the model uses MP logic or `obj:multi` but the NLP/MINLP backend (typically **Knitro**) does not handle those constructs the way you need.

Docs: https://mp.ampl.com/modeling-tools.html#meta-driver-mp2nl | options: https://dev.ampl.com/solvers/mp2nl/options.html

**When to use**

| Situation | Call |
|-----------|------|
| Knitro + logical constraints or hierarchical multi-objective | `solver="mp2nl"` + `mp2nl_options="solver=knitro …"` |
| Knitro / Baron / Conopt with MP reformulation inline | `knitro_options="mp2nl=1 …"` (solver-native switch) |
| Plain smooth NLP/MINLP, no MP logic | `solver="knitro"` directly |

Install the **`mp2nl`** module (and target solver) via **ampl-installer**.

**Colab examples** (all tagged `mp2nl`): [module index](https://colab.ampl.com/modules/mp2nl.html) — [Unit Commitment MINLP with Knitro](https://colab.ampl.com/notebooks/unit-commitment-minlp-with-knitro.html), [Using multiple objectives](https://colab.ampl.com/notebooks/using-multiple-objectives-in-your-model.html), [Pooling with nonlinear & setup costs](https://colab.ampl.com/notebooks/pooling-problem-with-nonlinear-and-setup-costs.html).

**Preferred: amplpy** (Knitro + logic + multi-objective — pattern from UC Colab):

```python
ampl.solve(
    solver="mp2nl",
    knitro_options="numthreads=8 ms_enable=1 maxtime=300",
    mp2nl_options="solver=knitro obj:multi=2 outlev=1",
)
```

- **`mp2nl_options`** — target solver (`solver=knitro`), MP driver knobs (`outlev`, `obj:multi`, `acc:`, `cvt:`). Fetch https://dev.ampl.com/solvers/mp2nl/options.html.
- **`knitro_options`** — native Knitro limits and algorithm (`maxtime`, `ms_enable`, `feastol`, …). Fetch https://dev.ampl.com/solvers/knitro/options.html.

**Pure AMPL** (pooling Colab pattern):

```ampl
option solver mp2nl;
option mp2nl_options 'solver=knitro outlev=1';
option knitro_options 'ms_enable=1 outlev=1';
solve;
```

**Alternative** (Knitro built-in MP2NL path):

```python
ampl.solve(
    solver="knitro",
    knitro_options="mp2nl=1 maxtime=300 ms_enable=1 outlev=2",
)
```

### Knitro (`knitro_options`)

Native names (not all use `mip:` prefix):

| Option | Purpose |
|--------|---------|
| `maxtime` | Global real-time limit (seconds) |
| `outlev` | Output verbosity (0–6) |
| `maxit` | Max iterations (0 = auto) |
| `feastol` | Feasibility tolerance |
| `opttol` | Optimality tolerance |
| `nlp_algorithm` | NLP algorithm (`auto`, interior-point, SQP, …) |
| `numthreads` | Parallel threads (-1 auto) |
| `mip_opt_gap_rel` | Relative MIP optimality gap |
| `mip_opt_gap_abs` | Absolute MIP gap |
| `mip_numthreads` | MIP threads |
| `mip_outlevel` | MIP log detail |
| `bar_*` | Barrier tunables (`bar_maxcrossit`, `bar_feasible`, …) |
| `ms_enable` | Multi-start (nonconvex NLP) |

MINLP / UC pattern (smooth model, no MP logic):

```python
ampl.solve(
    solver="knitro",
    knitro_options="maxtime=7200 outlev=2 feastol=1e-6 mip_opt_gap_rel=0.01",
)
```

If the model has **logical constraints** or **`obj:multi`**, use the **MP2NL** pattern in the section above instead of bare `solver="knitro"`.

### Ipopt (`ipopt_options`)

Via `coin` module for open-source NLP:

| Option | Purpose |
|--------|---------|
| `max_cpu_time` | CPU time limit |
| `max_iter` / `maxit` | Iteration limit |
| `tol` | Convergence tolerance (relative) |
| `constr_viol_tol` | Constraint violation tolerance |
| `dual_inf_tol` | Dual infeasibility tolerance |
| `linear_solver` | Linear system solver (`ma27`, `ma57`, `mumps`, …) |
| `hessian_approximation` | `exact` vs `limited-memory` (L-BFGS) |
| `mu_strategy` | Barrier parameter update |
| `outlev` / `print_level` | Verbosity |
| `halt_on_ampl_error` | Stop on evaluation error |

```python
ampl.solve(
    solver="ipopt",
    ipopt_options="max_iter=5000 tol=1e-8 outlev=3 linear_solver=mumps",
)
```

---

## Tuning workflow

### Phase 1 — Baseline

1. Confirm **problem class** and **solver** (license/module available).
2. Set **`tech:outlev=1`** (or solver equivalent) and **`lim:time`** / **`maxtime`**.
3. For MIP: set **`mip:gap`** to business-required optimality.
4. Run once; record `solve_result`, objective, gap, time.

### Phase 2 — Targeted knobs

| Symptom | Try (fetch page first) |
|---------|-------------------------|
| Logical MIP, symmetric (Party Colab) | `mip:symmetry` (Gurobi/Xpress); manual cut/heur sweep per **Pattern 5** |
| Need strong branching (Paintshop Colab) | Xpress `mip:sbestimate`/`sbeffort`; Gurobi/CPLEX `mip:varbranch=3` |
| Offline parameter search | Xpress `tech:xprs_tunermode=1`; Gurobi `tech:tunebase=...`; CPLEX `tech:tunefile=...` |
| Benchmarking options fairly | `ampl.option["reset_initial_guesses"]=1` (AMPL) |
| Slow MIP, need feasible fast | `mip:focus=1` (Gurobi), `mip:emphasis=1` (CPLEX), `mip:heurlevel` (COPT) |
| Slow MIP, need proof of optimality | `mip:focus=2` or `3` |
| Memory pressure | `lim:mem`, `lim:softmem` (Gurobi); CPLEX memory emphasis |
| NLP not converging | Loosen then tighten `feastol`/`tol`; change `linear_solver` (Ipopt) |
| MINLP local minima | Knitro `ms_enable`, multistart; MP logic → **MP2NL** + Knitro; reformulation via modeler |
| Wrong reformulation | `acc:*` options (Gurobi); `cvt:*` (MP converter) |
| IIS run | `presolve=0`, `iis:find` / `iis:strategy` — coordinate with **ampl-debugger** |

### Phase 3 — Deliver

Provide a **minimal option string**, explain each knob, note license/module requirements, and suggest verification solve.

---

## Output format

```markdown
## Problem & solver
(class, solver, license/module)

## Recommended options
### mp_options
### <solver>_options
(amplpy + Pure AMPL snippets)

## Rationale
(per option, tied to user goal)

## Verified references
(URL(s) fetched)

## Next steps
(hand off to ampl-python to implement, ampl-debugger if still failing, etc.)
```

---

## Handoffs

**Skill vs. agent:** `ampl-debugger`, `ampl-supervisor`, and `ampl-explainer` below are agents — delegating means a separate context investigates and returns a report. Everything else is a skill — using it means loading new instructions into this same conversation.

| Situation | Delegate to |
|-----------|-------------|
| Implement options in codebase | **ampl-python** |
| IIS root cause / conflict analysis | **ampl-debugger** |
| Reformulation, new constraints | **ampl-modeler** / domain skills |
| Termination criterion no option can express (stalled improvement, external signal), lazy constraints, user cuts | **ampl-callbacks** |
| Pre-deploy option hygiene audit | **ampl-supervisor** |
| Explain what an option does in plain language | **ampl-explainer** |
| Still unclear which skill/agent fits | See [`rules/ampl-routing-disambiguation.md`](../../rules/ampl-routing-disambiguation.md) |

---

## Anti-patterns

- Setting `mip:gap=0` on large MIPs without time limit
- Tuning solver when the model structure is wrong (delegate to modeler)
- Copying Colab tuning notebooks without matching problem class

(Recommending options not verified on the solver's `options.html` is covered by [`rules/ampl-verified-references.md`](../../rules/ampl-verified-references.md) — not repeated here.)
