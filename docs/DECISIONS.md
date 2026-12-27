# Decisions

**Read when:** before proposing structure, or when a guide seems to conflict with a
request. One row per question. When a decision changes, edit the row and its date.

**Agreed** means the user said so. **Proposed** means an agent suggested it and nobody
has objected yet, so check before building on it.

## Structure & Docs

| # | Question | Answer | Status |
|---|---|---|---|
| 1 | Repo purpose and location? | `C:\ctrl` hub for capstone ideas, research notes, and project briefs/run records | agreed 2026-12-26 |
| 2 | Documentation layout? | 3-tier hierarchy modeled on `studio` (`README.md` routes -> `docs/` guides/plan/decisions -> dated `docs/research/`) | agreed 2026-12-26 |
| 3 | Agent instructions? | `AGENTS.md` + one-line `CLAUDE.md` (`@AGENTS.md`) at repo root and project repos | agreed 2026-12-26 |
| 4 | Where do prototypes live? | Separate sibling repos (e.g. `minecraft-s2s1`), referenced by brief in `ctrl/projects/` | agreed 2026-12-26 |
| 5 | Where do heavy artifacts live? | Never in git; local SSD + Google Drive / portable HDD, tracked via JSON run records in `runs/` | agreed 2026-12-26 |
| 6 | Git remote visibility? | **Public** GitHub repos (`juliandevv/ctrl`, `juliandevv/minecraft-s2s1`, etc.) — no secrets or private data | agreed 2026-12-26 |

## Cross-Machine Orchestration

| # | Question | Answer | Status |
|---|---|---|---|
| 10 | Machine naming & profiles? | Reuse `studio` names (`brick`, `ada`, `office`, `devbox`, `colab`) + `cloud_gpu` placeholder in `machines.toml` | agreed 2026-12-26 |
| 11 | How do machines coordinate? | Git-first async sync (`machines.toml`, `STATUS.md`, `runs/*.json`); no requirement for machines to be online together | agreed 2026-12-26 |
| 12 | Experiment hygiene? | Config-driven runs + lightweight JSON run records in `runs/` instead of copied scripts | agreed 2026-12-26 |

## Projects & Capstone

| # | Question | Answer | Status |
|---|---|---|---|
| 20 | First prototype project? | Minecraft System 2 (cloud VLM) + System 1 (STEVE-1 20 Hz via MineStudio) on `ada` in standalone repo `juliandevv/minecraft-s2s1` | agreed 2026-12-26 |
| 21 | MineStudio runtime on `ada`? | WSL2 Ubuntu 24.04 with `uv` venv (`~/venvs/minestudio`, Python 3.10, reusing `~/wheelhouse`) + `apt` (`openjdk-8-jdk`, `xvfb`) + WSLg/`xvfb` rendering (no Docker/Conda) | proposed 2026-12-26 |
| 22 | System 2 VLM model for `minecraft-s2s1`? | `gemini-3.5-flash-lite` via `google-genai` (`media_resolution=medium`, `thinking_level=minimal`) | agreed 2026-12-26 |
| 22b | Next System 1 action agent & harness for `minecraft-s2s1`? | Portable **HiSTEVE-style harness** (subtask contracts, visual verifier, landmark memory, policy-coupled state detector) + **ROCKET-3** (`CraftJarvis/ROCKET-3-1.5x`, cross-view goal mask via one-shot SAM-2 / Gemini 2D pointing, deterministic `tools.py` kept for crafting/equipping); STEVE-1 kept as A/B baseline; JARVIS-VLA/OpenHA deferred to keep compute low | agreed 2026-12-26 |
| 22c | ROCKET-3 harness recipe & 3×3 crafting gate? | Minimal 3-trigger `StateDetector` (`inventory_gain`, `visibility_drop/lost`, `budget_expired` — STEVE-1 stall heuristics removed) + `reset_memory_on_goal` + `pause_on_replan` + one-shot `SAM-2.1-hiera-tiny` tight cluster masks + `crafting_memory` + ego-reposition primitives + 3-frame/proprio S2 + 3D ray re-projection; 3×3 crafting requires `crafting_table` in inventory (no world-placement proximity gate) | agreed 2026-12-26 |
| 22d | M5 general-control foundation (`minecraft-s2s1`)? | **OpenHA-7B + `Minecraft-Motion_policy-2509`** (20+ Hz closed-loop S1) under our async RTC harness with **zero scripted `ego_primitives`**; start on **`ada`** (12 GB, `llama.cpp` `Q4_K_M` + `mmproj-F16`) while `office` is offline, then upgrade to **`office`** (5070 Ti 16 GB, native Blackwell FP8 via `vLLM`/`SGLang`) when online | agreed 2026-12-27 |
| 23 | Primary capstone direction? | Winter greenhouse manipulator: AgileX PiPER + custom EOAT + cheap cameras + 3DGS Real2Sim2Real + VLA | agreed 2026-12-21 |
| 24 | Capstone testbed progression? | Stage 1 benchtop bring-up -> Stage 2 rolling hand cart in winter greenhouse | agreed 2026-12-21 |
| 25 | Capstone team composition? | 4 students: 2-3 ECE + 1 Mechanical/Mechatronics (McMaster `ELECENG 4OI6` cross-dept approval needed) | agreed 2026-12-21 |
| 26 | Target winter greenhouse crop? | TBD (tomatoes, peppers, herbs, or strawberries) | open |
| 27 | Primary physics simulator for capstone? | TBD — MuJoCo/MJX (lightweight, strong contact) vs Isaac Lab + NuRec (native 3DGS, Linux RTX 5070 Ti) | open |
