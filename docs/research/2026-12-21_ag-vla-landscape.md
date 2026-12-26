# Physical AI in Agriculture & Adaptive Automation — Landscape Summary

**Date:** 2026-12-21
**Source:** Antigravity session `954f2fc7-6a1f-4bad-a6bb-473f2102fe90` (*Agricultural Robotics And VLA Capstone Ideas*)
**Active outcome:** Narrowed into [ag-greenhouse-capstone](../../projects/ag-greenhouse-capstone/README.md).

## 1. The Physical AI convergence (2025–2026)

Four converging shifts are bridging rigid factory robotics and unstructured field work:
1. **Dual-System VLA Models ("Thinking Fast and Slow"):**
   - **System 2 (Slow Brain, 1–5 Hz):** Pre-trained VLM for semantics, occlusion reasoning,
     and multi-step intent.
   - **System 1 (Fast Reflexes, 30–50 Hz):** Continuous Flow-Matching or Diffusion
     Transformer action head for smooth contact-rich control.
2. **Real-to-Sim-to-Real & World Models:** 3D Gaussian Splatting (3DGS, 100–200+ FPS
   photorealistic rendering) + GPU multi-physics (Isaac Lab, MuJoCo/MJX, Genesis) +
   generative World Models (NVIDIA Cosmos) let small teams synthesize 90%+ of training
   data from a 15-minute real scan.
3. **Ag-Robotics Commercial Inflection:** Shift from hype to RaaS, OEM consolidation
   (e.g., John Deere acquiring Orchard AI for \$251M in late 2026), and GPS-denied
   vision/LiDAR navigation under canopies.
4. **Industrial Crossover (Tool & Die / Robotic Weld Cells <-> Agriculture):** Adaptive
   weld/forming leaders (Path Robotics `Obsidian`, Novarc `NovAI`, GrayMatter `GMR-AI`,
   Machina Labs, Intrinsic) solve the exact same problem as ag robots: **fixtureless 3D
   vision, closed-loop force/vision control, harsh sensing, rugged EOAT, and hybrid
   AI + deterministic safety.**

## 2. State-of-the-art VLA models (2025–2026)

| Org | Models | Signature | Capstone Relevance |
|---|---|---|---|
| Physical Intelligence | `π₀`, `π₀.₅`, `π₀.₇`, `π₁` (`openpi`) | Flow-matching 50 Hz control; `π₁` adds embodied memory | Open-source `openpi` fine-tunes on custom arms with small demo sets |
| NVIDIA | Isaac GR00T N1 / 1.7 / 2 | VLM + DiT; GR00T 2 moves to World-Action Models (WAMs) | Open weights (GR00T 1.7 on Cosmos) + commercial-friendly license |
| Google DeepMind | Gemini Robotics 2.5 | Frontier multimodal VLM + visual CoT + cross-embodiment | Benchmark for zero-shot semantic generalization |
| Figure AI | Helix | Full upper-body humanoid VLA running onboard edge GPUs | Proves edge VLA feasibility & multi-robot coordination |
| Skild AI | Skild Brain / S1 | Omni-bodied sim-trained foundation brain | Cross-embodiment transfer & damage adaptation |
| Open Community | SmolVLA, Octo, OpenVLA (LeRobot) | Compact open-weight policies on consumer GPUs | **Directly runnable on `ada` / `office` for capstone** |

**Key bottlenecks:** real-world touch/torque data scarcity, close-range canopy occlusion
(making **wrist cameras** and/or tactile sensing mandatory), and precision vs.
generality (favoring **hybrid stacks**: AI high-level adaptation + deterministic safety).

## 3. Commercial ag-robotics snapshot

- **Autonomous carriers / tractors (commercial scaling):** John Deere 5ML / GUSS,
  Bluewhite, Agtonomy, Burro.
- **Precision weeding & spraying (commercial scaling):** Carbon Robotics LaserWeeder,
  John Deere See & Spray, Ecorobotix, Aigen, FarmDroid.
- **Crop intelligence & mapping (consolidating):** Orchard Robotics/AI (acquired by
  John Deere), Bonsai Robotics.
- **Selective harvesting & greenhouse manipulation (early commercial/pilot):** 4ag
  Robotics (mushrooms), Tortuga AgTech (strawberries), Tevel, Fieldwork Robotics, AUBO,
  Saia Agrobotics, inaho.

## 4. Adjacent high-leverage fields

- **Visuo-tactile sensing** (GelSight, DIGIT, TacTip): firmness/slip sensing, with an
  open mechanical problem around rugged, replaceable wear membranes.
- **Democratized imitation hardware** (`LeRobot`, `SO-101`, `GELLO`, `UMI` handheld
  grippers): collect real field demos without hauling a robot arm into rows.
- **Compliant EOAT / mechanical intelligence:** Fin-ray soft fingers, compliant linkages,
  quick-change hold-and-snip tools cut AI control difficulty dramatically.

## 5. Six candidate capstone tracks explored

| # | Concept | Track | Est. Cost | Primary Stack |
|---|---|---|---|---|
| 1 | Occlusion-Aware Crop Picking VLA | Ag-First | \$400–\$800 | SO-101 + wrist cam + LeRobot + SmolVLA/`π₀` |
| 2 | 3DGS Greenhouse-to-Isaac Pruning | Real2Sim2Real | \$0–\$400 + GPU | Phone/Depth scan + 3DGS + Isaac Lab/MuJoCo |
| 3 | Visuo-Tactile Ripeness & Grip Controller | Ag-First | \$500–\$1,000 | DIGIT/GelSight + Diffusion Policy + replaceable membrane |
| 4 | Unified "Seam-to-Stem" Adaptive Tracker | Weld/Tooling Bridge | \$500–\$1,200 | RGB-D + Real2Sim + 6-axis arm on steel seam & plant stem |
| 5 | Washdown Quick-Change Ag-EOAT + VLA Cell | Weld/Tooling Bridge | \$600–\$1,500 | Custom CNC/3D-printed EOAT + imitation/VLA |
| 6 | World-Model Synthetic Ag Data Benchmark | Real2Sim2Real | Cloud GPU | Cosmos/Genesis + OpenVLA/ACT 10x data-reduction study |

**Decision taken:** Combined tracks 1, 2, and 5 into the **Winter Greenhouse
Manipulator** capstone (AgileX PiPER + custom EOAT + 3DGS Real2Sim2Real + VLA),
leveraging existing 3DGS/scanning skills, tool & die background, and live winter
greenhouse access.
