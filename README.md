# AMPL experts support with Agentic AI

On demand expert knowledge for modeling, solver tuning, debugging, explainability, installation for Mathematical Optimization with AMPL. This repository includes Skills, Agents, and Rules for agentic tools like Claude Code, Codex, Cursor...

| Layer | Question it answers | Activation | Location |
|-------|----------------------|------------|----------|
| **Skills** | How do I do this task? | Loaded on demand when `description` matches | [skills/](skills/) |
| **Agents** | Who handles this bounded, read-only job? | Delegated to a separate context, returns a report | [agents/](agents/) |
| **Rules** | What must always be true? | Always-on, every AMPL task | [rules/](rules/) |

Knowledge consists in Markdown files for Skills, Agents, Rules, and also a References section pointing to official documentation sources to improve quality of replies and reduce hallucinations (internet connection is recommended when using this repo).

## Install

This repo is laid out so agentic tools discover it automatically. Place it where your tool already looks:

| Scope | Cursor | Claude Code | Codex |
|-------|--------|-------------|-------|
| **This project only** | `.cursor/` | `.claude/` | `.codex/` |
| **All projects (home)** | `~/.cursor/` | `~/.claude/` | `~/.codex/` |

```bash
# Project-local (from your AMPL project root) — pick one
git clone <this-repo-url> .cursor
git clone <this-repo-url> .claude
git clone <this-repo-url> .codex

# Or globally for every project
git clone <this-repo-url> ~/.cursor
git clone <this-repo-url> ~/.claude
git clone <this-repo-url> ~/.codex
```

**Recommended:** keep `skills/`, `agents/`, `rules/`, and `references/` as separate folders under `.cursor`, `.claude`, or `.codex` (project or home). Most tools infer those paths correctly even if the layout is flatter, but the separated folders match how Cursor, Claude Code, and Codex discover content and avoid collisions with other config in the same directory.

If that folder already exists, clone elsewhere and copy (or symlink) `skills/`, `agents/`, `rules/`, and `references/` into it.

That is enough. The repo root maps onto the tool folder, so:

- [`skills/`](skills/) — on-demand playbooks (`ampl-installer`, `ampl-modeler`, `ampl-tuner`, `ampl-python`, `ampl-energy`, `ampl-supply-chain`)
- [`agents/`](agents/) — delegated specialists (`ampl-debugger`, `ampl-explainer`, `ampl-supervisor`)
- [`rules/`](rules/) — always-on constraints (verified solve, model structure, verified URLs, session hygiene, routing)
- [`references/references.md`](references/references.md) — URL library the agent should open and fetch from before inventing AMPL syntax or solver options

The skill ↔ agent split is a packaging hint, not a hard law — move a file either way if your harness behaves better that way. Any single markdown file also works pasted or `@`-attached as a system prompt ([portability note](#portability-note)).

**Tip:** description-matching usually picks the right skill or agent, but naming it explicitly gives more reliable behavior — e.g. `/ampl-tuner`, `@ampl-debugger`, or "use the ampl-energy skill". Prefer an explicit call when the task is ambiguous or you want a specific specialist.

**Smoke check:** ask to install amplpy, build a unit-commitment model, debug an infeasible solve, or tune Gurobi options — the matching skill or agent should load, and it should consult `references/references.md` before inventing options.

## Skills (on demand)

See [skills/README.md](skills/README.md) for the full table (`ampl-installer`, `ampl-modeler`, `ampl-tuner`, `ampl-python`, `ampl-energy`, `ampl-supply-chain`) and the frontmatter convention — it differs from the agent convention below in a way that matters (single-line `description`, not a YAML block scalar).

## Agents (delegated, read-only)

See [agents/README.md](agents/README.md) for the full table (`ampl-debugger`, `ampl-explainer`, `ampl-supervisor`).

## Rules (always-on)

| Rule | File |
|------|------|
| Never claim a solve outcome without a verified `solve_result` | [ampl-verified-solve.md](rules/ampl-verified-solve.md) |
| `.mod` + `ampl.read()`; `ampl.eval()` only for short fragments | [ampl-model-structure.md](rules/ampl-model-structure.md) |
| Cite only verified URLs; fetch before inventing syntax/options | [ampl-verified-references.md](rules/ampl-verified-references.md) |
| amplpy session hygiene (one `AMPL()` per worker, `close()`, no committed UUIDs) | [ampl-session-hygiene.md](rules/ampl-session-hygiene.md) |
| Tie-breakers when more than one skill/agent plausibly matches | [ampl-routing-disambiguation.md](rules/ampl-routing-disambiguation.md) |

## Portability note

Skills and Agents (in the Claude/Cursor sense of on-demand-loaded vs. delegated-context files) are Claude/Cursor-native *packaging*, not a different file format. Every file in this repo is still plain markdown with `name` + `description` frontmatter and no tool/model lists — a harness with no skill or agent discovery can load any single file directly as a system prompt, exactly as the original flat `agents/` layout worked. What changed is which files get auto-discovered and which get delegated; not the self-containment of the content itself.

## Verified references

**Canonical library:** [references/references.md](references/references.md) — every URL cited anywhere in this repo is listed there (install, IDE, MP guide, solvers, Colab notebooks, MO-Book, complete alphabetical index §9). Add new links to that file when updating a skill, agent, or rule.

## About this project

Beta repo to make the most of your optimization tools. Please, feel free to send suggestions to marcos@ampl.com

