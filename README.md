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
| Bring up `ada` (12 GB) for `Q4_K_M` OpenHA-7B + `Motion_policy` (M5) | [ada-openha-handoff](docs/guides/ada-openha-handoff.md) | complete (`30.7–40.4 Hz`, `163–179 ms` S2, `7.35 GiB` VRAM) |
| Onboard `office` (5070 Ti) for FP8 OpenHA + `Motion_policy` (M5) | [office-openha-handoff](docs/guides/office-openha-handoff.md) | standby (`office` offline) |

## Projects

| Project | Focus | Target Machine | State |
|---|---|---|---|
| [minecraft-s2s1](projects/minecraft-s2s1.md) | Portable HiSTEVE-style 3-layer harness (Cloud S3 + Local S2 OpenHA-7B / Qwen3-VL-4B + Motion_policy / ROCKET-3 S1) | `ada` (WSL2, RTX 3500 Ada) | M5 verified (zero-shortcut OpenHA-7B + `Motion_policy`: `30.7–40.4 Hz`, `163–179 ms` S2, `7.35 GiB` VRAM, `0` ego ticks, native `place/use`) |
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
| Local tactical S2 VLM & inference engine benchmark on `ada` (`llama.cpp` vs `vLLM`, Qwen2.5/3-VL) | [local S2 benchmark](docs/research/2026-12-26_local-s2-vlm-benchmark.md) |
| Overnight S3+S2+S1 research sprint: 3-layer architecture, multi-seed benchmarks, ablations & generalization | [S3+S2+S1 overnight report](docs/research/2026-12-27_minecraft-s1s2s3-overnight-report.md) |
| OpenHA-7B config exploration (6 prompt modes, `no_approach`, Dual-S1 `ROCKET-3 + Motion_policy`, 26 runs) | [OpenHA config exploration](docs/research/2026-12-27_openha-config-exploration.md) |
