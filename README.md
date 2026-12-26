# ctrl

Hub for robotics, Physical AI, VLA, and Real-to-Sim-to-Real capstone ideas and initial
prototypes. Tracks machines, plans, decisions, lightweight run records, and early
project code. **Read only the row you need.**

## Start here

| Need | Read |
|---|---|
| What's active, what's next, open questions | [docs/PLAN.md](docs/PLAN.md) |
| Whether a choice is settled or proposed | [docs/DECISIONS.md](docs/DECISIONS.md) |
| Machines, GPUs, paths, and caveats | [machines.toml](machines.toml) |
| Active projects and capstone tracks | [projects/README.md](projects/README.md) |
| Lightweight experiment run records | [runs/README.md](runs/README.md) |

## Guides

| Need | Read | State |
|---|---|---|
| Where to run a job, hardware & VRAM limits | [compute](docs/guides/compute.md) | `brick`, `ada`, `office`, `devbox`, `colab` profiled |
| Cross-machine workflow, syncing state & heavy data | [multi-device](docs/guides/multi-device.md) | git-first hub + Drive/HDD data convention |
| Run headless GPU jobs on Google Colab | [colab](docs/guides/colab.md) | working (`google-colab-cli --auth=adc`) |
| Write docs, skills, run records, or tools for agents | [agents](docs/guides/agents.md) | in use |

## Projects

| Project | Focus | Target Machine | State |
|---|---|---|---|
| [minecraft-s2s1](projects/minecraft-s2s1.md) | Portable HiSTEVE-style harness + async VLM (System 2) + ROCKET-3 / STEVE-1 (System 1) | `ada` (WSL2, RTX 3500 Ada) | M3b verified (`ROCKET-3` + SAM-2.1-tiny + placed-table gating, `22–28 Hz`, `1.4 GB` VRAM) |
| [ag-greenhouse-capstone](projects/ag-greenhouse-capstone/README.md) | Winter greenhouse manipulator: 3DGS Real2Sim2Real + VLA | `office` (5070 Ti) + cloud GPU | scoped (pre-Fall prep) |

## Research

Dated background notes and source references. Open only when checking details or numbers.

| Topic | Report |
|---|---|
| Physical AI, VLAs, Real2Sim2Real, industrial crossover & 6 capstone ideas | [ag VLA landscape](docs/research/2026-12-21_ag-vla-landscape.md) |
| Budget arms, 3DGS-to-physics, VLA policy ladder, teleop & System ID | [ag manipulator stack](docs/research/2026-12-21_ag-manipulator-stack.md) |
| Minecraft System 2 + System 1 prototype architecture & setup (Drive export) | [minecraft S2+S1 guide](docs/research/2026-12-26_minecraft-s2s1-guide.md) |
| STEVE-1 behavioral breadth (20 pure-S1 trials, CFG/phrasing quirks, S2<->S1 wiring) | [STEVE-1 breadth](docs/research/2026-12-26_steve1-behavior-breadth.md) |
| HiSTEVE 1.0 & CraftJarvis VLA survey + robotics-aligned replacement plan | [Minecraft VLA survey](docs/research/2026-12-26_minecraft-vla-action-agent-survey.md) |
| ROCKET-3 + HiSTEVE harness profiling, ablations, 3D re-projection & placed-table gating | [ROCKET-3 ablation](docs/research/2026-12-26_rocket3-harness-ablation.md) |
