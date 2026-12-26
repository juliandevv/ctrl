# Minecraft System 2 + System 1 Prototype: Architecture & Setup Guide

**Date archived:** 2026-12-26
**Source:** Google Drive doc `Minecraft System 2 + System 1 Prototype: Architecture & Setup Guide`
**Active project:** [projects/minecraft-s2s1.md](../../projects/minecraft-s2s1.md) (standalone repo `juliandevv/minecraft-s2s1`)

---

**Goal:** Stand up a lightweight, zero-hardware proof-of-concept of a hierarchical
robotics control loop — pairing a slow cloud Frontier VLM (System 2) with a fast 20 Hz
local visuomotor policy (System 1) — to test orchestration, prompt grounding, and
failure recovery before investing in physical robot hardware.

**Target Hardware:** Laptop with NVIDIA RTX 3500 Ada (12 GB VRAM), 16+ GB System RAM,
Linux environment (native Ubuntu, WSL2 with CUDA passthrough, or Docker).

## 1. Architecture Overview (Async 4-Layer Stack)

The core design rule is to keep the frontier VLM completely out of the 20 Hz motor loop.
System 1 runs continuously in a dedicated loop using the latest cached goal embedding,
while System 2 polls screenshots asynchronously every 3–5 seconds (or on stall
detection) to update the sub-goal.

| Layer | Cadence | Recommended Stack | Role |
|---|---|---|---|
| System 2 (Orchestrator) | ~0.2–0.5 Hz (every 3–5 s) | Cloud Vision API (e.g., [Gemini Flash / Flash-Lite](https://aistudio.google.com/docs/models)) | High-level planning, progress tracking, error recovery, and issuing sub-goal prompts. Zero local VRAM. |
| Harness & Skill Glue | Event-driven + Async | Python `asyncio` / threading + JSON schema | Bridges System 2 and System 1: enforces a menu of reliable prompts, maintains rolling memory, runs stall watchdogs, and handles deterministic commands/UI actions. |
| System 1 (Motor Policy) | 20 Hz (50 ms/tick) | [STEVE-1](https://github.com/Shalev-Lifshitz/STEVE-1) (VPT + MineCLIP + CVAE) loaded via [MineStudio](https://github.com/CraftJarvis/MineStudio) | Converts RGB frames + cached MineCLIP goal embedding into continuous mouse deltas and key presses using classifier-free guidance (`lambda = 5` to `7`). |
| Environment Bridge | 20 Hz | [MineStudio](https://craftjarvis.github.io/MineStudio/) (`MinecraftSim` + OpenJDK 8) | Wraps Minecraft Java in a clean Python gym loop with RGB frame capture, action stepping, episode resets, and custom callbacks. |

## 2. Compute & VRAM Budget (NVIDIA RTX 3500 Ada — 12 GB)

Because System 2 is offloaded to a cloud API, the entire local stack fits comfortably
within 12 GB of VRAM with headroom for the OS and display server.

| Component | Est. VRAM | Est. CPU / RAM | Optimization Notes |
|---|---|---|---|
| STEVE-1 (VPT + MineCLIP + CVAE) | ~4.0–5.5 GB | 2–4 cores / 2 GB RAM | Run under `torch.inference_mode()` with fp16/bf16 autocast on Ada Lovelace tensor cores. |
| Minecraft Java / MineStudio | ~1.0–2.0 GB | 4 cores / 4–6 GB RAM | Use VirtualGL (`MINESTUDIO_GPU_RENDER=1`) on Linux to offload rendering from CPU. |
| Frontier VLM (Cloud API) | 0 GB local | Negligible | ~\$0.01–\$0.05 per 5-minute test run when polling downscaled frames every 4 seconds. |
| **Total Local Footprint** | **~5.5–7.5 GB** | **6–8 cores / 6–8 GB RAM** | Leaves ~4.5–6.5 GB VRAM headroom on the 3500 Ada (12 GB) for desktop compositor and stability. |

**Laptop-Specific Tuning Tips (RTX 3500 Ada):**
- Keep `obs_size=(224, 224)` (or `(128, 128)` to match VPT's native input) and cap
  `render_size=(640, 360)` in `MinecraftSim` to avoid unnecessary GPU memory overhead.
- Only recompute the MineCLIP + CVAE goal embedding when System 2 actually changes the
  text prompt — do not run the text prior on every 20 Hz tick.
- Watch thermal throttling on a laptop chassis during extended rollouts; capping the
  simulator loop cleanly at 20 Hz instead of running uncapped prevents wasted GPU heat.
- **OS Note:** MineStudio and MineRL are Linux-first. If your laptop is running Windows,
  use native Ubuntu dual-boot, WSL2 with NVIDIA CUDA passthrough, or the official
  [MineStudio](https://github.com/CraftJarvis/MineStudio) Docker container (`--gpus all`).

## 3. Environment Setup Checklist

1. **Create the Conda environment with Python 3.10 and OpenJDK 8:**
   ```bash
   conda create -n minestudio python=3.10 -y
   conda activate minestudio
   conda install --channel=conda-forge openjdk=8 -y
   ```
2. **Install PyTorch (CUDA 12.x for Ada Lovelace) and MineStudio:**
   ```bash
   pip install torch torchvision --index-url https://download.pytorch.org/whl/cu124
   pip install MineStudio
   # Or install latest from source:
   # pip install git+https://github.com/CraftJarvis/MineStudio.git
   ```
3. **Configure headless/GPU rendering (Linux):**
   - **Recommended (NVIDIA GPU):** Install VirtualGL so Minecraft renders on the 3500
     Ada instead of pegging the CPU.
   - **Fallback (CPU rendering):** Install `xvfb` if running headless without VirtualGL.
4. **Verify the simulator installation:**
   ```bash
   # With VirtualGL (recommended on RTX 3500 Ada):
   MINESTUDIO_GPU_RENDER=1 python -m minestudio.simulator.entry

   # Or fallback with Xvfb:
   python -m minestudio.simulator.entry
   ```
5. **Install the Vision API SDK for System 2:**
   ```bash
   pip install google-genai pillow
   export GEMINI_API_KEY="your_api_key_here"
   ```

## 4. Harness & Orchestration Design

### A. Constrained Skill Menu
STEVE-1 performs best on broad, ~10-second (~200-tick) behavioral primitives rather than
block-exact spatial instructions. Constrain System 2 to select from a vetted prompt list:
- Resource gathering: `"chop trees"`, `"collect dirt"`, `"mine stone"`, `"gather wood"`
- Movement & exploration: `"explore"`, `"walk forward"`, `"swim"`, `"look around"`
- Simple construction & survival: `"build a dirt tower"`, `"dig down"`, `"dig a hole"`, `"kill sheep"`

### B. Structured System 2 Output Schema
Prompt the frontier VLM to return strict JSON every 3–5 seconds given the latest
screenshot and a short rolling history of the last 5 actions:

```json
{
  "observation": "Standing in a forest clearing facing oak trees; 4 logs in hotbar.",
  "status": "in_progress",
  "skill_prompt": "chop trees",
  "max_ticks": 200,
  "fallback_command": null
}
```

### C. Guardrails & Offloading
- **Stall Watchdog:** Compute a simple pixel/SSIM diff between frames separated by 3
  seconds. If the agent is stuck against a wall or spinning in place, trigger an
  immediate System 2 replan instead of waiting for `max_ticks`.
- **Offload Crafting & Inventory UI:** Continuous visuomotor policies perform poorly on
  2D crafting grids. Handle crafting, hotbar selection, or initial gear setup via
  deterministic MineStudio callbacks (`custom_init_commands`) or scripted macros invoked
  by System 2's `fallback_command` field.
- **Visual Goal Escape Hatch:** When text prompts fail to ground (e.g., specific
  building motions), STEVE-1 natively accepts MineCLIP visual embeddings from short
  reference clips in place of text embeddings.

## 5. Weekend Validation Roadmap

1. **Milestone 1 — Local 20 Hz Baseline:** Load `MinecraftSim` and a pretrained STEVE-1
   checkpoint from Hugging Face via MineStudio. Run a hardcoded `"chop trees"` prompt
   for 400 ticks and confirm steady 20 Hz execution and <8 GB VRAM usage via `nvidia-smi`.
2. **Milestone 2 — Async VLM Loop:** Add a background thread that grabs a downscaled
   frame every 4 seconds, calls Gemini Flash, and swaps the active MineCLIP goal
   embedding without stalling the 20 Hz policy loop.
3. **Milestone 3 — Multi-Step Survival Test:** Give System 2 a concrete multi-stage
   objective (e.g., gather wood, clear a small patch, and build a basic enclosed shelter
   or hillside bunker). Log where System 2's intent drifts from System 1's execution —
   those handoff failures directly mirror what you will encounter when orchestrating a
   real robot VLA.
