# Office Handoff: Blackwell FP8 OpenHA + Motion Policy Setup

**Read when:** onboarding `office` (RTX 5070 Ti 16 GB, `sm_120`, Ubuntu 26.04) to build and
benchmark the zero-shortcut **OpenHA-7B (FP8) + `Minecraft-Motion_policy-2509`** real-time
control stack for `minecraft-s2s1` (Milestone 5).  
**Status:** ready for `office` bring-up (handed off from `brick`, 2026-12-27).

---

## 1. Why This Handoff Exists

Wave 5 (`ada`, ROCKET-3) validated our 3-layer async harness (`22–50 Hz`, `3.7%` paused,
`6.1×` fewer cloud tokens), but run logs showed **`63–80%` of ticks were hardcoded
`ego_primitives`** (`dig_down`, `staircase_out`) compensating for ROCKET-3's mask-only
conditioning and `USE% = 0%` collapse.

**Next architecture (Helix-style real-time async split, zero scripted shortcuts):**
- **S3 (Cloud, ~0.05 Hz):** Gemini Flash-Lite (`PlanState`, DEPS reflection, memory).
- **S2 (Local, ~4–8 Hz async):** `CraftJarvis/minecraft-openha-qwen2vl-7b-2509` served in
  **native Blackwell FP8** via `vLLM` or `SGLang`, emitting compact `Motion:` directives
  (`~10–15` output tokens) from 1–3 recent `384×216` frames.
- **S1 (Local, 20–50+ Hz closed-loop):** `CraftJarvis/Minecraft-Motion_policy-2509`
  (`0.86 GB`, IMPALA CNN `128×128` + 256-tick Transformer-XL + MineCLIP text conditioning),
  running continuously while S2 replans asynchronously (`soft_replan_no_pause = true`).

---

## 2. Step 1 — Clone Repos & Onboard `office`

```bash
mkdir -p /home/Julian/Projects /home/Julian/venvs /home/Julian/refs
cd /home/Julian/Projects
git clone https://github.com/juliandevv/ctrl.git
git clone https://github.com/juliandevv/minecraft-s2s1.git

# Read-only reference for exact MotionPolicy loader & motion.txt prompt
git clone --depth 1 https://github.com/CraftJarvis/OpenHA.git /home/Julian/refs/OpenHA
```

1. Create `/home/Julian/Projects/minecraft-s2s1/.env` with `GEMINI_API_KEY=...` (gitignored).
2. Update `[office]` in `ctrl/machines.toml` with `hostname` (non-sensitive alias), `envs`,
   and verified free disk. Do **not** commit employer-confidential details or credentials.
3. Verify GPU & CUDA driver:
   ```bash
   nvidia-smi   # Expect RTX 5070 Ti 16 GB, CUDA 12.8+ driver
   ```

---

## 3. Step 2 — System Deps & Two Isolated `uv` Environments

Keep **MineStudio + S1** and **vLLM/SGLang (S2)** in **separate venvs** so PyTorch/CUDA
and `transformers` versions never collide.

### System packages
```bash
sudo apt-get update && sudo apt-get install -y openjdk-8-jdk xvfb ffmpeg git-lfs
# Install uv if not present
command -v uv >/dev/null || curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Env A: MineStudio + `Motion_policy-2509` (`Python 3.10`, Blackwell `cu128`)
```bash
uv venv /home/Julian/venvs/minestudio --python 3.10
source /home/Julian/venvs/minestudio/bin/activate

# Blackwell (sm_120) requires PyTorch >= 2.7 with cu128+
uv pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128
python -c "import torch; print(torch.__version__, torch.cuda.get_device_capability()); x=torch.randn(16,16,device='cuda'); print((x@x).sum().item())"

# Install MineStudio + minecraft-s2s1 deps
uv pip install minestudio google-genai huggingface-hub pillow numpy av
cd /home/Julian/Projects/minecraft-s2s1 && pytest src/test_harness.py src/test_tools.py
```

### Env B: Blackwell FP8 Serving Engine (`Python 3.12`)
Start with `vLLM` (matches CraftJarvis's `vllm serve` reference), and optionally install
`SGLang` in a sibling venv (`/home/Julian/venvs/sglang`) for the 15-minute shootout:

```bash
# vLLM (Blackwell sm_120 + FlashInfer + FP8)
uv venv /home/Julian/venvs/vllm --python 3.12
source /home/Julian/venvs/vllm/bin/activate
uv pip install "vllm>=0.8.0" flashinfer-python qwen-vl-utils

# Optional: SGLang comparison venv
uv venv /home/Julian/venvs/sglang --python 3.12
source /home/Julian/venvs/sglang/bin/activate
uv pip install "sglang[all]" qwen-vl-utils
```

---

## 4. Step 3 — Download Models (Outside Git)

```bash
# Use HF cache on local SSD (~16.5 GB total)
export HF_HUB_ENABLE_HF_TRANSFER=1
huggingface-cli download CraftJarvis/minecraft-openha-qwen2vl-7b-2509
huggingface-cli download CraftJarvis/Minecraft-Motion_policy-2509
```
*(Optional comparison: `CraftJarvis/minecraft-motionha-qwen2vl-7b-2509` if you want to
compare the Motion-specialized checkpoint against the All-in-One `openha` checkpoint.)*

---

## 5. Step 4 — Blackwell FP8 Engine Shootout (`vLLM` vs. `SGLang`)

**VRAM budget on `office` (16 GB):** Cap the VLM server at **`~10.5–11.0 GB`**
(`--gpu-memory-utilization 0.65`–`0.68`) so **`~5 GB` stays free** for `Motion_policy-2509`
(`~1.3 GB`), MineStudio (`~0.9 GB`), and desktop/CUDA overhead.

### Launch `vLLM` (FP8 + Prefix Caching)
```bash
source /home/Julian/venvs/vllm/bin/activate
vllm serve CraftJarvis/minecraft-openha-qwen2vl-7b-2509 \
  --served-model-name openha-7b \
  --port 11000 \
  --quantization fp8 \
  --kv-cache-dtype fp8 \
  --gpu-memory-utilization 0.65 \
  --max-model-len 4096 \
  --limit-mm-per-prompt '{"image": 4}' \
  --enable-prefix-caching \
  --trust-remote-code
```

### Launch `SGLang` (FP8 + RadixAttention Prefix Caching)
```bash
source /home/Julian/venvs/sglang/bin/activate
python -m sglang.launch_server \
  --model-path CraftJarvis/minecraft-openha-qwen2vl-7b-2509 \
  --served-model-name openha-7b \
  --port 11000 \
  --quantization fp8 \
  --mem-fraction-static 0.65 \
  --context-length 4096 \
  --trust-remote-code
```

### Benchmark & Record Winner
Run 1 warmup + 10 timed `batch=1` requests (`temperature=0`, OpenHA `motion.txt` system
prompt, `384×216` PNG, 1-frame and 3-frame history, `max_tokens=24`):
- Log **TTFT (ms)**, **total latency (ms)**, **decode tok/s**, and **peak `nvidia-smi` MiB**
  (both idle and alongside `Motion_policy-2509` loaded in Env A).
- Target: **`< 200 ms` total latency (~5+ Hz)** and **`<= 13.5 GB` combined VRAM**.
- Save JSON to `ctrl/runs/minecraft-s2s1/2026-12-27_office_openha_fp8_bench.json` and update
  the winning engine in `ctrl/docs/DECISIONS.md`.

---

## 6. Step 5 — Wire `Motion_policy-2509` + OpenHA into `minecraft-s2s1` (M5)

1. **Inspect reference loader:** Read `/home/Julian/refs/OpenHA/openagents/agents/utils/motion_policy.py`
   and `openagents/assets/system_prompt/motion.txt` to match exact MineCLIP text encoding,
   image normalization (`128×128`), and `NativeAction` decoding.
2. **Add `src/agents/motion_agent.py`:** Implement `ActionAgent` (`reset()`, `set_goal(goal)`,
   `act(obs) -> (action, PolicyContext)`):
   - `set_goal()` caches the MineCLIP embedding of `goal.instruction` (the `Motion:` string).
   - `act()` runs one closed-loop step with the 256-tick Transformer-XL state and returns
     `PolicyContext()` (telemetry-driven handoffs).
3. **Wire async S2 client:** Point `local_s2.py` (or a thin OpenHA S2 adapter) at
   `http://localhost:11000/v1/chat/completions` using `motion.txt` + S3 directive + 1–3
   recent frames, parsing `Motion: ...` into `GoalSpec`.
4. **Create zero-shortcut config `configs/openha_motion.toml`:**
   - `backend = "motion_policy"`, `soft_replan_no_pause = true`
   - `ego_primitives = false`, `include_dig_down = false`, `reproject_3d = false`
   - Keep `StateDetector` (`pose_stall`, `inventory_gain`, `hazard`, `budget_expired`) + S3.
5. **Verification runs (push JSONs to `ctrl/runs/minecraft-s2s1/`):**
   - **Smoke test (800 ticks):** Confirm `20+ Hz`, `ego_ticks == 0`, `place / use` works,
     and S2 async latency stays `< 250 ms` under live sim load.
   - **L1 (`stone_pickaxe`, 3,600 ticks, seeds 42/101):** Compare directly against Wave 5B
     ROCKET-3 (`2/3` wins, `63–80%` `ego_ticks`).
   - **L3 (`pit escape / hunting`):** Verify digging down & pillaring/staircasing out
     without any scripted excavation primitives.
