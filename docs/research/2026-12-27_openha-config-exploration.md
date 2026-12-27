# OpenHA-7B Config Exploration & Dual-S1 (ROCKET-3 + Motion_policy) Benchmark

**Date:** 2026-12-27  
**Machine:** `ada` (RTX 3500 Ada 12 GB, WSL2 Ubuntu 24.04)  
**Models:** `CraftJarvis/minecraft-openha-qwen2vl-7b-2509` (`Q4_K_M` + `mmproj-F16` via `llama-server :11000`), `CraftJarvis/ROCKET-3-1.5x` (`bf16` + `facebook/sam2.1-hiera-tiny`), `CraftJarvis/Minecraft-Motion_policy-2509` (`bf16`)  
**Run record:** [2026-12-27_openha_exploration_26runs_ada.json](../../runs/minecraft-s2s1/2026-12-27_openha_exploration_26runs_ada.json)  
**Harness:** `minecraft-s2s1/src/exp_openha.py`, `src/agents/dual_s1_agent.py`, `configs/openha_dual_s1.toml`

---

## 1. Root Cause of M5c `motion.txt` Failures (vs CraftJarvis Reference)

Inspecting our M5c event logs (`m5c_v1_forest_s42`, `m5c_a1..a4`) alongside CraftJarvis's reference `OpenHA` implementation (`openagents/agents/openha.py` + `system_prompt/*.txt`) revealed three structural mismatches:

1. **`no_op` & `turn` poisoning `Motion_policy-2509`:** In `m5c_v1_forest_s42`, OpenHA emitted `no_op` on **31%** of calls (77/245) and `turn ...` on ~25%. CraftJarvis's own `OpenHA.whether_certain_motion()` explicitly *excludes* `turn`, `cursor move`, and `none` from `Motion_policy`, routing them to raw `Action:` or `Grounding` instead.
2. **Unused All-in-One OpenHA modes:** `minecraft-openha-qwen2vl-7b-2509` was trained on all 5 formats (`motion`, `grounding`, `motion_coa`, `grounding_coa`, `text_action`, plus `mix`). Live probing on our `Q4_K_M` server confirmed all 6 prompts work out-of-the-box (`147–819 ms`).
3. **Missing `grounding_no_approach` & too-short target lock:** In `grounding_coa` / `mix`, OpenHA emits `Approach oak log(x,y)` on 51–62% of calls instead of `Mine`, and `ROCKET-3` does not attack in `approach` mode. CraftJarvis's `openha.py` explicitly sets `grounding_no_approach=True` to remap `Approach -> Mine/Hunt`. Furthermore, bare-hand wood chopping takes ~60 ticks; re-grounding every 16 ticks reset block-break progress mid-chop.

---

## 2. Wave 1 — Broad Mode Sweep (`forest`, `seed=42`, 800 ticks)

Instruction: `"Mine the oak log from the tree."` (100% local, zero cloud S3, zero scripted primitives).

| Config | Prompt Mode | S1 / Router | Cadence | Hz | S2 calls (ms) | VRAM | Attack % | Inventory (800 ticks) |
|---|---|---|---|---:|---:|---:|---:|---|
| `w1_01_motion_baseline_async` | `motion` | `Motion` | async 0.25s | 22.1 | 73 (193) | 7.5 GB | 7.4% | `oak_sapling: 1` (0 logs) |
| `w1_02_motion_sync_sticky` | `motion` | `Motion` (sticky no-op) | sync 4t | 13.0 | 200 (137) | 7.5 GB | 30.2% | `dirt: 4` (0 logs) |
| `w1_03_motion_coa_eager` | `motion_coa` | `Motion` + raw `Action:` | sync 4t/2t | 6.6 | 234 (353) | 7.5 GB | 55.2% | `empty` (0 logs) |
| **`w1_04_grounding_rocket3_sam2`** | **`grounding`** | **`ROCKET-3 + SAM2`** | **sync 16t** | **14.8** | **92 (182)** | **7.7 GB** | **22.4%** | **`birch_log: 2`** |
| `w1_05_grounding_coa_rocket_eager` | `grounding_coa` | `ROCKET-3` + raw | sync 16t | 12.0 | 51 (520) | 7.7 GB | 5.9% | `empty` (57% `Approach`) |
| **`w1_06_dual_mix_eager_sync`** | **`mix`** | **Dual-S1 (`ROCKET-3 + Motion` + raw)** | **sync 16t** | **12.1** | **52 (614)** | **8.6 GB** | **17.1%** | **`oak_log: 1`** |
| `w1_07_dual_grounding_motion_async` | `grounding_coa` | Dual-S1 | async 0.4s | 14.3 | 49 (671) | 8.6 GB | 6.0% | `empty` (51% `Approach`) |
| `w1_08_text_action_raw_sync` | `text_action` | raw `Action:` only | sync 2t | 6.1 | 400 (244) | 6.2 GB | 16.5% | `wheat_seeds: 1` |

**Key hardware finding:** Both S1 controllers (`ROCKET-3` + `Motion_policy` + `SAM-2.1-tiny`) fit simultaneously alongside `OpenHA-7B Q4_K_M` on `ada` at **8.6 GB / 12.0 GB VRAM** (`3.4 GB` headroom).

---

## 3. Wave 2 — `no_approach`, Visibility-Gated Lock & Dual-S1 (`forest`, `seed=42`, 800 ticks)

| Config | Mode / S1 | Hz | S2 calls (ms) | VRAM | Attack % | Controller Ticks | Inventory (800 ticks) |
|---|---|---:|---:|---:|---:|---|---|
| `w2_01_grounding_rocket_noapp_48` | `grounding` + `no_approach`, 48t lock (`ROCKET-3`) | 16.2 | 46 (166) | 7.7 GB | 27.2% | R:800 | `oak_log: 2` |
| `w2_02_grounding_rocket_visgate_80` | `grounding` + `no_approach` + `vis_gate` 80t (`ROCKET-3`) | 15.8 | 102 (150) | 7.7 GB | 39.1% | R:800 | `birch_log: 2, oak_log: 1` (**3 logs**) |
| `w2_03_dual_grounding_motion_visgate` | `grounding` + Dual-S1 (`explore_motion` jumped away) | 20.7 | 50 (123) | 8.3 GB | 0.0% | M:800 | `empty` |
| **`w2_04_dual_grounding_coa_noapp_60`** | **`grounding_coa` + `no_approach` + `vis_gate` 60t (Dual-S1)** | **19.0** | **17 (547)** | **8.6 GB** | **72.2%** | **R:788 / M:12** | **`oak_log: 5`** |
| `w2_05_dual_mix_noapp_60` | `mix` + `no_approach` + `vis_gate` 60t (Dual-S1) | 18.2 | 19 (538) | 8.6 GB | 36.2% | R:749 / M:51 | `oak_log: 2` |
| `w2_06_dual_grounding_motion_async` | `grounding` async 1.5s (Dual-S1) | 24.8 | 18 (163) | 8.3 GB | 0.0% | M:800 | `empty` |

---

## 4. Wave 3 — Multi-Task Generalization (4 Configs × 3 Tasks, 800 ticks each)

| Task (800 ticks) | `motion_baseline` (old M5c) | `grounding_rocket` (`grounding.txt`) | **`dual_grounding_coa` (Dual-S1)** | **`dual_mix_eager` (Dual-S1)** |
|---|---|---|---|---|
| **Wood (`forest` s42, W1/W2)** | `0` logs (`22.1 Hz`) | `3` logs (`15.8 Hz`) | **`5` `oak_log`** (`19.0 Hz`, 17 S2) | `2` `oak_log` (`18.2 Hz`, 19 S2) |
| **Wood (`forest` s101)** | `0` logs (`25.3 Hz`) | `1` `birch_log` (`17.1 Hz`) | **`2` `birch_log`** (`18.2 Hz`, 17 S2) | **`2` `birch_log`** (`18.4 Hz`, 20 S2) |
| **Mine Stone (`extreme_hills` s42)** | `0` cobble (`29.2 Hz`) | `0` cobble (`13.7 Hz`) | **`5` `cobblestone`** (`18.1 Hz`, 17 S2) | **`4` `cobblestone`** (`18.4 Hz`, 17 S2) |
| **Hunt Sheep (`plains` s42)** | `0` kills (`atk 0.1%`) | `0` kills (`atk 3.5%`) | `0` kills (`atk 12.9%` — highest) | `0` kills (`atk 3.1%`) |
| **Total target items (3 gathering tasks)** | **0** | **4** | **12** | **8** |

---

## 5. Conclusions & Next Steps

- **`grounding_coa` + `no_approach=True` + 60-tick visibility-gated lock + Dual-S1 (`ROCKET-3` + `Motion_policy`)** is the clear winner: **12 target items vs 0** for our previous `motion`-only baseline across 3 resource-gathering tasks, using only **17 S2 calls per 800 ticks (~0.4 Hz)** at **18–19 Hz** and **8.6 GB VRAM**.
- **Why `grounding_coa` beats plain `grounding.txt`:** Plain `grounding.txt` conservatively defaults to `Explore` (171 calls on `mine_stone`, 350 on `hunt_sheep`), whereas `grounding-coa` reliably localizes targets with `<|object_ref|>` + `(x,y)` and provides raw `Action:` fallback when no target is visible.
- **Wired into `minecraft-s2s1`:** Added `DualS1Agent` (`src/agents/dual_s1_agent.py`), multi-mode `OpenHALocalS2` (`openha_grounding_coa`, `openha_grounding`, `openha_mix`, `openha_motion`), and `configs/openha_dual_s1.toml` (47/47 unit tests passing). Next: run full 3,600-tick 3-layer Stone Age progression with `configs/openha_dual_s1.toml` on `ada`.
