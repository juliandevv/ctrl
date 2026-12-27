# minecraft-s2s1 — Async System 2 + System 1 Prototype

**Repo:** `https://github.com/juliandevv/minecraft-s2s1` (public)
**Paths:** `C:\minecraft-s2s1` (`brick`), `/home/ju/minecraft-s2s1` (`ada`), `/home/Julian/Projects/minecraft-s2s1` (`office`)
**Target machine:** `ada` (WSL2 Ubuntu 24.04, RTX 3500 Ada 12 GB)
**Run records:** [runs/minecraft-s2s1/](../runs/README.md)
**Source guide:** [2026-12-26_minecraft-s2s1-guide.md](../docs/research/2026-12-26_minecraft-s2s1-guide.md)

## Goal
Zero-hardware proof-of-concept of a hierarchical robotics control loop — pairing a slow
cloud Frontier VLM (**System 2**, ~0.2–0.5 Hz) with a fast 20 Hz local visuomotor policy
(**System 1**, STEVE-1 via MineStudio) — to test async orchestration, prompt grounding,
stall watchdogs, and failure recovery before investing in physical robot hardware.

## Architecture & VRAM budget (`ada` 12 GB)
- **System 2:** Cloud Vision API (`google-genai`, Gemini Flash/Flash-Lite) polling
  downscaled screenshots every 3–5 s (0 GB local VRAM).
- **Harness:** Async Python loop, constrained 12-skill prompt menu, strict JSON output,
  3 s SSIM stall watchdog, deterministic MineStudio callbacks for crafting/UI.
- **System 1:** STEVE-1 (VPT + MineCLIP + CVAE) in fp16/bf16 under `torch.inference_mode()`
  (~4.0–5.5 GB VRAM); MineStudio + VirtualGL (~1.0–2.0 GB VRAM). Total ~5.5–7.5 GB.

## Milestones
- [x] **M1:** Local 20 Hz STEVE-1 baseline (`"chop trees"`, 400 ticks) — passed on `ada` (`29.6 Hz` mean / `34.6 Hz` warmed, `2.3 GB` peak VRAM, headless Xvfb; [run record](../runs/minecraft-s2s1/2026-12-26_m1_ada.json)).
- [x] **M2:** Async cloud VLM thread (`gemini-3.5-flash-lite`) + deterministic inventory/crafting tools + 3 s SSIM watchdog — verified on `ada` (`32.0 Hz` mean, `2.3 GB` VRAM, 4/4 free-tier API calls OK at `1.69 s` mean latency, gathered 3 `birch_log`; [run record](../runs/minecraft-s2s1/2026-12-26_m2_ada.json)).
- [x] **M2.5:** STEVE-1 20-trial behavioral breadth sweep ([report](../docs/research/2026-12-26_steve1-behavior-breadth.md)) + VLA survey ([survey](../docs/research/2026-12-26_minecraft-vla-action-agent-survey.md)) — identified STEVE-1 as bottleneck; agreed to pivot to **HiSTEVE-style harness + ROCKET-3**.
- [x] **M3a (Smoke Test):** Portable HiSTEVE-style harness (`src/harness/`) + **ROCKET-3** (`CraftJarvis/ROCKET-3-1.5x`) System 1 backend + Gemini 2D pointing -> one-shot goal mask -> policy-coupled `visibility`/`value` state detector — **verified on `ada`** ([run record](../runs/minecraft-s2s1/2026-12-26_rocket3_smoke_ada.json)).
- [x] **M3b (Harness Ablations & Tech-Tree Progression):** Goal-patch caching (`87.4 Hz` isolated), one-shot `SAM-2.1-hiera-tiny` tight 2–3 block cluster masks, minimal 3-trigger `StateDetector`, `pause_on_replan` + `reset_memory_on_goal`, crafting memory, ego-reposition primitives, 3-frame + proprioception S2, 3D ray re-projection, and world-placed `crafting_table` gating — autonomously placed table & crafted `wooden_pickaxe` (`22–28 Hz`, `1.44 GB` VRAM, `0.67°` mean yaw, `90%` target lock; [ablation report](../docs/research/2026-12-26_rocket3-harness-ablation.md), [run record](../runs/minecraft-s2s1/2026-12-26_rocket3_placed_table_3600_ada.json)).
- [x] **M4 (3-Layer Split — S3 Cloud + S2 Local Qwen3-VL-4B + S1 ROCKET-3):** Verified on `ada` (`486de54`, 45/45 unit tests): `274–437 ms` local S2 (ultra-compact `s/t/p/e` schema), `22–50 Hz` live control loop, `5.65–5.73 GB` total VRAM, `6.1×` fewer cloud tokens (`20.2k` vs `124.6k`), `extreme_hills` `stone_pickaxe` speed record in `1,107 ticks`, Full Stone Age Kit (`stone_pickaxe` + `furnace` + `stone_sword`) in `2,444 ticks`, and 3/3 causal ablations validated ([overnight report](../docs/research/2026-12-27_minecraft-s1s2s3-overnight-report.md)).
- [x] **M5 (Zero-Shortcut OpenHA-7B `Q4_K_M` + `Motion_policy-2509` on `ada`):** Built & wired `MotionAgent` (`src/agents/motion_agent.py`), `OpenHALocalS2` (`src/local_s2.py`), and `configs/openha_motion.toml` (`ego_primitives = false`, `include_dig_down = false`, `reproject_3d = false`; 46/46 unit tests). Benchmarked on `ada` (`145.6 ms` 1-frame / `221.6 ms` 2-frame, `7.23 GiB` combined VRAM; [bench record](../runs/minecraft-s2s1/2026-12-27_ada_openha_q4km_bench.json)). Verified live in MineStudio (`30.7–40.4 Hz`, `163–179 ms` S2, `7.35 GiB` peak VRAM, `0` ego ticks, `0` paused ticks, native `place/use` firing up to `43` ticks on L3).
- [x] **M5d (OpenHA Config Exploration & Dual-S1 `ROCKET-3 + Motion_policy`):** Swept 26 runs across all 6 CraftJarvis OpenHA prompt modes (`motion`, `motion_coa`, `grounding`, `grounding_coa`, `text_action`, `mix`) on `ada` ([report](../docs/research/2026-12-27_openha-config-exploration.md), [run record](../runs/minecraft-s2s1/2026-12-27_openha_exploration_26runs_ada.json)). Combining `grounding_coa` + CraftJarvis `no_approach=true` + 60-tick visibility-gated lock + **Dual-S1 (`ROCKET-3 + SAM2` + `Motion_policy`)** jumped from `0` to `12` target items (`5 oak_log`, `2 birch_log`, `5 cobblestone` in 800-tick trials) at `18–19 Hz` and `8.6 GB` VRAM. Wired `DualS1Agent` + `configs/openha_dual_s1.toml` (47/47 unit tests).
- [x] **M5e (S3 $\leftrightarrow$ S2 $\leftrightarrow$ Dual-S1 Dialogue & Zero-Shortcut Stone Age Mastery):** Added S3 `s2_mode` (`grounding` / `motion` / `motion_then_ground`) + `motion_command` + semantic grounding guard + prompt canonicalizer + safe dig-down handoff (`9117b8b`). Achieved **0-ego-tick Full Stone Age Kit** (`stone_pickaxe` + `furnace` + `stone_sword` + `coal: 2`) in **`2,290` ticks** (`22.2 Hz`, `8.6 GB` VRAM — beating M4's scripted-`dig_down` record of `2,444` ticks!), plus **`1,435`-tick** `stone_pickaxe` on unseen seed `s99` and `2,471`-tick `stone_pickaxe` on `s101` ([sprint record](../runs/minecraft-s2s1/2026-12-27_m5e_dialogue_sprint_ada.json)).
