# Agricultural Manipulator Stack — Hardware, 3DGS-to-Physics, VLA & System ID

**Date:** 2026-12-21
**Source:** Antigravity session `954f2fc7-6a1f-4bad-a6bb-473f2102fe90` (*Agricultural Robotics And VLA Capstone Ideas*)
**Used by:** [ag-greenhouse-capstone](../../projects/ag-greenhouse-capstone/README.md)

## 1. Budget-to-midrange manipulator comparison

Hobby serial servos (1°–3° backlash -> ~8.7 mm tip slop at 500 mm reach) and rigid
open-loop steppers break precision ag manipulation and soft plant contact. Output-side
encoders + compliant/backdrivable actuation are key.

| Platform | Street Price (USD) | Drivetrain | Repeatability | Reach / Payload | Compliant? | Verdict |
|---|---|---|---|---|---|---|
| SO-101 / Koch v1.1 | \$200–\$700 | Serial bus servos | ±3–10 mm slop | ~350–400 mm / 0.3–0.5 kg | Torque-off | Too sloppy as follower; great \$250 leader |
| PAROL6 | \$800–\$1,500 | Steppers + planetary/belt | ~±0.1 mm | ~400 mm / 1.0 kg | No (rigid) | Short reach, rigid on plant contact |
| Annin AR4 (MK3) | \$1,000–\$1,500 | Closed-loop steppers | ~±0.2–0.5 mm | 650 mm / 1.9–2.0 kg | No (rigid) | Good rigid reach/payload, poor soft contact |
| DIY Damiao CAN-FD QDD | \$1,000–\$1,800 | BLDC QDD + 14-bit dual enc | High, true torque | 550–650 mm / 1.5–3 kg | Yes | Strong maker fallback if PiPER unavailable (4–6 wk bring-up) |
| **AgileX PiPER** | **\$2,000–\$2,500** | Integrated BLDC + encoders | **±0.1 mm** | **626 mm / 1.5 kg** | **Yes** | **Selected turnkey target** (ROS 2 + `lerobot_piper`) |
| UFactory Lite 6 | ~\$3,600 | BLDC + Harmonic Drive | ±0.5 mm | 440 mm / 0.6 kg | Limited | Cramped reach/payload for greenhouse beds |
| OpenArm v2.0 | \$5,400–\$6,500 | 7-DoF Damiao BLDC CAN-FD | High + force fb | 633 mm / 4.1 kg | Yes | Grant/sponsor stretch tier |

**Field cameras:** Use **global-shutter** USB wrist camera (e.g., Arducam OV9782, ~\$45–\$60)
plus 2–3 scene cameras; avoid relying on IR structured-light depth in direct sunlight.

## 2. Decoupled 3DGS-to-physics architecture

Gaussian splats have no mass or collision normals. Use a **two-layer twin**:
1. **Static background:** Reconstruct with **2DGS** or **SuGaR** (avoids volumetric
   floaters) to extract clean collision meshes for beds, pots, and trellises.
2. **Interactive plant proxy:** Model main stems/branches as an **articulated capsule
   chain with 2/3-DoF torsional spring-damper joints** (not slow full FEM), with a
   breakaway/shear constraint at the fruit pedicel.
3. **Splat-to-link binding (`SplatSim` pattern):** Segment fruit/branch Gaussians
   (SAM2/LangSplat) and parent clusters to physics links so physics drives photorealistic
   100+ FPS 3DGS rendering.

### Simulator tradeoff
- **MuJoCo + MJX:** Best contact/friction solver, lightweight Python/XML, easy custom
  `gsplat` rendering and `scipy`/CMA-ES System ID. Great on single RTX GPU.
- **NVIDIA Isaac Sim / Isaac Lab + NuRec:** Native OpenUSD 3DGS rendering, massive GPU
  parallelism, direct GR00T/Cosmos bridge. Linux + 16–24 GB+ RTX (`office` 5070 Ti).
- **Genesis:** Fast pure-Python GPU multi-physics (rigid + MPM/FEM soft bodies), younger
  LeRobot ecosystem.

## 3. Open VLA "Policy Ladder" (via Hugging Face `LeRobot`)

Never jump straight to a 3B VLA on unverified data. Climb the ladder:

| Rung | Policy | Params | Train VRAM | Infer VRAM | Purpose |
|---|---|---|---|---|---|
| 1 | **ACT / Diffusion Policy** | ~50–100M | 2–14 GB | <2 GB | 45-min hardware/camera/latency sanity check on `office` / `ada` |
| 2 | **SmolVLA** | ~450M | 10–16 GB | 2–4 GB | Local language-conditioned VLA (`freeze_vision_encoder=True`) |
| 3 | **`π₀.₅` (`openpi`) / GR00T N1.7** | ~3B | 24–40 GB (LoRA) | 8–16 GB | Cloud GPU fine-tuning (~\$1–\$2/hr), local `office` inference |
| 4 | OpenVLA-OFT | 7B | 27–35+ GB | ~16 GB | Academic benchmark (less smooth than Flow Matching/DiT) |

**Co-training rule:** Mix **80–90% synthetic 3DGS-sim trajectories + 10–20% real demos**,
and gate every checkpoint through a 100-trial randomized SimEval (>80% success, ~0 rigid
trellis collisions) before live greenhouse deployment.

## 4. Teleoperation & data collection

- **Benchtop / cart precision:** PiPER built-in drag-teach (25–40 anchor demos) or
  3D-printed **GELLO** leader arm (~\$250, zero IK glitches).
- **Greenhouse aisle scale:** **UMI** handheld gripper matching the custom EOAT + wide-angle
  GoPro + IMU (100+ demos across lighting regimes without moving the arm; retargeted via
  visual SLAM + kinematic reachability filter).
- **5 data rules:** always include wrist cam; lock or vary exposure across 3 lighting
  regimes; keep approach strategy consistent; include ~15% intentional miss-and-recovery
  demos; keep camera-to-joint timestamp skew <5–10 ms.

## 5. Low-cost System ID protocol (mean & spread for Domain Randomization)

Tools needed: **\$25 push-pull force gauge (0–50 N)**, **\$15 gram scale**, **calipers**,
**240 fps phone camera**, and a **ChArUco board**.

- **Robot SysID (1 weekend):**
  1. End-to-end control & camera latency $\Delta t$ -> FIFO delay buffer in sim.
  2. Effective PD gains ($K_p, K_d$) & torque caps via chirp/step trajectories -> fit with
     `scipy.optimize` / CMA-ES (<1° RMSE).
  3. Joint friction & backlash -> MuJoCo `frictionloss` / `damping` + angle noise.
  4. Hand-eye extrinsics (`T_base_cam`, `T_ee_cam`) via OpenCV `calibrateHandEye()`.
  5. Gripper width-to-force curve -> actuator `kp`, `forcerange`, contact `solref`/`solimp`.
- **Crop Biomechanics (15–20 live samples):**
  1. Stem bending stiffness: $k_\theta \approx \frac{F \cdot L^2}{\delta}$ (N·m/rad).
  2. Stem damping: pluck + 240 fps video -> $\delta_{\log} = \ln(x_1 / x_2)$, $\zeta \approx \frac{\delta_{\log}}{2\pi}$.
  3. Detachment / shear cut force ($F_{\text{detach}}$) -> breakaway / cut trigger.
  4. 24-hour bruise threshold ($F_{\text{max\_safe}}$) -> sim safety penalty & gripper torque cap.
  5. Fruit mass & dimensions -> inertial randomization.
  6. Dry vs. mist-wet gripper friction ($\mu_s = \tan\theta$ tilt test).
  7. Wind/ambient sway frequency & amplitude (60 fps OpenCV tracking).
