# Compute: which machine does what

**Read when:** choosing where to run a simulation, prototype, or training job.
**Status:** `brick`, `ada`, `office`, `devbox`, and `colab` are profiled in
[machines.toml](../../machines.toml); `cloud_gpu` is a placeholder for Phase 5 VLA
fine-tuning.

## Machines

| Name | Owner | Hardware & OS | `ctrl` Path / Env | Good for | Catch |
|---|---|---|---|---|---|
| `brick` | personal | i7-1360P, 16 GB RAM, Iris Xe (no CUDA), Windows 11 | `C:\ctrl` | planning, docs, steering agents, light analysis | no CUDA; tight on RAM/disk |
| `ada` | borrowed (family) | i7-14700HX, 64 GB RAM, **RTX 3500 Ada 12 GB** (`sm_89`), Win 11 + WSL2 Ubuntu 24.04 | `/home/ju/ctrl` (WSL2); `conda:minestudio` (planned) | **Minecraft S2+S1 (STEVE-1 + MineStudio)**, ACT/SmolVLA smoke tests, MuJoCo prototyping | borrowed; **never single source** |
| `office` | employer (personal/academic OK) | Ryzen 9 9950X3D, 32 GB RAM, **RTX 5070 Ti 16 GB** (`sm_120`), Ubuntu 26.04 | SSH `office`; `/home/Julian/Projects/ctrl` | **3DGS + physics twin** (MuJoCo/Isaac Lab), local ACT/SmolVLA training & real-time inference, fast Drive sync | employer-owned; no commercial use until cleared; **never single source** |
| `devbox` | cloud | 4 × Xeon, 15 GB RAM (+ 8 GB swap), no GPU, Ubuntu 24.04 | `/home/antigravity` | cloud-session CPU work, dataset prep, `rclone`/`gdrive` staging, steering `colab` | no GPU; isolated per chat |
| `colab` | cloud | 2 vCPU, 12.7 GB RAM, **Tesla T4 15.6 GB** (free tier) | `/content` via `google-colab-cli --auth=adc` ([colab.md](colab.md)) | GPU smoke tests, burst PyTorch/CUDA jobs when local GPUs are off | ephemeral disk; **never run `rclone` inside Colab** (`google-colab-cli#364`) |
| `cloud_gpu` | rented (future) | A100 / L40S 40–48 GB (RunPod / Lambda) | ephemeral container | 3B+ VLA LoRA fine-tuning (`π₀.₅`, `GR00T N1.7`), large sim sweeps | costs ~\$1–\$2/hr; checkpoint to Drive/S3 |

## Where robotics & prototype work runs

| Workload | First choice | Fallback | Notes |
|---|---|---|---|
| Docs, scoping, code editing, steering agents | `brick` | `devbox` | Keep `brick` light; never run CUDA/sim here |
| **Minecraft S2+S1 (STEVE-1 20 Hz + MineStudio)** | `ada` (WSL2) | `office` | ~5.5–7.5 GB VRAM; leaves 4.5–6.5 GB headroom on 3500 Ada |
| 3DGS / 2DGS greenhouse reconstruction | `office` | `ada` | Reuse scanning pipeline from `studio` / `volumes` |
| MuJoCo / MJX physics + System ID fitting | `office` | `ada` | Lightweight, cross-platform Python/XML |
| NVIDIA Isaac Lab + NuRec 3DGS sim | `office` | `cloud_gpu` | Linux + 16 GB+ RTX strongly recommended |
| ACT / Diffusion Policy (50–100M, 2–14 GB VRAM) | `office` | `ada`, `colab` | Hardware sanity check (~30–60 min) |
| SmolVLA (~450M, 10–16 GB VRAM) | `office` | `ada` (frozen vision) | Local language-conditioned VLA |
| `π₀.₅` / `GR00T N1.7` LoRA (~3B, 24–40 GB VRAM) | `cloud_gpu` | — | Fine-tune in cloud; run inference locally on `office` (8–16 GB) |
| Cloud CPU data prep / analysis | `devbox` | `brick` | 2× cores and more RAM than Colab |

## Portability & network rules

- **Network constraint** (measured in `studio`): home laptop upload is ~5.8 Mbps (~0.7 MB/s),
  while `office` gets ~20.6 Mbps up / ~80 Mbps down to Drive. Move multi-GB datasets or
  3DGS scans on a portable drive when local, or stage directly on `office` / `devbox`.
- **Portable jobs:** every job takes a config file + dataset/checkpoint pointer and
  writes a small JSON run record to `runs/`. Moving a job from `ada` to `office` or
  `cloud_gpu` should require zero code edits.
- **Assume `ada` and `office` can disappear:** nothing irreplaceable should live only on
  either machine. Commit code/configs/run records to git; mirror datasets and keeper
  checkpoints to Google Drive (and portable HDD when local).
