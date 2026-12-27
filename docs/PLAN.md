# Plan

**Read when:** deciding what to build next, or how a new idea or prototype fits.
Update the state table when something changes. Settled choices go in
[DECISIONS.md](DECISIONS.md).

## The idea

Use `ctrl` as a lightweight hub for Physical AI / robotics capstone planning and early
prototypes before committing to physical hardware. Keep three things cleanly separated:

| Thing | Lifetime | Home |
|---|---|---|
| **Plans, docs, configs & early code** | long-lived, small | `ctrl` repo (git) |
| **Experiment run records** | permanent, lightweight JSON | `runs/` (git) |
| **Datasets, checkpoints, 3DGS scans, videos** | heavy, replaceable or archived | local SSD + Google Drive / portable HDD (never git) |

Prototypes live in separate public sibling repos (starting with
`juliandevv/minecraft-s2s1`) and are referenced by brief in `projects/`.

## Current state (2026-12-27)

| Piece | State | Where |
|---|---|---|
| Repo structure & hierarchical docs | **live** (public repo `juliandevv/ctrl`) | [README.md](../README.md), [AGENTS.md](../AGENTS.md) |
| Machine profiles & compute routing | **profiled** (`brick`, `ada`, `office`, `devbox`, `colab`) | [machines.toml](../machines.toml), [compute](guides/compute.md) |
| Cross-machine workflow & run records | **agreed** (git-first hub) | [multi-device](guides/multi-device.md), [runs/README.md](../runs/README.md) |
| **Project 1: Minecraft S2+S1 prototype** | **M4 verified (3-layer S3+S2+S1)** on `ada` — Cloud S3 (`gemini-3.5-flash-lite`) + Local S2 (`Qwen3-VL-4B` @ `274–437 ms`, `6.1×` fewer cloud tokens) + S1 (`ROCKET-3` + native `SAM-2.1-tiny` @ `22–50 Hz`, `5.7 GB` VRAM); `1,107`-tick `stone_pickaxe` speed record, Full Stone Age Kit in `2,444` ticks, 3/3 causal ablations | [minecraft-s2s1](../projects/minecraft-s2s1.md) |
| **Capstone track: Winter Greenhouse Manipulator** | **scoped** — pre-Fall faculty outreach & team formation | [ag-greenhouse-capstone](../projects/ag-greenhouse-capstone/README.md) |
| Agricultural VLA & manipulator research | **summarized** in Tier 3 research docs | [ag-vla-landscape](research/2026-12-21_ag-vla-landscape.md), [ag-manipulator-stack](research/2026-12-21_ag-manipulator-stack.md) |

## Build order

1. **Bootstrap `ada` WSL2** — clone `juliandevv/ctrl` and `juliandevv/minecraft-s2s1`
   into `/home/ju/`.
2. **Minecraft System 2 + System 1 prototype (`ada` WSL2)** — zero-hardware testbed for
   dual-system orchestration, prompt grounding, stall watchdogs, and failure logging:
   - Milestone 1: 20 Hz STEVE-1 baseline in MineStudio (<8 GB VRAM).
   - Milestone 2: Async cloud VLM loop (every 3–5 s) swapping cached MineCLIP goals.
   - Milestone 3: Multi-step survival task + failure-mode taxonomy (direct lessons for
     real robot VLA orchestration).
3. **Capstone prep (parallel, low-effort)** — reach out to McMaster ECE/Mech profs
   (Dr. Sirouspour, Dr. Bone, Dr. Giamou) with the 1-page winter greenhouse scope,
   confirm cross-department team rules (`ELECENG 4OI6` + Mech/Mechatronics), and scout
   PiPER lab loan / funding.
4. **First real-world robotics bridge** — once S2+S1 orchestration patterns are proven in
   Minecraft, stand up 3DGS-to-MuJoCo/Isaac Lab prototyping on `office` (RTX 5070 Ti)
   using existing scanning workflow from `C:\studio` / `C:\volumes`.

## Open questions for the user

1. On `ada`, do you want to run MineStudio in WSL2 Ubuntu 24.04 with Conda + VirtualGL,
   or via the official MineStudio Docker container?
2. For the winter greenhouse capstone, which specific crop (tomatoes, peppers, herbs,
   strawberries) and target greenhouse access do you want to anchor Phase 2 measurements?
