# Upgrade & change log

## 2026-12-27 — This repo

- Created `comfyui-5090` as a fresh documentation repo (English default
  README + Chinese README).
- Copied 11 API-format workflow JSONs from `D:\ComfyUI\user\workflows`.
- Consolidated local test evidence into `docs/` (environment, models,
  test-results, comparisons) from `comfyui*.log` and prior session logs.
- Model inventory snapshot: `samples/model_inventory_snapshot.json`
  (532 GB, 92 files).

## 2026-12-25 → 2026-12-26 — ComfyUI v0.50.0

- Upgraded ComfyUI to **v0.50.0** (git `908b255d`); service on 8188.
- LTX-2.5 Uncensored v1.1 INT8 suite landed (21.47 GB DiT + Gemma4 INT8
  encoder 13.16 GB + video/audio VAEs) and verified: 768×512, 97 frames,
  4.04 s, 119.3 s.
- MiniMax H3 (10Eros INT8 ConvRot HQ) + Heretic NVFP4 encoder verified:
  24.1 s (T2V) / 56.2 s (I2V).
- Qwen-Image 2.1 Omni v0.2 INT8 ConvRot verified: 54.2 s at 1024².
- Stable Audio 3 Medium ambience batch (6 prompts, ~1.6 s each).
- Hunyuan3D v2.1 image→GLB batch: 19 subjects, 11.4–24.1 s each, chained
  from FLUX.2 edits.
- MCP: wrote `~/.workbuddy/mcp.json` for `comfy-mcp` 0.14.0
  (`D:\aigc\venv\Scripts\comfy-mcp.exe`) and `mcp-for-blender` 1.30.0;
  Blender 5.3.1 addon v2.11 on port 9876. Requires Trust/enable or a new
  session to take effect.
- Policy confirmed: local-first generation (ComfyUI + Blender) before any
  paid online services; confirm before spending.

## 2026-12-24 — Uncensored / NVFP4 model research

- Audited ComfyUI-Manager `model-list.json` (562 entries): 0 uncensored
  entries; only 2 official NVFP4 LTX entries.
- Researched 24 GB-capable uncensored NVFP4 options on Hugging Face:
  Qwen-Image 2.1 Turbo/Omni, Krea 2, MiniMax H3, LTX-2.5, Sulphur-2.
- Quality-first conclusion: image INT8 ConvRot / GGUF Q8_0; video MiniMax
  H3 INT8 ConvRot HQ / LTX-2.5 uncensored GGUF Q8_0 or FP8; NVFP4 mainly
  for text encoders (VRAM headroom) or light speed tiers.
- Built an HTML model gallery (`Desktop\video\output\model_gallery`) with
  20 real sample thumbnails / video frames.

## 2026-12-16 → 2026-12-17 — ComfyUI v0.49.0 upgrade & MV production

- Upgraded ComfyUI **0.43.0 → 0.49.0** by exporting v0.49.0 from local git
  objects (no network download); migrated 4 plugins + 11 workflows.
- comfy-kitchen 0.2.44 (NVFP4 kernels), triton-windows installed.
- Downloaded 7 new models (~180 GB of old models moved to Recycle Bin):
  ACE Music v1 Flash, Qwen-Image NVFP4, FLUX.2 Klein 9B BF16, Wan 2.2 I2V
  NVFP4 high/low, MiniMax H3 NVFP4, Qwen3 8B FP4 mixed.
- Second round: LTX-2.5 full suite (NVFP4 DiT 18.7 GB + Gemma4 INT8 15.4 GB
  + VAEs), MOSS-Image SFT NVFP4/int8, Qwen-Image 2.1.
- Produced MVs end-to-end locally: LTX-2.5 + ACE-Step 1.5 / YuE2,
  SnapRef-Moss character locking, 21:9 1728×736 37-segment MV and the
  final 167.5 s 《山月照归人》 xianxia MV (1536×1024, ASS lyrics).
- Built `D:\aigc\mtdownload.py` multi-threaded downloader
  (ModelScope 50–70 MB/s; hf-mirror ~2 MB/s).

## Earlier (pre-2026-12-16)

- Initial ComfyUI setup at `D:\ComfyUI`, `models` Junction to
  `D:\models\comfyui-models`, Python venv `D:\aigc\venv` (torch
  2.14.1+cu130 / CUDA 13.0), RTX 5090 Laptop 24 GB.
- P3 acceptance workflows: FLUX.1-dev FP8, Qwen-Image 2512 FP8 and
  Lightning 4-step, Chinese-text poster acceptance (30 characters).
