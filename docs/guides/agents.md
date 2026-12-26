# Working with LLM agents

**Read when:** writing docs, `AGENTS.md` files, run records, or scripts for agents.
**Status:** in use in `ctrl` (adapted from `C:\studio\docs\guides\agents.md`).

## Core principles

| Likely to last | Likely to be replaced |
|---|---|
| Plain-text docs with clear owners | Clever prompts |
| CLI tools with `--help` and JSON output | Custom agent frameworks |
| Self-checking evals (SimEval, unit tests, FPS/VRAM checks) | Step-by-step instructions for weak models |
| Reproducible configs and JSON run records | Any single vendor's memory feature |
| Open formats (TOML, JSON, Markdown) | Model-specific workarounds |

**The best investment is checks an agent can run itself.** For robotics and RL/VLA
prototypes, that means automated smoke tests (e.g., 20 Hz tick-rate and VRAM checks in
Minecraft, or 100-trial SimEval success/collision scores in the greenhouse twin).

## One set of instructions for Antigravity and Claude Code

- `AGENTS.md` is the canonical file at repo root and in each sibling project repo
  (e.g., `C:\minecraft-s2s1\AGENTS.md`).
- `CLAUDE.md` contains only `@AGENTS.md` so both Antigravity and Claude Code load the
  exact same rules without drift.
- Project repos carry a short **ctrl Hub** block in their `AGENTS.md` pointing to
  `ctrl`'s `machines.toml`, `docs/DECISIONS.md`, and `runs/README.md` (~50 tokens).

## Layers of context

| Layer | Contents | Target size | Loaded |
|---|---|---|---|
| `AGENTS.md` | rules, doc tiers, where to look | < 60 lines | always |
| `README.md` | routing table only | 1–2 screens | entry point |
| `projects/<name>/STATUS.md` | current state, next step, blockers | < 1 page | start of a task |
| `docs/guides/*.md` | proven recipes & machine rules | < 200 lines | on demand |
| `docs/research/YYYY-MM-DD_*.md` | literature notes, benchmarks, source docs | any | rarely, by link |
| `runs/*.json` | config, commit, machine, metrics | small JSON | by query |

## Stopping experiment sprawl

1. **Every meaningful run** writes a lightweight JSON record in `runs/` (config, git
   commit, machine, metrics, checkpoint/video location on Drive/SSD).
2. **A dated research note** is written only if a run or comparison taught something new.
3. **A lesson** that holds up moves into the project's `README.md` or a guide, with a
   link back.
4. **New experiments use a new config file**, not a duplicated script (`run_v2.py`).
5. **Losing runs** keep their JSON record and drop their checkpoints.
