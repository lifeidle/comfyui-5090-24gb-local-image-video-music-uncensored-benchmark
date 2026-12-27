# Comparisons

Rows marked **[local]** were measured on this RTX 5090 Laptop 24 GB.
Rows marked **[third-party]** are vendor/community figures recorded during
research (2026-12-24) — they were not re-measured here.

## Quantization: NVFP4 vs INT8 ConvRot vs FP8 / GGUF

### Local measurements

| Comparison | Result |
|---|---|
| Qwen-Image 2512 FP8 50 steps vs + Lightning 4 steps **[local]** | 206.7 s → 12.2 s (17×), same 1328² |
| Qwen-Image 2512 FP8 (cold vs warm) **[local]** | 202.7–296.95 s — VRAM state matters more than steps alone |
| LTX-2.5 12 steps × 121 frames vs 20 steps × 169 frames **[local]** | 260 s vs 681 s, near-identical quality |
| LTX-2.5 1080p (1920×1056) **[local]** | ~10 min/segment → abandoned |
| MiniMax H3 INT8 ConvRot HQ 8 steps **[local]** | 24.1 s (T2V 480×272) / 56.2 s (I2V 864×480) |

### Third-party evidence (recorded 2026-12-24)

| Source | Claim |
|---|---|
| ChatR Labs Qwen-Image 2.1 Omni **[third-party]** | NVFP4 quality drop vs BF16: adult −2.1, anatomy −3.6, SFW −5.3, edit −6.7 points; NVFP4 30 s vs BF16 28 s — not faster, only less VRAM |
| Krea 2 community **[third-party]** | Similarity to reference: INT8 ConvRot 96.2% > GGUF Q8 90.0% > FP8 82.2% > NVFP4 63.7%; speed INT8 ConvRot 3.05 s > NVFP4 3.8 s > BF16 5.56 s. Author deprecated scaled FP8 / NVFP4 |
| MiniMax H3 pruned NVFP4 (coolthor) **[third-party]** | 32 GB card peak 26.9 GiB; 480p 90.6 s (NVFP4 encoder) vs 70.5 s (AWQ encoder) |
| Sulphur-2 distilled NVFP4 (LTX-2.3) **[third-party]** | Author notes NVFP4 mainly saves VRAM; video is compute-bound, so not faster than FP8 |
| H3 INT8 vs NVFP4 error **[third-party, 12-16 research]** | INT8 quality error ~1% < NVFP4 7–9% |

### Takeaway

On 24 GB, **INT8 ConvRot is the quality-first default**; NVFP4 is a VRAM /
download-size tool, not a speed tool, unless the model is Blackwell-native
(e.g. MiniMax H3 pruned NVFP4 layout, FLUX.2 Klein NVFP4). NVFP4 also
requires CUDA 13 + current torch/comfy-kitchen or it falls back to
dequantisation.

## Model families: what won locally

| Task | Winner (local) | Runner-up |
|---|---|---|
| Chinese text rendering | Qwen-Image 2512 FP8 (30-character poster, 202.7 s) | Qwen-Image 2.1 Omni v0.2 INT8 |
| General T2I quality | Qwen-Image 2512 FP8 | FLUX.1-dev FP8 (32.1 s, 1024²) |
| Speed T2I | Qwen-Image 2512 + Lightning (12.2 s) | Z-Image Turbo 8 steps |
| Video + audio joint | LTX-2.5 (NVFP4 / INT8) | MiniMax H3 (8 steps, 24–56 s) |
| Character consistency | MOSS-Image int8 + SnapRef-Moss | — |
| Image → 3D | Hunyuan3D v2.1 (11.4–24.1 s) | — |
| Music | ACE-Step 1.5 XL Turbo (90 s) / YuE2 (167.5 s) | MiniMax Music 3 |

## OpenAI-era note

The built-in ComfyUI-Manager `model-list.json` (562 entries, checked
2026-12-24) contains **zero** uncensored/nsfw/heretic/abliterated entries and
only 2 official NVFP4 LTX entries. Uncensored weights must be downloaded
manually from Hugging Face / Civitai into `models/` — the "Install Models"
list cannot fetch them.
