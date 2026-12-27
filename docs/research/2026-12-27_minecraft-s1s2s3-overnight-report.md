# Overnight Research Report: Hierarchical S1 / S2 / S3 Control in `minecraft-s2s1`

**Date:** 2026-12-27  
**Target Machine:** `ada` (WSL2 Ubuntu 24.04, RTX 3500 Ada 12 GB), steered from `brick`  
**Repo & Final Commit:** `juliandevv/minecraft-s2s1` @ `486de54` (45/45 unit tests passing)  
**Run Records:** 30+ controlled JSONs in `runs/minecraft-s2s1/` (`2026-12-26_w2_*`, `w4_*`, `w4b_*`, `w4c_*`, `2026-12-27_w5b_*`, `w5c_*`, `w5d_*`)

---

## 1. Problem Statement

Prior to this session:
- **2-Layer (`configs/rocket3.toml`, `44115d6`)** achieved `stone_pickaxe` once (`24.26 Hz`), but froze S1 for **38.0% of all ticks** (`1,367 / 3,600`) waiting on ~1.56 s cloud S2 replans and consumed `84k–133k` cloud tokens per episode.
- **Initial 3-Layer (`configs/rocket3_3layer.toml`, `e02d10b`)** failed before `wooden_pickaxe`: loop rate halved to `12.89 Hz` (`sim_step` p95 `90.7 ms`), local `Qwen3-VL-4B` latency ballooned to `1,352 ms`, `needs_s3` over-escalated on **93%** of calls, `point_2d` collapsed to `[500, 500]` on **55%** of calls, and the agent wandered `315 m`.

## 2. Key Architectural & Algorithmic Interventions

1. **Contention-Free Ultra-Compact Local S2 (`06387aa`):**
   - Benchmarked `Qwen3-VL-2B` (schema collapse), `Qwen2.5-VL-3B` (raw pixel coords, no faster), and `Qwen3-VL-4B` on `ada`. Found **91% of 4B latency (`~580 / 634 ms`) was output token decode**, while KV-cached image prefill was only `~50 ms`.
   - Pinned `llama-server` to `-t 4 --threads-batch 4 -c 2048`, reduced `frame_max_dim = 384`, and compacted `LocalTacticalS2` JSON output from ~56 to ~24 tokens (`{"s","t","p","e"}`, dropping `thought`), cutting local S2 latency to **`274–437 ms`** and restoring **`22–50 Hz`** S1 execution (`5.65–5.73 GB` peak VRAM).
2. **Short-Term Control Upgrades (`4abf2e4`, `a2e4075`, `abbf1ff`, `ffd60cb`):**
   - **RTC-inspired continuous execution (`soft_replan_no_pause = true` + `replan_gen` guard):** Only pauses S1 on hard triggers (`init`, `visibility_lost`, `pose_stall`, `s3_directive_update`, `hazard`), cutting pause overhead from `38.0%` → **`4.0%`** avg.
   - **Native `640×360` SAM-2 masking + stationary/parallax 3D re-projection guard + `cam_ema_alpha = 0.20`.**
   - **Locomotion-only `pose_stall` + subsumption `StallUnstickReflex` (`jump_forward` → `back_up` → `turn_right`):** Fixed false mid-chop interrupts (`T1c` pauses dropped `11.8×`: `28.2% → 2.4%`) and eliminated terrain stall loops.
   - **Closed-loop `+82°` `dig_down` excavation primitive** (with step-in pulses & 2-zero-gain auto-relocate) + **`staircase_out` pit-escape primitive** (`486de54`).
3. **Long-Term Control Upgrades (`d90c620`, `8abea76`, `e1ad183`):**
   - Fixed 3-layer S3↔S2 sync bugs (initial S3 directive wake, `goal_complete` early termination, duplicate-batch guard).
   - Added explicit `PlanState` + DEPS failure reflection + auto-expiring `exhausted_zones` (`threshold=4`, `clear_dist=12 m`) + true 3D target landmark estimation (`estimate_target_world_xyz`).
   - Raised S3 `fallback_commands` cap `6 → 8` with `check_raw_material_wake()`, idempotent single-instance tools/stations (**0 duplicate crafts** in Wave 5), S3→S2 action-verb alignment, and Local S2 visual override against `explore_for` latching.

## 3. Summary of Experimental Results

### Multi-Seed Head-to-Head (L1 Stone Pickaxe, `forest`, `3,600`t, Seeds `42, 101, 202`)

| Cohort | `stone_pickaxe` (`goal_done`) | Mean Hz | Paused % | S2 Latency (ms) | Cloud Tokens (Calls) |
|---|:---:|---:|---:|---:|---:|
| Orig 2-Layer Baseline (`44115d6`, s42) | 1/1 | 24.26 | 38.0% | 1,561 | 83,956 (23) |
| Batch 4A 2-Layer Upgraded (`8abea76`, 3 seeds) | 0/3 | 18.87 | 6.2% | 1,348 | 124,567 (32.7) |
| Batch 4A 3-Layer Compact (`8abea76`, 3 seeds) | 0/3 | 19.72 | 7.0% | 427 | 20,508 (9.7) |
| **Wave 5B Final 3-Layer (`e1ad183`, 3 seeds)** | **2/3 (`3/3` cobble)** | **31.69** | **3.7%** | **359** | **20,204 (9.7)** |

### 3-Factor Causal Ablation & Cross-Biome Generalization (`3,600`t, 3-Layer)

| Run | Result | `goal_done` | Ticks | Mean Hz | Paused % | Local S2 (ms) | Cloud Tokens |
|---|---|:---:|---:|---:|---:|---:|---:|
| Full 3L (`forest` s42) | `stone_pickaxe` | **YES** | 3,301 | **49.82** | 2.4% | **274** | 14,144 |
| Full 3L (`forest` s101) | `stone_pickaxe` + `iron_ore: 2` | **YES** | 3,548 | 21.95 | 3.0% | 437 | 29,835 |
| Ablation A (`--no-dig-down`, s42) | `wooden_pickaxe` + 66× `look_down` (0 cobble) | No | 3,600 | 31.84 | 2.0% | 285 | 19,141 |
| Ablation B (`-StallReflex`, s101) | `birch_log: 1` (15 `pose_stall`s) | No | 3,600 | 19.41 | 6.3% | 450 | 14,098 |
| Ablation C (`-RTC SyncPause`, s42) | `stone_pickaxe` (4.7× more paused) | **YES** | 1,162 | 34.73 | 11.2% | 300 | 17,601 |
| Gen-G2 (`extreme_hills` s101) | **`stone_pickaxe` speed record (42.9 s)** | **YES** | **1,107** | 25.77 | 3.9% | 400 | **14,156** |
| Gen-G1 (`taiga` s42) | `wooden_pickaxe` + `cobblestone` (cave death) | No | 3,600 | 33.95 | 6.0% | 330 | 16,187 |
| Gen-G3 (`savanna` s42) | `dirt: 16, oak_log: 1` (sparse trees) | No | 3,600 | 23.86 | 0.6% | 486 | 9,764 |

### Extended & Cross-Domain Highlights
- **L2 Full Stone Age Kit (`L2-s42`, `ffd60cb`):** Completed `wooden_pickaxe` (t=729) → `mutton: 2` (t=1250) → `stone_pickaxe` (t=1723) → `furnace` (t=2056) → `stone_sword` (t=2444) + `coal: 2` at **`40.26 Hz`**, `314 ms` local S2.
- **L2 Stone Age Kit (`L2-s101`, `e1ad183`):** `goal_completed=True` at `t=2,701` (`stone_pickaxe` + `furnace` + `10 cobble`, 0 duplicate crafts).
- **L3 Cross-Domain (`L3-s42`):** Completed Phase 1 & 2 (`wooden_pickaxe`, `wooden_sword`, `furnace`, `stone_pickaxe`) by `t=2,073–2,465` (`28–34 Hz`); exposed vertical-shaft exit limitation (`pillar_up` blocked by ROCKET-3 `USE%=0%`).
- **T3d Moving-Target Hunt (`plains`):** `7` `hunt_target` / `0` `approach_target` → live moving-mob kill (`beef: 1` at `t=495`, `22.24 Hz`, `2.2%` paused, `3,021` cloud tokens).

## 4. Open Engineering Boundaries & Robotics Transfer
1. **Reversible excavation / block placement:** Vertical `+82°` shafts trap the agent when transitioning back to surface tasks; diagonal stair-descent or deterministic `pillar_up` (or non-collapsed S1 `use` policy) is required.
2. **Damage/cave-fall reflex:** Add an immediate retreat reflex on first health drop and cap `dig_down` depth (`Δy <= 5`).
3. **Ready for MuJoCo / Isaac Lab port:** The decoupled 3-layer `src/harness/` (`S3 PlanState + DEPS` @ ~0.05 Hz, `Local S2 4B` @ ~3 Hz / 4.2 GB VRAM, `S1` @ 30 Hz + subsumption stall reflexes) transfers directly to the winter greenhouse manipulator capstone.
