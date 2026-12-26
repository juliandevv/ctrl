# Winter Greenhouse Manipulator (Capstone Scope)

**Read when:** planning the McMaster capstone, recruiting teammates/supervisors, or
starting hardware/sim work on the agricultural manipulator.
**Status:** scoped (pre-Fall prep). Full landscape and engineering deep dives live in
[ag-vla-landscape](../../docs/research/2026-12-21_ag-vla-landscape.md) and
[ag-manipulator-stack](../../docs/research/2026-12-21_ag-manipulator-stack.md).

## Goal

Build a Real-to-Sim-to-Real + VLA robotic manipulation system targeting a **winter
greenhouse crop** (enabling continuous live-plant scanning, physical measurement, and
closed-loop testing through Fall and Winter terms up to the April Capstone Expo).

## System & testbed scope

| Layer | Planned Setup | Role |
|---|---|---|
| **Target crop** | Winter greenhouse crop (TBD: tomatoes, peppers, herbs, or strawberries) | Year-round live foliage, stems, and produce across both terms |
| **Manipulator** | **AgileX PiPER** (6-DoF, ±0.1 mm, 1.5 kg payload, 626 mm reach, drag-teach) | Off-the-shelf arm to minimize arm mechanics while preserving accuracy and compliance |
| **Custom mechanics** | **Custom EOAT** (compliant gripper or hold-and-snip shear) + matched handheld GoPro rig | Primary mechanical build sized for the chosen crop |
| **Testbed** | **Stage 1: Benchtop** -> **Stage 2: Rolling hand cart** | Benchtop for bring-up/calibration; hand cart for greenhouse training and live trials |
| **Vision** | 3–4 cheap global-shutter Arducams (wrist + scene) + GoPro / Phone | Multi-view control, 3DGS scanning, handheld greenhouse demo capture |
| **Compute** | `office` (**RTX 5070 Ti 16 GB**) + `cloud_gpu` (A100/L40S) | Local 3DGS, physics sim, ACT/SmolVLA baselines, real-time inference; cloud for 3B VLA LoRA |
| **R&D workflow** | MLLM / agent-assisted scripts | Offload System ID fitting, randomization sweeps, failure-clip triage, cloud runs |

## Phases & measurable targets

1. **Phase 1 — Benchtop Bring-Up & Custom EOAT:** PiPER runs via Python at 30–50 Hz with
   software limits + hardware e-stop; custom EOAT hits >= 90% manual bench success; 3+
   calibrated cameras (including wrist cam) stream synchronized frames.
2. **Phase 2 — Cheap Physical Measurements & System ID:** Use a \$25 force gauge, gram
   scale, calipers, and 240 fps phone video to build a 1-page Physical Parameters Sheet
   (robot latency, PD tracking, gripper force curve + 15–20 crop samples for stem
   stiffness, damping, detachment/cut force, 24-hr bruise threshold, mass, dry/wet
   friction). Fit sim PiPER trajectories to logged real trajectories.
3. **Phase 3 — Real-to-Sim Digital Twin (3DGS + Physics):** Static 2DGS/3DGS collision
   geometry + articulated spring-damper plant proxy bound to segmented splats running
   interactively on `office` (RTX 5070 Ti) with domain randomization (pose, stiffness,
   lighting, occlusion).
4. **Phase 4 — Hand-Cart Rig & Data Pipeline:** Portable greenhouse cart with basic
   humidity/dust/sap protection; unified `LeRobotDataset` combining **25–40 PiPER
   drag-teach anchors** + **100+ GoPro handheld greenhouse demos** + **500+ synthetic
   sim demos** (~15% recovery examples).
5. **Phase 5 — Policy Ladder & Sim-First Eval:** Local ACT/SmolVLA baseline hits >= 70%
   on benchtop (pipeline sanity check); cloud-tuned VLA hits >= 80% over 100 randomized
   3DGS sim trials with near-zero rigid collisions; benchmark **Real-Only** vs
   **Sim-Only** vs **Real + Sim Co-Trained**.
6. **Phase 6 — Winter Greenhouse Validation & Expo:** Real-time closed-loop trials on
   unseen live greenhouse plants on `office` (5070 Ti); quantified Sim-to-Real transfer
   report (success rate, cycle time, 24-hr bruise rate, lighting sensitivity, failure
   modes).

## 4-student team split (McMaster: 2–3 ECE + 1 Mech / Mechatronics)

| Role | Primary Ownership | Primary Phases |
|---|---|---|
| **Student 1 — ECE (Electrical)** | PiPER bring-up, e-stop/power, cart wiring, multi-cam sync & hand-eye calibration, robot SysID | 1, 2, 4, 6 |
| **Student 2 — Mech / Mechatronics** | Custom EOAT, matched handheld GoPro rig, crop biomechanics rig, cart mechanics & guarding | 1, 2, 4, 6 |
| **Student 3 — ECE (Elec / CompEng)** | 3DGS scan -> collision mesh & articulated plant twin on 5070 Ti, SysID fitting, SimEval harness | 2, 3, 5 |
| **Student 4 — ECE (CompEng / Elec)** | GoPro trajectory extraction, drag-teach pipeline, ACT/SmolVLA + cloud VLA training, MLLM failure triage, inference node | 4, 5, 6 |

> Cross-department note: `ELECENG 4OI6` (ECE), `MECHENG 4M06` (Mech), and `MECHTRON 4TB6`
> (Mechatronics) normally run per-department. Contact both capstone coordinators before
> Fall add/drop for interdisciplinary team approval.

## McMaster faculty contacts & funding starting points

| Contact / Source | Department / Coverage | Next Action |
|---|---|---|
| **Dr. Shahin Sirouspour** | ECE Assoc. Chair (Undergrad) — robotics, controls, active vision | **Best first email** (`4OI6` rules, cross-dept approval, lab sponsorship) · [Profile](https://experts.mcmaster.ca/display/sirouspur) |
| **Dr. Shahram Shirani** | ECE Chair — computer vision, 3D vision, deep learning | [Profile](https://experts.mcmaster.ca/display/shirani) · [Lab](https://www.sshirani.com) |
| **Dr. Gary M. Bone** | Mechanical — robot design, cobots, 3D vision, LfD, soft actuators | Co-advisor / EOAT & imitation learning · [Profile](https://experts.mcmaster.ca/display/boneg) |
| **Dr. Matthew Giamou** | Computing & Software (ARCO Lab) — manipulators, perception, calibration | [Profile](https://experts.mcmaster.ca/display/giamoum) · [ARCO Lab](https://mattgiamou.ca) |
| **Faculty Lab Loan / Sponsorship** | Highest leverage for AgileX PiPER (~USD \$2.0k–\$2.5k) | Pitch 1-page scope before Fall term (arm stays in lab after April) |
| **ECE Capstone Budget** | ~\$250–\$1,000/group for cameras, EOAT, cart hardware | Confirm `ELECENG 4OI6` cap & pre-approval rules on Avenue to Learn |
| **MES Special Projects Fund** | Supplemental prototyping/hardware funding | [macengsociety.ca](https://macengsociety.ca/) Appendix W -> JHE-121, `avp.administration@macengsociety.ca`, March 30 receipt deadline |
| **Gerald Hatch Centre** | Free machining, 3D printing, build space, 2nd-floor lockers | Tier 1 safety on Avenue to Learn -> JHE H104/H106 (Technologist JHE-H104A) |
| **The Forge / Cloud Credits** | Venture mentorship; NVIDIA Academic Program / GCP-AWS credits / AgileX academic quote | [theforge.mcmaster.ca](https://theforge.mcmaster.ca/) · [developer.nvidia.com](https://developer.nvidia.com/) |
