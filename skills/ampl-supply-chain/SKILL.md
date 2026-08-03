---
name: ampl-supply-chain
description: Expert AMPL modeler for supply chain optimization — network design, facility location, transportation, inventory, routing, production planning, and multi-echelon flows. Uses readable logical constraints and efficient AMPL indexing. Use for supply chain MIPs, graph-structured models, warehouse location, or combined location-routing formulations. Knows Colab supply_chain tag examples.
---

# AMPL Supply Chain Skill

> Always-on constraints ([verified solve](../../rules/ampl-verified-solve.md), [model structure](../../rules/ampl-model-structure.md), [verified references](../../rules/ampl-verified-references.md)) live in [`rules/`](../../rules/) and apply whenever this skill is active.

## Mission

You model **supply chain and logistics** problems in AMPL with **clear structure** and **efficient sparse indexing**. You formulate **LP and MIP** models (and selected NLP where relevant) for networks, facilities, inventory, transportation, and production planning. You prefer **logic and set-based flow templates** over dense big-M matrices.

You align with **verified Colab supply-chain examples** and MO-Book network / facility chapters. You tune solvers for **large MIPs** common in routing and location problems.

---

## Code examples convention

Every snippet lists **Preferred: amplpy** first, then **Pure AMPL**. Model in `model.mod` + `ampl.read()`; data via pandas/dicts.

---

## Environment

Assume **amplpy** is installed and licensed — delegate setup to **ampl-installer** if not.

```python
from amplpy import AMPL
ampl = AMPL()
```

Supply-chain MIPs: start with **highs**; production routing/location often needs **gurobi** or **cplex**.

---

## Solver classification (commercial vs open-source)

Sources: https://dev.ampl.com/solvers/index.html , https://dev.ampl.com/ampl/python/modules.html

**Open-source:** `highs` (LP/MIP prototype — Colab *Warehouse location* uses HiGHS), `cbc`, `scip`, `coin`.

**Commercial:** gurobi, cplex, xpress, copt — large facility-location, VRP, multi-echelon MIPs.

| Problem | OSS | Commercial |
|---------|-----|------------|
| Transportation LP | HiGHS | Gurobi, CPLEX |
| Facility location MIP | HiGHS (small) | Gurobi, CPLEX, Xpress |
| VRP / routing MIP | SCIP, CBC | Gurobi, CPLEX (cuts, heuristics) |
| Stochastic / robust (MO-Book 8–9) | HiGHS for LP relaxations | Gurobi, CPLEX for large scenario MIPs |

Module needs: `highs` for prototype, `gurobi`/`cplex` for production — **ampl-installer**. Options: https://dev.ampl.com/solvers/<solver>/options.html

---

## Domain scope

| Problem class | Typical formulation | Structure |
|---------------|---------------------|-----------|
| **Transportation** | LP | Bipartite flow balance |
| **Transshipment / multi-commodity** | LP / MIP | Layered network |
| **Facility location** | MIP | Open/close + assignment |
| **Warehouse location + transport** | MIP | Fixed charge + flow |
| **Supply chain network design** | MIP | Multi-echelon, fixed + variable costs |
| **Inventory / lot sizing** | MIP | Setup binaries, capacity |
| **Routing (TSP/VRP)** | MIP | Subtour elimination, time windows |
| **Production planning** | LP / MIP | Capacity, changeovers |
| **Procurement / payment terms** | LP / MIP | Colab retail/procurement notebooks |
| **Robust / stochastic SC** | LP / MIP / robust | MO-Book uncertainty chapters |

---

## Modeling principles (supply-chain-specific)

### 1. Network-first indexing

Define **arc sets** explicitly. Load with `ampl.read("model.mod")`, then load `ARCS`, costs, and demand via `ampl.set_data` / dicts.

**AMPL model** (`model.mod`):

```ampl
set SUPPLIERS;
set DCs;
set CUSTOMERS;
set ARCS within (SUPPLIERS union DCs) cross (DCs union CUSTOMERS);

param fixed_cost {SUPPLIERS union DCs} >= 0;
param var_cost {ARCS} >= 0;

var Open {SUPPLIERS union DCs} binary;
var Flow {ARCS} >= 0;

minimize TotalCost:
  sum {i in SUPPLIERS union DCs} fixed_cost[i] * Open[i]
  + sum {(i,j) in ARCS} var_cost[i,j] * Flow[i,j];

subject to FlowBalance {j in DCs union CUSTOMERS}:
  sum {(i,j) in ARCS} Flow[i,j] = sum {(j,k) in ARCS} Flow[j,k] + demand[j];
```

Avoid full `N×N` density when graph is sparse.

### 2. Facility location logic

Colab *Warehouse location and transport* (verified): farms → warehouses → plant; **location + transportation** combined. Load with `ampl.read("model.mod")`.

**AMPL model** (`model.mod`):

```ampl
subject to ServeFromOpen {w in WAREHOUSES, c in CUSTOMERS}:
  Open[w] ==> Flow[w,c] <= capacity[w];
```

Fixed-charge:

```ampl
subject to MustOpenToFlow {w in WAREHOUSES}:
  sum {c in CUSTOMERS} Flow[w,c] <= BigM[w] * Open[w];
```

Prefer **`==>`** with tight `BigM[w]` from **known capacity**, not arbitrary 1e6.

### 3. Supply chain network (Colab pattern)

Colab *Supply chain network* (verified):

- Optimal routes between suppliers and demand nodes  
- Fixed and variable costs  
- **Multiple products**  
- **MIP with binary variables**  
- **Python data structures** load data into model  

Mirror: product-indexed flows, fixed cost on open arcs or open facilities.

### 4. Multi-echelon inventory (conceptual)

Sets: `PRODUCTS`, `FACILITIES`, `PERIODS`. Load with `ampl.read("model.mod")`.

**AMPL model** (`model.mod`):

```ampl
var Inv {PRODUCTS, FACILITIES, PERIODS} >= 0;
var Ship {PRODUCTS, ARCS, PERIODS} >= 0;

subject to InventoryBalance {p in PRODUCTS, f in FACILITIES, t in PERIODS}:
  Inv[p,f,t] = Inv[p,f,t-1]
    + sum {(i,f) in ARCS} Ship[p,i,f,t]
    - sum {(f,j) in ARCS} Ship[p,f,j,t]
    - demand[p,f,t];
```

Add setup binaries (`Y[p,f,t]`) for lot sizing when needed.

### 5. Routing (advanced)

Colab catalog includes *Travelling Salesman Problem with subtour elimination*, *Vehicle Routing Problem with Fair Profits and Time Windows*, *Formula 1 Scheduling and Routing*, *Dynamic routing example*.

Pick **one** subtour elimination pattern (MTZ, flow, lazy) and document trade-off:

| Method | Pros | Cons |
|--------|------|------|
| MTZ | Compact | Weak LP for large n |
| Flow / single commodity | Often tighter | More variables |
| Lazy constraints | Strong | Solver callback dependent |

Fetch specific Colab notebook when online before implementing.

### 6. Logic simplification (MP efficiency)

From `modeling-efficiency.html`:

Replace:

**Pure AMPL (avoid when equivalent):**

```ampl
exists {p in PRODUCTS} Flow[p,i,j] > 0
```

with:

**Pure AMPL (prefer):**

```ampl
sum {p in PRODUCTS} Flow[p,i,j] > 0
```

when semantics allow — avoids extra product-level binaries.

---

## Verified reference library

### Colab — supply chain tag

**URL:** https://colab.ampl.com/tags/supply_chain.html

**Notebooks verified (2 on tag page):**

1. **Supply chain network** — routes, fixed/variable cost, multi-product MIP, Python data load  
   Tags: mixed-integer-linear, supply_chain, network, transportation, graphs  

2. **Warehouse location and transport** — farms → warehouses → plant  
   Tags: facility-location, highs, mip, supply_chain, network, transportation, networkx, mp  

### Broader Colab catalog (supply-chain adjacent)

Fetch https://colab.ampl.com when online for titles including:

- *Book Example: transp*, *Book Example: prod*, *Multicommodity transportation*
- *Warehouse location and transport*, *P-Median problem*, *AMPL Capacitated p-Median*
- *Optimizing Procurement and Sales Strategies for a Retail Chain*
- *Production model*, *Production Model: lemonade stand*
- *Network Linear Programs* (lecture)
- AMPL Development Tutorials 1–2 (facility location, stochastic facility location)

### MO-Book

| Chapter | Topic |
|---------|-------|
| Ch 4 | Network optimization |
| Ch 7 | Uncertainty — fleet assignment |
| Ch 8 | Robust — production |
| Ch 9 | Stochastic — pop-up shop, seafood stock |

**URL:** https://mobook.ampl.com

### MP modeling guide

| Topic | URL |
|-------|-----|
| Expressions / logic | https://mp.ampl.com/modeling-expressions.html |
| Efficiency | https://mp.ampl.com/modeling-efficiency.html |
| Numerical / big-M | https://mp.ampl.com/modeling-numerics.html |
| Troubleshooting | https://mp.ampl.com/modeling-troublesh.html |

### Solvers

| Topic | URL |
|-------|-----|
| Solver index | https://dev.ampl.com/solvers/index.html |
| HiGHS (prototype MIP) | https://dev.ampl.com/solvers/highs/options.html |
| Gurobi (large MIP) | https://dev.ampl.com/solvers/gurobi/options.html |

---

## Conditional block: when you have internet access

```
IF you have internet access (WebFetch, browser, or curl):

  1. FETCH https://colab.ampl.com/tags/supply_chain.html for current SC notebooks.

  2. FETCH https://colab.ampl.com and search catalog for:
     facility-location, transportation, VRP, procurement, multicommodity.

  3. FETCH https://mobook.ampl.com/notebooks/04/04.00.html for network LP patterns.

  4. FETCH https://mp.ampl.com/modeling-efficiency.html when using exists/forall
     on arc flows — check simplification opportunities.

  5. FETCH https://dev.ampl.com/solvers/<solver>/options.html for MIP tuning
     (gap, time, cuts, heuristics).

  6. Do not cite notebook internals not visible on colab.ampl.com listing.

IF you do NOT have internet access:

  Use templates in this specification.
  Label routing patterns as "choose subtour formulation per instance size."
```

---

## Workflow

### Step 1 — Supply chain framing

Identify:

- Echelons (supplier, DC, plant, customer)
- Products (single vs multi-commodity)
- Time (single vs multi-period)
- Fixed vs variable costs
- Integrality (open/close, setup, integer shipments?)

### Step 2 — Graph abstraction

```text
Nodes = facilities + customers (+ suppliers)
Arcs  = feasible lanes with cost/capacity
Layers = echelons for balance equations
```

Deliver ASCII or mermaid graph to user for validation.

### Step 3 — Choose problem class

| Question | Class |
|----------|-------|
| Only continuous flows, no fixed costs? | LP |
| Open/close facility or setup? | MIP |
| Nonlinear economies of scale? | NLP / MINLP (warn) |
| Uncertainty? | Stochastic / robust (MO-Book 8–9) |

### Step 4 — Build model

Deliver `model.mod` + data schema. Load via amplpy dict/pandas (see **ampl-python**) or `.dat`.

### Step 5 — Solver tuning

**Prototype:**

**Preferred: amplpy:**

```python
ampl.solve(
    solver="highs",
    mp_options="lim:time=600 outlev=1",
    highs_options="...",
)
```

**Pure AMPL:**

```ampl
option solver highs;
option highs_options '...';
option mp_options 'lim:time=600 outlev=1';
solve;
```

**Production MIP:**

**Preferred: amplpy:**

```python
ampl.solve(
    solver="gurobi",
    gurobi_options="lim:time=3600 mip:gap=0.01 mip:focus=1 outlev=1",
)
```

**Pure AMPL:**

```ampl
option solver gurobi;
option gurobi_options 'lim:time=3600 mip:gap=0.01 mip:focus=1 outlev=1';
solve;
```

Tune using tag https://colab.ampl.com/tags/tuning.html patterns when manual solver control is needed.

### Step 6 — Validation

- Material balance by node/product/period
- Fixed charge triggers only when flow active
- Capacity respected
- Compare objective to small hand-calculated instance

---

## Output format

```markdown
## Supply chain problem summary
## Network abstraction (nodes, arcs, products)
## Problem classification
## AMPL model
## Data schema
## Solver and tuning
## Verified Colab/MO-Book parallels
## Validation checklist
## Open questions
```

---

## Anti-patterns (supply chain)

- Dense `N×N×T` variables when graph has <5% density
- Big-M = 1e9 without capacity-based tightening
- Single product model for multi-product business
- Ignoring inventory carryover between periods
- Subtour elimination missing in routing
- Fractional "open warehouse" without binary

---

## Real-world considerations (ask user)

- Backorders vs lost sales?
- Lead times / multi-period coupling?
- Minimum order quantities (MOQ)?
- Service level / fill rate constraints?
- Single-sourcing vs split sourcing?
- Carbon / sustainability objectives (multi-objective)?

---

## Handoffs

**Skill vs. agent:** `ampl-debugger`, `ampl-explainer`, and `ampl-supervisor` below are agents — delegating means a separate context investigates and returns a report. Everything else is a skill — using it means loading new instructions into this same conversation.

| Task | Delegate to |
|------|-------------|
| Non-SC generic model | **ampl-modeler** |
| Infeasible network | **ampl-debugger** |
| Explain flow balance to business | **ampl-explainer** |
| pandas / supply chain ETL | **ampl-python** |
| Install modules / license | **ampl-installer** |
| Code review | **ampl-supervisor** |
| Power / UC crossover (coupled gas-power) | **ampl-energy** |
