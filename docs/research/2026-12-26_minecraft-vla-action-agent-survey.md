# Minecraft VLA Action-Agent Survey: HiSTEVE 1.0, CraftJarvis VLAs & Robotics-Aligned Replacement Plan

**Date:** 2026-12-26
**Context:** Post-M2 / STEVE-1 breadth sweep ([2026-12-26_steve1-behavior-breadth.md](2026-12-26_steve1-behavior-breadth.md)). STEVE-1 validated the MineStudio + async Gemini System 2 harness (`32–40 Hz`, `2.3 GB` VRAM on `ada`), but proved to be the primary behavioral bottleneck (over-guidance collapse at `cfg=6.0`, zero spatial targeting, broken navigation prompts, hotbar thrashing, zero GUI competence).
**Goal:** Survey HiSTEVE 1.0 and open-weights Minecraft VLA/VLM action agents, compare them against STEVE-1 and our measured results, and plan a replacement System 1 + harness architecture that transfers cleanly to physical sim (MuJoCo / Isaac Lab) and real-world robotics ([ag-greenhouse-capstone](../../projects/ag-greenhouse-capstone/README.md)).

---

## 1. Deep Dive: HiSTEVE 1.0

**Paper:** *HiSTEVE 1.0: Harnessing Human-Interface VLA Agents for Open-World Games* (HKU, ZJU, Fudan; `arXiv:2610.31162`)
**Repo:** [Andytonglove/HiSTEVE-1.0](https://github.com/Andytonglove/HiSTEVE-1.0) (Apache/MIT-style Python harness, stdlib-only core, MineStudio adapter)

### What HiSTEVE 1.0 Actually Is
HiSTEVE is a **three-layer hierarchical harness** paired with a **single unified vision-only VLA controller**:
1. **Capability-aware VLM Planner + Visual Verifier (`src/histeve/planner.py`, `subtasks.json`):**
   - Parameterized subtask contracts (`observe_scene`, `explore_for`, `approach_target`, `acquire_resource`, `collect_drop`, etc.) with explicit `parameter_schema`, `progress_signals`, `failure_signatures`, `default_budget_steps`, and `completion_criterion`.
   - Separates *planning* from *visual outcome verification* (the VLM inspects before/after frames and witnessed inventory deltas rather than assuming a subtask succeeded).
2. **Structured Episodic & Landmark Memory (`src/histeve/memory.py`, `state.py`):**
   - Tracks working state, execution records, successful subtask sequences, and visual landmark frames so recovery loops don't lose spatial context.
3. **Policy-Coupled Task Completion State Detector (`interfaces.py`):**
   - `predict(history, current, instruction, policy_context) -> float` conditions on the VLA's internal context to signal candidate subtask completion and return control to the harness (decoupling *when to hand off* from *whether the outcome succeeded*).
4. **Unified VLA Controller (paper-only weights):**
   - Trained with world-knowledge injection + imitation learning + environment-feedback RL.
   - Uses **regime-specific RMSNorm branches** and **separate mouse-movement token embeddings** to stop GUI cursor clicks from interfering with 3D camera control.
   - **Reported benchmarks:** **85.0%** macro pass@1 on MineStudio Bench (vs. ~65.0% for OpenHA Text/CoA), **37.4%** on OpenHA, full native iron-pickaxe runs from scratch.

### Critical Catch for Direct Adoption
**`Andytonglove/HiSTEVE-1.0` does NOT release the trained VLA or State Detector weights.** The repository explicitly ships only the harness, subtask definitions, memory, LongBench fixtures, and adapter interfaces (`visual_query`, `action_model`, `detector_model`, `make_environment`). You must plug in your own VLA and detector backends.

### What to Steal from HiSTEVE (High Robotics Transfer) vs. Skip
- **Adopt:** Subtask contracts (`progress_signals`, `failure_signatures`, `completion_criterion`, step budgets), state-dependent handoff (detector/progress trigger -> VLM visual verification), and structured working/landmark memory. These directly solve the exact failure modes we logged in our STEVE-1 breadth sweep and transfer **1:1** to physical robot task-and-motion orchestration.
- **Skip:** Regime-specific RMSNorm / native mouse-cursor GUI clicking. Physical robots do not navigate 2D inventory menus; keeping deterministic `tools.py` for crafting/equipping is the right robotics analog (tool-changer / gripper-mode / PLC macros).

---

## 2. Survey of Open-Weights Minecraft Action Agents

All checkpoints below were verified live on [Hugging Face (`CraftJarvis`)](https://huggingface.co/CraftJarvis) with exact weight sizes, and evaluated against our hardware (`ada`: RTX 3500 Ada **12 GB**; `office`: RTX 5070 Ti **16 GB**; `cloud_gpu`: 24–40 GB).

| Agent / Model | HF Checkpoint (Exact Size) | Architecture & Conditioning | Speed / Local VRAM (`ada` 12 GB fit?) | GUI / Crafting | Robotics VLA Similarity |
|---|---|---|---|---|---|
| **STEVE-1** *(current baseline)* | `CraftJarvis/MineStudio_STEVE-1.official` (**1.53 GB**) | VPT (IMPALA CNN + Transformer-XL) + MineCLIP latent + CFG | **35–40 Hz**, **2.3 GB** VRAM (**Fits easily**) | None (`0` opens / 6k ticks) | **Low** — text-only latent goal, no spatial pointing, CFG attractors |
| **ROCKET-1** | `CraftJarvis/MineStudio_ROCKET-1.12w_EMA` (**0.71 GB**) + SAM-2 | Compact visuomotor policy conditioned on **interaction type + SAM-2 object mask** (visual-temporal context) | **~20 Hz**, **~4–6 GB** VRAM w/ SAM-2-tiny/small (**Fits `ada` 12 GB**) | None (keep `tools.py`) | **High (Dual-System S1)** — mirrors VLM-points -> SAM-2 mask -> fast visuomotor policy |
| **ROCKET-3** | `CraftJarvis/ROCKET-3-1.5x` (**0.70 GB**) | Cross-view goal-aligned visuomotor policy trained w/ scalable multi-task RL; emits **action logits + value, visibility, and target-location heads** | **~20 Hz**, **~3–5 GB** VRAM (**Fits `ada` 12 GB**) | None (keep `tools.py`) | **Very High (Dual-System S1)** — spatial goal + built-in value/visibility head (acts like HiSTEVE's policy-coupled state detector!) |
| **JARVIS-VLA** | `CraftJarvis/JarvisVLA-Qwen2-VL-7B` (**15.44 GB** bf16) | End-to-end **Qwen2-VL-7B** post-trained via ActVLP to emit keyboard/mouse tokens directly from pixels + text | **~2–5 Hz** (AR 7B); **18–24 GB** bf16 (OOM on `ada`), **~6–8 GB** in 4-bit AWQ/BnB (**Tight on `ada`**, OK on `office` 16 GB or cloud vLLM) | **Yes** (native GUI + 1,000+ tasks) | **Very High (Monolithic VLA)** — direct analog to OpenVLA / Pi0.5 / GR00T N1.7 |
| **OpenHA / CrossAgent** | `CraftJarvis/minecraft-openha-qwen2vl-7b-2509` (**15.44 GB** bf16) + `Minecraft-Motion_policy-2509` (**0.86 GB**) | Qwen2-VL-7B with **Chain-of-Action (CoA)** (text / point / motion thoughts before actions); CrossAgent adds GRPO RL switching between motion primitives and low-level control | **~2–5 Hz** for 7B (`~6–8 GB` 4-bit); Motion policy alone is **0.86 GB** (~20+ Hz) | **Yes** (~65% pass@1 MineStudio Bench) | **Very High (CoA VLA)** — mirrors CoT/affordance-before-action robotics VLAs (e.g., Embodied CoT, Gemini Robotics) |
| **HiSTEVE 1.0** | **Harness only** (`Andytonglove/HiSTEVE-1.0`); VLA & detector weights **not released** | 3-layer harness (VLM planner + verifier + memory + state detector) + unified VLA | Harness = CPU only; depends on plugged-in VLA | Harness supports both native & tool-backed | **Highest (Harness Layer)** — best open reference for long-horizon VLA orchestration |

---

## 3. Mapping Our STEVE-1 Failures to Next-Gen Agents & Physical Robotics

| Failure Observed in STEVE-1 Breadth Sweep | Root Cause | Solved By (Minecraft) | Direct Physical Robotics Equivalent |
|---|---|---|---|
| **Blind air-punching (`attack=92–99%`, `fwd=0–5%`)** | Text-only MineCLIP conditioning lacks spatial target grounding; `cfg=6.0` collapses search prior | **ROCKET-1 / ROCKET-3** (explicit target mask / cross-view goal) or **OpenHA PointHA/CrossAgent** | "Pick tomato" without 2D/3D affordance or mask -> arm grasps empty air; solved by VLM pointing + SAM-2 / wrist-cam servoing |
| **Broken navigation (`explore`, `walk forward`, `look around` = `0.00 m`)** | VPT + MineCLIP has no geometric/motion primitive vocabulary | **ROCKET-1/3** (target-directed approach) or **OpenHA MotionHA** (`Minecraft-Motion_policy-2509`) | Mobile-base / arm-approach primitives decoupled from fine contact manipulation |
| **SSIM `>= 0.96` missed 4/4 stationary stalls** | Arm-swing / foliage motion keeps SSIM `< 0.51` even at `dXZ = 0.00 m` | **HiSTEVE state detector + multi-signal watchdog** (pose delta + action entropy + ROCKET-3 value/visibility head) | Optical-flow/SSIM fails with moving leaves or gripper vibration; real robots use joint/EE pose delta + force/torque + learned progress/value head |
| **Hotbar thrashing broke equipping/building** | Unconstrained action space fights System 2 tool choices | **Action masking** (`hotbar`, `drop`, `inventory`) + deterministic `tools.py` | Mode/tool-changer lockouts (don't let S1 toggle gripper power or tool-changer mid-grasp) |
| **Zero GUI / crafting competence** | VPT prior rarely completes multi-step crafting cleanly | **Keep deterministic `tools.py`** (or 7B OpenHA if testing end-to-end GUI) | Keep deterministic PLC/tool macros; don't waste VLA capacity on non-physical UI |

---

## 4. Keep vs. Diverge: Designing for Downstream Sim & Real-World Transfer

### Keep Aligned with Physical Robotics
1. **Dual-System Async Split (System 2 VLM @ 0.2–0.5 Hz + System 1 Visuomotor Policy @ 20 Hz):** Mirrors Figure Helix, GR00T N1, and Gemini Robotics — and lets us keep a strong cloud VLM (Gemini) at 0 GB local VRAM while running fast local S1 on `ada` (12 GB) or `office` (16 GB).
2. **Visual-Spatial Grounding Interface (`VLM -> (x, y) point / bbox -> SAM-2 mask -> S1 policy`):** This is the single highest-value robotics upgrade over STEVE-1. Gemini Flash/Flash-Lite natively supports 2D pointing/bounding boxes; passing that point into SAM-2 to condition ROCKET-1/3 is **architecturally identical** to a greenhouse VLM pointing at a ripe tomato stem -> SAM-2 tracking mask -> Pi0/ACT/SmolVLA picking policy.
3. **HiSTEVE-Style Capability-Aware Harness:** Parameterized subtask contracts, explicit progress/failure signals, visual outcome verification, structured memory, and a policy-coupled completion/stall signal (multi-signal telemetry + ROCKET-3 value/visibility head).
4. **Action Masking & Precondition Gating:** Enforce tool/state preconditions before invoking S1 skills, matching robot safety/mode interlocks.

### Intentionally Diverge Where Minecraft ≠ Robotics
1. **Keep deterministic `tools.py` for crafting/inventory/equipping:** Do **not** spend weeks getting a 7B VLA to click 2D Minecraft inventory slots with a mouse cursor. Real manipulators don't have a 2D crafting grid.
2. **Do not over-optimize MineCLIP/CFG or STEVE-1 phrasing:** Treat STEVE-1 as our baseline benchmark only; invest engineering time in the spatial-grounding interface and HiSTEVE harness instead.
3. **Action-space abstraction:** Keep the harness interface (`reset`, `set_goal`, `act`, `policy_context`, `verify`) cleanly separated from MineStudio's keyboard/mouse `NativeAction` so the exact same harness can later wrap a MuJoCo / Isaac Lab / LeRobot `EnvAdapter`.

---

## 5. Recommended Replacement Plan (Two-Track Progression)

### Primary Recommendation (Track A — Best Robotics Fit & Runs Locally on `ada` 12 GB):
**Gemini System 2 (Planner + 2D Pointer + Visual Verifier) + HiSTEVE-Style Harness + SAM-2 + ROCKET-1 (or ROCKET-3) System 1**
- **Why first:** Directly replaces STEVE-1's weakest link (text-only latent conditioning) with **visual-spatial grounding** (`point -> mask -> 20 Hz policy`), fits comfortably inside `ada`'s 12 GB VRAM (`~4–6 GB` total), stays inside MineStudio (reusing our headless Xvfb pipeline), and mirrors real-world VLM+SAM2+VLA robotics pipelines.
- **Concrete phases:**
  1. **Phase 1 — Swappable S1 & Harness Refactor (`minecraft-s2s1`):** Extract a clean HiSTEVE-inspired `ActionAgent` + `SubtaskContract` + `StateDetector` interface (multi-signal pose/inventory/action-entropy detector + visual VLM verification + structured memory), keeping STEVE-1 as `backend = "steve1"` for apples-to-apples comparison.
  2. **Phase 2 — ROCKET-1 + SAM-2 Backend (`backend = "rocket1"`):** Wire `CraftJarvis/MineStudio_ROCKET-1.12w_EMA` (0.71 GB) + `sam2-hiera-tiny` (~0.15 GB) in MineStudio; upgrade `system2.py` (Gemini) to emit structured `{skill, target_point_xy, interaction_type}` instead of plain text strings. Re-run the same 20-trial breadth benchmark + a multi-step survival task to measure the delta vs. STEVE-1.
  3. **Phase 3 — ROCKET-3 Value/Visibility Handoff (`backend = "rocket3"`):** Test `CraftJarvis/ROCKET-3-1.5x` (0.70 GB) and wire its built-in **visibility + value + target-location** heads directly into the HiSTEVE-style `StateDetector` — giving us a true policy-coupled completion/stall detector without training one from scratch.

### Optional Track B (End-to-End 7B VLA Comparison — `office` 16 GB or `cloud_gpu` 24 GB):
**4-bit Quantized `OpenHA` (`minecraft-openha-qwen2vl-7b-2509`) or `JarvisVLA-Qwen2-VL-7B`**
- **When to run:** Once Track A is working, if we want to benchmark a **monolithic autoregressive 7B VLA** (analogous to OpenVLA / Pi0.5) against the **dual-system VLM + SAM-2 + ROCKET** architecture on latency (2–5 Hz vs. 20 Hz), failure recovery, and long-horizon success.
- **Hardware note:** Best run on `office` (RTX 5070 Ti 16 GB, 4-bit AWQ/BnB via `vLLM`) or a rented 24 GB GPU, not `ada` 12 GB, so we don't bottleneck on 7B KV-cache VRAM.
