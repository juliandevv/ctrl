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
- [x] **M3a (Smoke Test):** Portable HiSTEVE-style harness (`src/harness/`) + **ROCKET-3** (`CraftJarvis/ROCKET-3-1.5x`) System 1 backend + Gemini 2D pointing -> one-shot goal mask -> policy-coupled `visibility`/`value` state detector — **verified on `ada`** (`20.90 Hz` live / `52.85 Hz` synthetic, `1.21 GB` peak VRAM, 8/8 Gemini pointing calls OK, `birch_log: 2` in 350 ticks, 0 stray hotbar/UI actions; [run record](../runs/minecraft-s2s1/2026-12-26_rocket3_smoke_ada.json)).
- [ ] **M3b:** Multi-step survival benchmark (e.g., wooden -> stone pickaxe) + optional one-shot SAM-2 mask upgrade + A/B comparison vs. STEVE-1.
