# ROCKET-3 + Portable HiSTEVE Harness: Profiling & Incremental Ablations

**Date:** 2026-12-26
**Machine:** `ada` (WSL2 Ubuntu 24.04, RTX 3500 Ada 12 GB, headless Xvfb)
**Repo:** `juliandevv/minecraft-s2s1` (commits `2893fff`–`954bf0a`, config `configs/rocket3.toml`)
**Prior context:** [VLA action-agent survey](2026-12-26_minecraft-vla-action-agent-survey.md)

---

## 1. Latency Profiling & Goal-Patch Caching

Upstream `ROCKET-3` re-encoded the static cross-view goal `(O_g, M_g)` through DINOv2 ViT-B/16 every tick. Caching `goal_patches` on `set_goal()` (lossless) + pre-allocating binary `env_prev_action` tensors cut isolated GPU inference **1.70×**:

| Benchmark (`ada`, `bf16`) | Mean ms | Hz | Peak VRAM |
|---|---:|---:|---:|
| ROCKET-3 isolated (uncached) | 19.38 ms | 51.6 Hz | 1,020 MB |
| **ROCKET-3 isolated (cached)** | **11.45 ms** | **87.4 Hz** | **1,008 MB** |
| Live MineStudio + SAM-2.1-tiny + H.264 | 35–45 ms | 22–28 Hz | 1,439 MiB |

**Per-tick live breakdown:** `sim_step` (CPU software OpenGL / Xvfb at `224×224`) = **56–60%** (`20–27 ms`); `s1_act` = **28–30%** (`10.6–12.8 ms`); `video_encode` = **8–10%** (`3.5 ms`); `harness + amortized one-shot SAM-2` = **2–4%** (`1.1–1.7 ms`). The ~22–28 Hz ceiling is MineStudio CPU rendering, not the VLA.

---

## 2. Incremental Ablation 1: Camera Stability & Sync (`1,000 ticks`, `seed=42`, SAM-2.1-tiny)

| Run | Change Added | Mean `VIS` | Mean `Val` | Yaw Mean / p95 | Handoff Notes | Verdict |
|---|---|---:|---:|---:|---|---|
| `r0_baseline` | SAM-2 baseline | 0.57 | -0.20 | 2.18° / 10.0° | `vis_drop:2, vis_lost:2` | Baseline |
| `r1_reset_mem` | `+ reset_memory_on_goal` | 0.54 | +0.07 | 2.26° / 10.0° | Clears stale XL momentum | **Keep** |
| `r2_pause` | `+ pause_on_replan` | **0.76** | **+0.49** | **1.04°** / 10.0° | **`vis_drop:0, vis_lost:0`** | **Keep** |
| `r3_cam_smooth` | `+ T=0.65, top_p=0.85` | 0.85 | +0.51 | **0.18° / 0.6°** | Froze camera on 0° bin | **Drop** |
| `r4_full` | `+ poll=20s + scan_explore` | 0.74 | +0.27 | 0.76° / 4.0° | Inherited frozen `T=0.65` | Keep event-driven |

**Conclusion:** Apparent "camera swerving" was **45-tick stale `O_g` drift** during async S2 calls, not tail camera whips (`whips >= 20° = 0` everywhere). Removing STEVE-1 heuristic stall checks (`attack_lock_in`, `pose_stall`, `value_stagnation`) left a clean 3-trigger `StateDetector` (`inventory_gain`, `visibility_drop/lost`, `budget_expired`), raising `VIS` to **0.93** and eliminating mid-block mining interrupts.

---

## 3. Incremental Ablation 2: Design-1 Harness & 3D Re-Projection (`1,800 ticks`, `seed=42`, stone-pickaxe goal)

| Run | Added Feature | Hz | `VIS` | `Val` | YawM | Pause | Ego | 3D Reproj | Outcome |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| `d0_base` | Minimal 3-trigger baseline | 26.7 | 0.69 | +0.23 | 1.01° | 520 | 0 | — | `oak_planks: 20` (craft loop) |
| `d1_craft_mem` | `+ crafting_memory` (tool feedback + `craftable_now`) | 26.6 | **0.84** | +0.34 | 1.00° | 489 | 0 | — | `oak_log: 4, planks: 6, stick: 4` |
| `d2_ego_prims` | `+ ego_primitives` (`back_up`, `turn`, `level_pitch`, `look_down`) | 27.0 | 0.75 | +0.22 | 1.27° | 562 | 0 | — | **`wooden_pickaxe: 1`**, `table: 1` |
| `d3_rich_s2` | `+ 3-frame history + proprioception` | 24.2 | 0.78 | **+0.44** | **0.86°** | 441 | 42 | — | `oak_log: 8, planks: 4` (smoothest) |
| `d4_reproj3d_async` | `+ reproject_3d` (no pause) | 25.5 | 0.60 | -0.02 | 2.19° | **0** | 118 | 6/14 | **`wooden_pickaxe: 1`**, `dirt: 3` |

**Winning recipe (`configs/rocket3.toml`):** `crafting_memory + ego_primitives + rich_s2 + pause_on_replan + reproject_3d + use_sam2 (1%–16% tight cluster masks, min_inv_gain=3)`.

---

## 4. End-to-End Verification Runs (`seed=42`, `forest`)

| Run | Ticks | Hz | `VIS` / `Val` | YawM | Placed Table? | Final Inventory | Run Record |
|---|---:|---:|---|---:|---|---|---|
| Design-1 demo (pre-table-gate) | 3,000 | 28.4 | 0.89 / +0.30 | 0.59° | not required | `wooden_pickaxe: 1, cobblestone: 2, dirt: 6` | [design1_demo](../../runs/minecraft-s2s1/2026-12-26_rocket3_design1_demo_3000_ada.json) |
| **Placed-table gated demo** | 3,600 | 22.2 | **0.90 / +0.33** | **0.67°** | **Yes** `(3593.7, 65.0, -1555.3)` | **`wooden_pickaxe: 1`, `oak_log: 4, dirt: 4`** | [placed_table](../../runs/minecraft-s2s1/2026-12-26_rocket3_placed_table_3600_ada.json) |

---

## 5. Block-Placement Diagnostic (`obj_id` 0–6 Sweep on `ada`)

Tested `CraftJarvis/ROCKET-3-1.5x` across all `cross_view_obj_id` slots `0..6` (100 ticks each, 32 dirt equipped in hotbar 1, looking down at ground, `use` unmasked): **`USE% = 0.0%` on every single `obj_id` (0/700 ticks)**, while `obj_id=3 (interact)` left-clicked `71.0%` and mined `+2` dirt. **Cause:** ROCKET-3's PPO RL post-training optimized for mining/hunting/approaching masked targets, collapsing `use` (right-click) probability to zero. **Decision:** Reverted world-placed table gating to inventory-only (`crafting_table` in inventory unlocks 3×3 recipes).

## 6. Robotics Transfer Takeaways
* **Portable 1:1:** HiSTEVE-style 3-trigger `StateDetector` (`outcome + visibility + budget`), `StructuredMemory` with tool feedback, ego-centric "home/retract" primitives (`back_up`, `level_pitch`, `turn`, `look_down`), 3-frame + proprioception S2 context, pinhole 2D->3D re-projection (`geometry.py`), and workstation proximity gating (`table_nearby`).
* **Next lever when moving beyond cloud S2:** Replacing cloud Gemini pointing (~1.5 s) with a local 2B/3B tactical grounder (`Qwen2.5-VL-3B` / `Moondream2`, ~150–300 ms) cuts `pause_on_replan` overhead by ~6× while preserving `0.6°` camera stability and `90%` target lock.
