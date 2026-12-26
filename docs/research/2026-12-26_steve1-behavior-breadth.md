# STEVE-1 Behavioral Breadth Experiment (Pure System 1)

**Date:** 2026-12-26
**Machine:** `ada` (WSL2 Ubuntu 24.04, RTX 3500 Ada 12 GB, 100% headless via Xvfb)
**Script:** `minecraft-s2s1/src/breadth_experiment.py` (git SHA `3c774c1`)
**Run record:** [2026-12-26_steve1_breadth_ada.json](../../runs/minecraft-s2s1/2026-12-26_steve1_breadth_ada.json)
**Labeled video (local/untracked):** `C:\minecraft-s2s1\outputs\breadth\breadth_20261226T141848Z_labeled.mp4` (39.3 MB)

## Purpose

Catalog STEVE-1's actual visuomotor behavior, phrasing sensitivity, CFG sensitivity, and failure modes across 20 isolated single-task prompts **without** System 2 VLM orchestration or custom crafting tools, so the System 2 <-> System 1 interface (skill menu, CFG scale, action masking, dwell times, and stall detection) is engineered around System 1's measured quirks rather than assumptions.

## Setup

- **Model:** `CraftJarvis/MineStudio_STEVE-1.official`, `bf16` autocast, `obs_size=(128, 128)`, `render_size=(640, 360)`.
- **Session reuse:** 1 persistent `MinecraftSim` (`seed=42`, single 25.6 s cold boot, 3.7 s model load).
- **Per-trial isolation:** 20 trials x 300 ticks (15 s each = 6,000 ticks total). Between trials: `/clear @p`, `/time set 1000`, `/weather clear`, instant health + saturation, `/kill @e[type=item]`, `/teleportbiome @a <biome> <x> ~0 <z>` to fresh coordinates spaced `(450*i, 250*i)`, 15 settle ticks, optional item seeding (`/give`) + hotbar slot 1 selection, and full STEVE-1 recurrent memory reset (`model.initial_state(condition, batch_size=1)`).
- **Telemetry:** Exact MineStudio env actions decoded via `sim.agent_action_to_env_action(action)`, player pose (`displacement_xz`, `displacement_y`, `pitch`), inventory gain/loss, and 3-second grayscale SSIM (`64x64`, sampled every 10 ticks).
- **Performance:** **39.63 Hz** mean across all 20 trials (range `33.9–46.3 Hz`), **2,349 MiB** peak `nvidia-smi` VRAM (`2,097.5 MiB` PyTorch), 0 early terminations, 5m08s total wall time including H.264 HUD rendering.

---

## Quantitative Results (All 20 Trials)

| # | Trial ID | Prompt | CFG | Biome | Gained / Lost | ATK% | USE% | FWD% | JMP% | SNK% | HB# | Cam% | dXZ (m) | dY (m) | Pitch° | SSIM3s mean/max (stalls>=0.96) |
|---:|---|---|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | `wood_chop_trees` | `"chop trees"` | 6.0 | forest | `+1 oak_log` | 95.7 | 0.0 | 5.0 | 1.0 | 0.0 | 0 | 14.3 | 4.26 | 0.0 | -71.7 | 0.137 / 0.188 (0) |
| 2 | `wood_chop_down_tree` | `"chop down a tree"` | 6.0 | forest | — | 97.0 | 0.0 | 5.0 | 0.0 | 0.0 | 0 | 3.3 | 4.07 | 0.0 | -24.9 | 0.200 / 0.323 (0) |
| 3 | `wood_gather_wood` | `"gather wood"` | 6.0 | forest | — | 92.3 | 0.0 | 2.3 | 0.0 | 0.0 | 0 | 2.3 | 0.99 | 0.0 | +10.1 | 0.222 / 0.283 (0) |
| 4 | `dirt_get_cfg6` | `"get dirt"` | 6.0 | plains | — | 20.7 | 0.0 | 3.7 | 0.7 | **47.3** | **90** | 10.0 | 0.56 | 0.0 | +40.6 | 0.305 / 0.381 (0) |
| 5 | `dirt_get_cfg35` | `"get dirt"` | **3.5** | plains | **`+4 dirt`** | 53.3 | 0.0 | **33.0** | 2.0 | 0.0 | **0** | **35.3** | **4.73** | 0.0 | +39.2 | 0.347 / 0.490 (0) |
| 6 | `dirt_collect_cfg6` | `"collect dirt"` | 6.0 | plains | — | 99.0 | 0.0 | 0.7 | 0.0 | 2.0 | 0 | 8.0 | 0.87 | -0.5 | +59.9 | 0.249 / 0.336 (0) |
| 7 | `dirt_dig_dirt_cfg6` | `"dig dirt"` | 6.0 | plains | `+1 dirt` | 93.0 | 0.0 | 0.0 | 0.0 | 0.0 | 4 | 4.3 | 1.26 | 0.0 | +68.8 | 0.237 / 0.296 (0) |
| 8 | `dirt_dig_hole` | `"dig a hole"` | 6.0 | plains | — | 48.3 | **10.0** | 0.0 | **49.7** | 26.7 | 12 | 12.7 | 0.40 | +1.0 | +77.9 | 0.258 / 0.398 (0) |
| 9 | `dirt_dig_down` | `"dig down"` | 6.0 | plains | `+1 dirt` | 56.3 | 0.0 | 0.0 | 0.0 | 44.3 | 1 | 8.7 | 1.20 | 0.0 | +84.3 | 0.284 / 0.361 (0) |
| 10 | `stone_mine_bare` | `"mine stone"` (bare) | 6.0 | mountains | `+1 dirt, +1 wheat_seeds` | 98.3 | 0.0 | 0.0 | 0.0 | 0.0 | 0 | 1.3 | **0.00** | 0.0 | +6.2 | 0.403 / 0.509 (0) |
| 11 | `stone_mine_pickaxe` | `"mine stone"` (+pickaxe) | 6.0 | mountains | **`+1 cobble, +7 dirt`** | 87.3 | 0.0 | 10.0 | 0.0 | 0.0 | 0 | 4.0 | 7.24 | **-4.0** | +63.0 | 0.263 / 0.389 (0) |
| 12 | `move_explore` | `"explore"` | 6.0 | forest | — | 0.0 | 0.0 | **0.0** | 0.0 | 0.3 | 0 | **99.7** | **0.00** | 0.0 | -1.2 | 0.227 / 0.337 (0) |
| 13 | `move_walk_forward` | `"walk forward"` | 6.0 | plains | — | 0.0 | 0.0 | **0.0** | 0.0 | 0.0 | 0 | **99.7** | **0.00** | 0.0 | -0.8 | 0.470 / 0.546 (0) |
| 14 | `move_look_around` | `"look around"` | 6.0 | forest | — | **100.0** | 0.0 | **0.0** | 0.0 | 0.0 | 0 | **0.0** | **0.00** | 0.0 | 0.0 | 0.458 / 0.501 (0) |
| 15 | `move_climb_up` | `"climb up"` | 6.0 | mountains | — | 0.0 | 0.0 | **73.3** | **47.3** | 4.0 | 0 | 29.7 | **40.97** | -17.0 | -12.1 | 0.355 / 0.613 (0) |
| 16 | `move_swim` | `"swim"` | 6.0 | river | — | 2.3 | 0.0 | **68.0** | 26.0 | 0.0 | 0 | 14.3 | **26.70** | -0.8 | -60.4 | 0.229 / 0.379 (0) |
| 17 | `build_dirt_tower` | `"build a dirt tower"` (32 dirt) | 6.0 | plains | — (0 placed) | 15.3 | 1.0 | 59.7 | 17.0 | 0.0 | **15** | 43.3 | 21.75 | +6.0 | -3.5 | 0.266 / 0.438 (0) |
| 18 | `build_place_dirt` | `"place dirt blocks"` (32 dirt) | 6.0 | plains | **`-3 dirt` (placed)** | 3.3 | **9.0** | 8.3 | 0.0 | **90.7** | 5 | 9.3 | 1.42 | 0.0 | +24.3 | 0.241 / 0.331 (0) |
| 19 | `other_kill_sheep` | `"kill sheep"` (+2 sheep) | 6.0 | plains | `+2 lilac, +2 pink_tulip` | 29.3 | 0.0 | **56.0** | 0.0 | 0.0 | 0 | **55.3** | **29.44** | -1.9 | +25.0 | 0.205 / 0.299 (0) |
| 20 | `other_break_flowers` | `"break flowers"` | 6.0 | flower_forest | `+1 dirt` | 21.7 | 0.0 | **83.7** | **62.7** | 0.0 | 0 | 6.0 | **29.02** | -0.8 | +31.0 | 0.285 / 0.407 (0) |

*Note: `inventory_open_count = 0` across all 20 trials (6,000 ticks). `drop` was `0.0%` on 19/20 trials (`0.3%` on Trial 5).*

---

## Key Behavioral Quirks Discovered

### 1. CFG = 6.0 Causes Severe "Over-Guidance Collapse" vs. CFG = 3.5
Comparing Trial 4 (`"get dirt"`, `cfg=6.0`) directly against Trial 5 (`"get dirt"`, `cfg=3.5`) on the same biome:
- At **`cfg=6.0`**, STEVE-1 collapsed into a pathological attractor: `hotbar_switch_count=90` (thrashing slots 2/4/5/6/7 on 30% of ticks), `sneak=47.3%`, `forward=3.7%`, `displacement_xz=0.56 m`, **0 dirt collected**.
- At **`cfg=3.5`**, hotbar thrashing vanished (`hb=0`), sneaking vanished (`0.0%`), natural VPT search/locomotion returned (`forward=33.0%`, `sprint=16.7%`, `camera_active=35.3%`, `displacement_xz=4.73 m`), and the agent collected **4 dirt**.
- The same over-guidance collapse appears across all `cfg=6.0` gathering prompts (`chop trees`, `chop down a tree`, `gather wood`, `collect dirt`, `dig dirt`, `mine stone` bare): `attack` saturates at `92–99%` while `forward` collapses to `0–5%` and `camera_active` drops to `1.3–14.3%`. STEVE-1 swings blindly in place instead of walking to the next block/tree.

### 2. Canonical Navigation Prompts (`"explore"`, `"walk forward"`, `"look around"`) Are Degenerate Attractors at CFG = 6.0
- **`"explore"`** (Trial 12): `forward=0.0%`, `displacement_xz=0.00 m`, `camera_active=99.7%` (`yaw_delta_abs_mean=2.024°/tick`). The agent stood rooted in place spinning its camera horizontally.
- **`"walk forward"`** (Trial 13): `forward=0.0%`, `displacement_xz=0.00 m`, `camera_active=99.7%` (`yaw_delta_abs_mean=0.696°/tick`). Zero forward keypresses in 15 seconds.
- **`"look around"`** (Trial 14): **`attack=100.0%`, `camera_active=0.0%`, `displacement_xz=0.00 m`**. The exact opposite of its English meaning — completely froze the camera and punched empty air for 300 ticks.
- **What actually moves the agent:** Concrete gameplay-verb prompts grounded in YouTube Minecraft footage produce strong locomotion:
  - `"climb up"`: `forward=73.3%`, `jump=47.3%`, `sprint=42.3%`, `attack=0.0%`, **`dXZ=40.97 m`**.
  - `"swim"`: `forward=68.0%`, `sprint=85.3%`, `jump=26.0%`, `pitch=-60.4°` (`steep_up=81.0%`), **`dXZ=26.70 m`**.
  - `"kill sheep"`: `forward=56.0%`, `sprint=54.7%`, `camera_active=55.3%`, **`dXZ=29.44 m`**.
  - `"break flowers"`: `forward=83.7%`, `jump=62.7%`, `right=60.3%`, **`dXZ=29.02 m`**.

### 3. Visual SSIM (`>= 0.96`) Completely Misses STEVE-1's Real Stalls
Across all 20 trials — including **4 trials with literally `0.00 m` displacement** (Trials 10, 12, 13, 14) — `stall_count_ge_096` was **0 on every single trial**:
- Trial 14 (`"look around"`): frozen camera (`0.0%`), zero movement (`0.00 m`), `attack=100%` -> `ssim_3s` was only **`0.458 mean / 0.501 max`** because the first-person arm-swing animation and swaying foliage drop 64x64 grayscale SSIM below 0.51.
- Trial 12 (`"explore"`): spinning in place (`0.00 m`) -> `ssim_3s` was **`0.227 mean / 0.337 max`**.
- **Conclusion:** A pure `SSIM >= 0.96` watchdog only catches total engine freezes or staring motionless at a solid wall; it is blind to STEVE-1's actual failure modes (air-punching in place, spinning in place, hotbar thrashing).

### 4. Hotbar Thrashing Breaks System 2 Equipment & Building
- When seeded with 32 dirt in slot 1, `"build a dirt tower"` (Trial 17) fired `hotbar_switch_count=15` (switching to empty slots 2 and 3), wandered `21.75 m` (`forward=59.7%`), and placed **0 blocks** (`use=1.0%`).
- By contrast, `"place dirt blocks"` (Trial 18) triggered `sneak=90.7%`, `use=9.0%`, and **successfully placed 3 dirt blocks** (`inv_lost={'dirt': 3}`), though it still hit `hb=5`.
- `"dig a hole"` (Trial 8) mixed `jump=49.7%`, `use=10.0%`, `sneak=26.7%`, and `hb=12`, gaining 0 dirt.

### 5. Held-Tool Conditioning Works Strongly (`mine stone` Bare vs. Wooden Pickaxe)
- Bare hand (Trial 10): stood motionless (`dXZ=0.00 m`, `pitch=+6.2°`, `attack=98.3%`), got `1 dirt, 1 wheat_seeds` (0 cobblestone).
- With `wooden_pickaxe` equipped in slot 1 (Trial 11): immediately pitched down (`+63.0°`, `steep_down=98.0%`), moved `7.24 m`, dug `4.0 m` down into stone (`hb=0`), and harvested **`1 cobblestone + 7 dirt`**. Visual tool-in-hand cues strongly unlock STEVE-1's mining prior.

### 6. Zero Inventory UI Competence
Across 6,000 ticks, `inventory_open_count = 0` everywhere. Confirming the architecture: deterministic System 2 crafting/equip tools are mandatory, never optional.

---

## Prioritized System 2 <-> System 1 Wiring Recommendations

| Priority | Change | Rationale (Backed by Data) |
|---|---|---|
| **P0** | **Lower default `cfg_lambda` from `6.0` to `3.5–4.0` (or per-skill CFG)** | `"get dirt"` jumped from `0 dirt, hb=90, fwd=3.7%` at `cfg=6.0` to `4 dirt, hb=0, fwd=33.0%` at `cfg=3.5`. Run a targeted CFG sweep (`2.5, 3.5, 4.5, 6.0`) on `chop trees` and `explore` in M3. |
| **P0** | **Prune broken prompts & replace navigation primitives in `configs/default.toml`** | **Drop:** `"walk forward"` (`0% fwd`), `"look around"` (`100% atk, 0% cam`), `"dig a hole"` (`use=10%, jmp=50%, 0 dirt`), `"build a dirt tower"` (`0 placed`), `"gather wood"` / `"chop down a tree"` (strictly worse than `"chop trees"`). **Keep:** `"chop trees"`, `"get dirt"` (at `cfg=3.5`), `"dig down"`, `"mine stone"` (only after equipping pickaxe), `"place dirt blocks"`, `"climb up"`, `"swim"`, `"kill sheep"`. Use `"climb up"` (or a deterministic walk/turn macro / lower-CFG `"explore"`) for overland navigation. |
| **P0** | **Replace pure SSIM watchdog with a Multi-Signal Stall Detector** | `SSIM >= 0.96` had 0% recall on 4 completely stationary trials (`dXZ=0.00 m`, `ssim_max=0.34–0.55`). Trigger immediate System 2 replan when ANY of: (a) `displacement_xz < 1.0 m` AND `inv_delta == 0` over 4 s, (b) `attack > 85%` AND `inv_delta == 0` over 4 s (air-punching), or (c) `hotbar_switch_count >= 10` in 3 s (hotbar thrashing). |
| **P1** | **Add Skill-Scoped Action Masking in the S1 Wrapper** | Always mask `inventory = 0` and `drop = 0`. When System 2 equips a tool/block (`mine stone`, `place dirt blocks`) or empty hand (`chop trees`, `get dirt`), mask `hotbar.1..9 = 0` so STEVE-1 cannot un-equip it. During gathering skills (`chop trees`, `get dirt`, `dig down`, `mine stone`), mask `use = 0` to eliminate accidental block placement. |
| **P1** | **Enforce Tool-Before-Skill Preconditions in System 2** | Only allow `"mine stone"` after `equip:wooden_pickaxe` (or better); only allow `"place dirt blocks"` after `equip:dirt`. Bare-hand `"mine stone"` yields 0 stone and stalls. |
| **P2** | **Skill-Specific Dwell Times & Visual-Clip Conditioning** | Use short dwell (`3–4 s`) on movement skills (`climb up`, `swim`) and longer dwell (`6–10 s`) on gathering (`chop trees`, `get dirt`, `mine stone`) once positioned near targets. For high-failure prompts (`walk forward`, `build a dirt tower`), evaluate **visual MineCLIP embeddings** (16-frame reference clips) instead of text prompts in M3. |
