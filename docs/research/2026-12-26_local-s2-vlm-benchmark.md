# Local Tactical S2 VLM & Inference Engine Benchmark on `ada`

**Date:** 2026-12-26
**Machine:** `ada` (WSL2 Ubuntu 24.04, NVIDIA RTX 3500 Ada 12,282 MiB, `sm_89`, ~384 GB/s)
**Goal:** Find the fastest, highest-accuracy local 2B–4B VLM + inference engine for a **tactical System 2 (S2)** role in `minecraft-s2s1` (quick 1-sentence tactical thinking + subtask/recovery choice + 2D pointing JSON, ~50–60 output tokens) that coexists cleanly alongside ROCKET-3 + SAM-2 (~1.5 GB VRAM).

---

## 1. Test Setup

- **Test image:** Frame 30 from `/home/ju/minecraft-s2s1/outputs/m2/m2_20261226T144838Z.mp4` (`640×360` original, scaled to `384×216` and `512×288`). Scene: player standing directly in front of a white birch tree trunk (center, `x∈[365,635], y∈[100,850]`) with a brown oak tree trunk across the water on the far left (`x∈[95,165], y∈[285,470]`).
- **Protocol:** 1 warmup + 5 timed calls per config, `temperature=0.0`, no prompt/image prefix caching (`cache_prompt=False` / `--no-enable-prefix-caching --mm-processor-cache-gb 0`) so every call measures full vision-encode + prefill + decode.
- **Installed on `ada`** (`/home/ju/venvs/minestudio` untouched):
  - `llama.cpp` CUDA 12.8 (`b13722`): `/home/ju/tools/llama.cpp/llama-b13722/llama-server`
  - GGUF models + `mmproj-F16`: `/home/ju/tools/models/`
  - `vLLM 0.36.0` (`torch 2.14.0+cu130`): `/home/ju/venvs/vllm`

---

## 2. Performance & VRAM Comparison (Tactical JSON S2 Prompt)

| Model | Engine / Quant | Res | Mean / p95 Total (ms) | Prefill / TTFT (ms) | Decode (tok/s) | In / Out Toks | Peak VRAM (MiB) | Headroom w/ ROCKET-3+SAM-2 (1.5 GB) |
|---|---|---|---:|---:|---:|---:|---:|---:|
| `Qwen2.5-VL-3B-Instruct` | `transformers` bf16 *(baseline)* | 512×288 | 951 / 983 | — | 35.7 | 292 / 34 | 7,427 | 3,319 MiB |
| `Qwen2.5-VL-3B-Instruct` | `transformers` bnb 4bit *(baseline)* | 512×288 | 1,369 / 1,379 | — | 23.4 | 292 / 32 | 3,877 | 6,869 MiB |
| `Qwen2.5-VL-3B-Instruct` | `vLLM 0.36` BF16 | — | OOM (>85% VRAM) | — | — | — | >10,400 | <1,500 MiB |
| `Qwen2.5-VL-3B-Instruct` | `vLLM 0.36` FP8 (`sm_89`) | 384×216 | 740.9 / 771.3 | 89.4 | 90.6 | 334 / 60 | 5,591 | 5,155 MiB |
| `Qwen2.5-VL-3B-Instruct` | `vLLM 0.36` FP8 (`sm_89`) | 512×288 | 690.0 / 696.0 | 98.1 | 92.9 | 402 / 56 | 5,597 | 5,149 MiB |
| `Qwen2.5-VL-3B-Instruct` | `llama.cpp` CUDA `Q4_K_M` + `f16` mmproj | 384×216 | 469.0 / 483.3 | 86.4 | 151.6 | 334 / 58 | 4,051 | 6,695 MiB |
| `Qwen2.5-VL-3B-Instruct` | `llama.cpp` CUDA `Q4_K_M` + `f16` mmproj | 512×288 | 469.2 / 476.8 | 109.7 | 154.3 | 402 / 55 | 4,055 | 6,691 MiB |
| **`Qwen3-VL-2B-Instruct`** | `llama.cpp` CUDA `Q4_K_M` + `F16` mmproj | 384×216 | **294.7 / 297.5** | **51.0** | **248.1** | 295 / 60 | **2,967** | **7,779 MiB** |
| **`Qwen3-VL-2B-Instruct`** | `llama.cpp` CUDA `Q4_K_M` + `json_schema` | 512×288 | **296.6 / 301.1** | **56.4** | **246.5** | 355 / 58 | **2,971** | **7,775 MiB** |
| **`Qwen3-VL-4B-Instruct`** | `llama.cpp` CUDA `Q4_K_M` + `json_schema` | 384×216 | **497.1 / 499.7** | **79.7** | **121.6** | 295 / 51 | **4,487** | **6,259 MiB** |
| **`Qwen3-VL-4B-Instruct`** | `llama.cpp` CUDA `Q4_K_M` + `json_schema` | 512×288 | **515.4 / 538.7** | **99.7** | **120.3** | 355 / 50 | **4,489** | **6,257 MiB** |

---

## 3. Tactical Reasoning & Off-Center 2D Pointing Quality (`512×288`)

1. **Tactical decision on Frame 30 ("chop birch or oak wood logs", player standing right in front of birch trunk):**
   - `Qwen2.5-VL-3B`: chose `approach_target` (`[500, 500]`).
   - `Qwen3-VL-2B`: chose `approach_target` (`[450, 500]`).
   - **`Qwen3-VL-4B`**: chose **`acquire_resource`** (`"Target is a birch tree ready for chopping"`, `[500, 500]`) — only model that recognized the player was already in chopping range.
2. **Off-center 2D pointing (native `point_2d: [x, y]` in `0..1000`):**
   - **Center birch trunk** (`GT x=365..635, y=100..850`): all 3 hit (`[500, 500]` / `[492, 500]`).
   - **Far-left oak trunk across water** (`GT x=95..165, y=285..470`, center `~[130, 380]`):
     - `Qwen2.5-VL-3B`: `[0, 500]` (**MISS**)
     - `Qwen3-VL-2B`: `[200, 500]` (**MISS**)
     - **`Qwen3-VL-4B`**: **`[100, 300]`** (**DIRECT HIT**)

---

## 4. Conclusions & Recommended S3 / S2 / S1 Split

- **Engine winner:** `llama.cpp` CUDA (`llama-server -ngl 99 -fa on -c 4096`) beats `vLLM FP8` on `batch=1` latency (`469 ms` vs `690 ms` on `Qwen2.5-VL-3B`), uses `1.5 GB` less VRAM, starts in ~2 s (vs ~60 s), and gives zero-overhead `json_schema` constrained decoding.
- **Model winner:** **`Qwen3-VL-4B-Instruct` (`Q4_K_M` + `mmproj-F16`)** at **`512×288`** (`515 ms` mean, `120 tok/s`, `4.49 GB` VRAM -> `6.26 GB` headroom left alongside ROCKET-3 + SAM-2). Only model that passed both in-range tactical judgment and off-center pointing. Keep `Qwen3-VL-2B-Instruct` (`297 ms`, `2.97 GB`) as ultra-fast fallback.
- **Critical implementation detail:** Prompt Qwen3-VL in its native **`point_2d: [x, y]`** (`0..1000`) convention and swap to `[y, x]` in Python before SAM-2 (asking Qwen for Gemini's `[y, x]` degrades off-center pointing).
- **Target 3-layer split:**
  - **S3 (Cloud Strategic, Gemini Flash-Lite):** Tech-tree planning, crafting/equip tool decisions, episodic milestone verification (called only on inventory/milestone/stuck events or every ~15–20 s).
  - **S2 (Local Tactical, `Qwen3-VL-4B-Instruct` via `llama-server`, ~0.5 s):** Quick 1-sentence tactical thinking + subtask/recovery selection (`acquire_resource`, `approach_target`, `back_up`, `turn_left/right`, `look_down`) + native `[x, y]` 2D pointing on `visibility_drop` / `value_drop` / `inventory_gain`.
  - **S1 (Local Visuomotor, `ROCKET-3` + one-shot `SAM-2.1-tiny`, 24+ Hz, `1.5 GB` VRAM):** Low-level control + policy-coupled `visibility`/`value` telemetry.
