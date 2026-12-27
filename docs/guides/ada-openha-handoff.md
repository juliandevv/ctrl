# `ada` Handoff: OpenHA-7B (`Q4_K_M` GGUF) + `Minecraft-Motion_policy-2509` (M5)

**Read when:** building and benchmarking the zero-shortcut **OpenHA-7B (`Q4_K_M`) +
`Minecraft-Motion_policy-2509`** real-time control stack on `ada` (RTX 3500 Ada 12 GB,
`sm_89`, WSL2 Ubuntu 24.04) while `office` is offline.  
**Status:** active handoff for `ada` (2026-12-27).

---

## 1. Why This Fits `ada` (12 GB VRAM Budget)

Wave 5 (`ada`, ROCKET-3) proved our 3-layer async harness (`22–50 Hz`, `3.7%` paused,
`6.1×` fewer cloud tokens), but `63–80%` of ticks were hardcoded `ego_primitives`
(`dig_down`, `staircase_out`) compensating for ROCKET-3's mask-only conditioning and
`USE% = 0%` collapse.

On `ada` (12 GB), `vLLM` FP8 for a 7B VLM OOMs alongside MineStudio, **but `llama.cpp`
`Q4_K_M` + `F16` mmproj fits cleanly with ~2.8–3.0 GB headroom:**

| Component | Engine / Precision | Peak VRAM | Cadence |
|---|---|---:|---|
| **S3 (Cloud Strategic)** | `gemini-3.5-flash-lite` | `0.0 GB` | ~0.05 Hz |
| **S2 (Local Tactical)** | `OpenHA-7B` (`llama.cpp` `Q4_K_M` + `mmproj-F16`, `-c 2048`) | `~6.8–7.0 GB` | ~3–4 Hz async (`~260–350 ms` for 10–15 `Motion:` tokens) |
| **S1 (Local Motor)** | `Minecraft-Motion_policy-2509` (`0.86 GB` PyTorch) | `~1.3 GB` | **20–50+ Hz** closed-loop |
| **Sim (MineStudio)** | Xvfb headless (`128×128` S1 / `384×216` S2) | `~0.9 GB` | 20+ Hz |
| **Total** | | **`~9.0–9.2 GB / 12.0 GB`** | **~2.8–3.0 GB free** |

*(Reuse existing `/home/ju/venvs/minestudio`, `/home/ju/tools/llama.cpp/llama-b13722/llama-server`,
and `/home/ju/tools/models/` — no new CUDA/PyTorch reinstall needed.)*

---

## 2. Step 1 — Pull Repos & Download Checkpoints on `ada`

```bash
cd /home/ju/ctrl && git pull
cd /home/ju/minecraft-s2s1 && git pull

# Read-only reference for exact MotionPolicy loader & motion.txt prompt
mkdir -p /home/ju/refs /home/ju/tools/models/openha-7b
[ -d /home/ju/refs/OpenHA ] || git clone --depth 1 https://github.com/CraftJarvis/OpenHA.git /home/ju/refs/OpenHA

# Download Motion_policy-2509 (0.86 GB) and OpenHA-7B HF weights (~15.4 GB on disk, outside git)
source /home/ju/venvs/minestudio/bin/activate
huggingface-cli download CraftJarvis/Minecraft-Motion_policy-2509
huggingface-cli download CraftJarvis/minecraft-openha-qwen2vl-7b-2509 --local-dir /home/ju/tools/models/openha-7b/hf
```

---

## 3. Step 2 — Convert `OpenHA-7B` to `Q4_K_M` GGUF + `mmproj-F16`

Check if `convert_hf_to_gguf.py` and `llama-quantize` are already in `/home/ju/tools/llama.cpp/`;
if not, clone `ggml-org/llama.cpp` (`--depth 1`) for the conversion script:

```bash
# 1) Convert LLM weights to F16 GGUF, then quantize to Q4_K_M (~4.5 GB)
python /home/ju/tools/llama.cpp/convert_hf_to_gguf.py \
  /home/ju/tools/models/openha-7b/hf \
  --outfile /home/ju/tools/models/openha-7b/openha-7b-f16.gguf \
  --outtype f16

/home/ju/tools/llama.cpp/llama-b13722/llama-quantize \
  /home/ju/tools/models/openha-7b/openha-7b-f16.gguf \
  /home/ju/tools/models/openha-7b/openha-7b-Q4_K_M.gguf \
  Q4_K_M

# 2) Convert Qwen2-VL vision projector to F16 mmproj (~1.35 GB — keep F16 for grounding quality)
python /home/ju/tools/llama.cpp/convert_hf_to_gguf.py \
  /home/ju/tools/models/openha-7b/hf \
  --mmproj \
  --outfile /home/ju/tools/models/openha-7b/openha-7b-mmproj-F16.gguf \
  --outtype f16

# 3) Delete the ~15 GB F16 intermediate GGUF once Q4_K_M is verified
rm -f /home/ju/tools/models/openha-7b/openha-7b-f16.gguf
```

---

## 4. Step 3 — Launch `llama-server` & Benchmark on `ada`

Keep CPU threads pinned (`-t 4 --threads-batch 4`) so MineStudio's Java sim loop stays at
25–50 Hz (same contention fix that worked in Wave 5):

```bash
/home/ju/tools/llama.cpp/llama-b13722/llama-server \
  -m /home/ju/tools/models/openha-7b/openha-7b-Q4_K_M.gguf \
  --mmproj /home/ju/tools/models/openha-7b/openha-7b-mmproj-F16.gguf \
  --port 11000 \
  -ngl 99 -fa on -c 2048 \
  -t 4 --threads-batch 4 \
  --cache-reuse 256
```

### Benchmark Protocol (Log Before Wiring)
Run 1 warmup + 10 timed `batch=1` requests (`temperature=0`, OpenHA `motion.txt` system
prompt, `384×216` PNG, 1-frame and 2-frame history, `max_tokens=24`):
- Record **TTFT (ms)**, **total latency (ms)**, **decode tok/s**, and **peak `nvidia-smi` MiB**
  both standalone and with `Minecraft-Motion_policy-2509` loaded in PyTorch.
- Target: **`<= 400 ms` total latency (~2.5–4 Hz)** and **`<= 10.5 GB` combined VRAM**.
- Save JSON to `ctrl/runs/minecraft-s2s1/2026-12-27_ada_openha_q4km_bench.json` and push.

---

## 5. Step 4 — Wire `Motion_policy-2509` + OpenHA into `minecraft-s2s1` (M5)

1. **Inspect reference loader:** Read `/home/ju/refs/OpenHA/openagents/agents/utils/motion_policy.py`
   and `/home/ju/refs/OpenHA/openagents/assets/system_prompt/motion.txt` to match exact
   MineCLIP encoding, `128×128` image preprocessing, and `NativeAction` decoding.
2. **Add `src/agents/motion_agent.py`:** Implement `ActionAgent` (`reset`, `set_goal`, `act`)
   wrapping `CraftJarvis/Minecraft-Motion_policy-2509`:
   - `set_goal(goal)` caches the 512-dim MineCLIP embedding of `goal.instruction` (`Motion: ...`).
   - `act(obs)` steps the 256-tick Transformer-XL closed-loop policy and returns `PolicyContext()`.
3. **Wire async S2 adapter:** Point `local_s2.py` at `http://localhost:11000/v1/chat/completions`
   with OpenHA's `motion.txt` prompt + S3 directive + 1–2 recent `384×216` frames, parsing
   `Motion: ...` into `GoalSpec`.
4. **Create zero-shortcut config `configs/openha_motion.toml`:**
   - `backend = "motion_policy"`, `soft_replan_no_pause = true` (async RTC loop)
   - `ego_primitives = false`, `include_dig_down = false`, `reproject_3d = false`
   - Keep `StateDetector` (`pose_stall`, `inventory_gain`, `hazard`, `budget_expired`) + Cloud S3.
5. **Verification runs (push JSONs to `ctrl/runs/minecraft-s2s1/`):**
   - **Smoke test (800 ticks):** Confirm `20+ Hz`, `ego_ticks == 0`, `place / use` fires
     natively, and combined VRAM stays `< 10.5 GB`.
   - **L1 (`stone_pickaxe`, 3,600 ticks, seeds 42/101):** Compare directly against Wave 5B
     ROCKET-3 (`2/3` wins, `63–80%` `ego_ticks`).
   - **L3 (`pit escape / hunting`):** Verify digging down and pillaring/staircasing out
     with **0% scripted primitives**.
