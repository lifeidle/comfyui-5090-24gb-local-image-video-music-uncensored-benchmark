# Model inventory

Snapshot of `D:\models\comfyui-models` on 2026-12-27: **532 GB, 92 weight
files** (27 diffusion_models, 5 checkpoints, 28 text_encoders, 19 VAE,
8 LoRA, plus latent upscalers). The machine-generated snapshot with exact
sizes and dates is in `../samples/model_inventory_snapshot.json`.

## Image generation

| Model | Local file(s) | Quantization | Notes |
|---|---|---|---|
| Qwen-Image 2512 | `qwen_image_2512_fp8_e4m3fn.safetensors` (20 GB) | FP8 e4m3fn | 50-step baseline; + Lightning LoRA → 4 steps |
| Qwen-Image 2512 Lightning | `loras/Qwen-Image-2512-Lightning-4steps-V1.0-fp32.safetensors` (1.6 GB) | FP32 LoRA | strength 1.0, 4 steps, CFG 1.0 |
| Qwen-Image 2.1 Omni v0.2 | `qwen-image-2.1-omni-v0.2-INT8-ConvRot-comfy.safetensors` (7.26 GB) | INT8 ConvRot | 649 keys; verified 54.2 s at 1024² |
| Qwen-Image NVFP4 | `qwen_image_nvfp4.safetensors` (19 GB) | NVFP4 | Official repo; `qwen_image_2.1_nvfp4` download incomplete (`.parts` only) |
| FLUX.1-dev | `checkpoints/flux1-dev-fp8.safetensors` (17 GB) | FP8 | All-in-one checkpoint |
| FLUX.2 Klein 9B | `flux2-klein-9b-bf16.safetensors` (17 GB) | BF16 | Quality-first; NVFP4 variant in `workflows/` expects `flux2-klein-9b-nvfp4.safetensors` |
| FLUX.2 Klein 4B | `flux-2-klein-4b-fp8.safetensors` (3.8 GB) | FP8 | Fast edit model |
| Z-Image Turbo | `z_image_turbo_int8_convrot.safetensors` (5.8 GB) / `z_image_turbo_nvfp4.safetensors` (4.2 GB) | INT8 ConvRot / NVFP4 | 8 steps, CFG 1.0, res_multistep |
| MOSS-Image SFT | `moss_image_sft_int8_convrot.safetensors` (5.1 GB) / `moss_image_sft_nvfp4.safetensors` (4.2 GB) | INT8 ConvRot / NVFP4 | SnapRef only supports int8/bf16, not NVFP4 |
| PixelDiT 1300M | `pixeldit_1300m_1024px_bf16.safetensors` (2.5 GB) | BF16 | Lightweight 1024px model |
| SeedVR2 3B | `seedvr2_3b_int8_convrot.safetensors` (3.3 GB) | INT8 ConvRot | Upscaling / restoration |

## Video generation

| Model | Local file(s) | Quantization | Notes |
|---|---|---|---|
| MiniMax H3 (pruned) | `minimax_h3_fl2va_pruned_int8_convrot.safetensors` (20 GB) | INT8 ConvRot | FL2VA, 8 steps, res_multistep |
| MiniMax H3 NVFP4 | `minimax_h3_fl2va_pruned_nvfp4_convrot_int8.safetensors` (19 GB) | NVFP4 + INT8 | Blackwell layout |
| MiniMax H3 10Eros HQ | `10Eros_Max_H3_FL2VA-INT8-ConvRot-HQ.safetensors` (23.52 GB) | INT8 ConvRot | 822 keys; verified 24.1 s (T2V) / 56.2 s (I2V) |
| Wan 2.2 TI2V 5B | `wan2.2_ti2v_5B_fp16.safetensors` (9.4 GB) | FP16 | Text/image-to-video |
| Wan 2.2 I2V 14B | `wan2.2_i2v_high_noise_14B_nvfp4.safetensors` + `wan2.2_i2v_low_noise_14B_nvfp4.safetensors` (8.3 GB each) | NVFP4 | Dual high/low noise |
| Wan 2.2 Animate 14B | `wan2.2_animate_14B_int8_convrot.safetensors` (18 GB) | INT8 ConvRot | Animation / relight LoRA available |
| LTX-2.5 Distilled | `ltx-2.5-22b-distilled-nvfp4.safetensors` (18 GB) | NVFP4 | Joint audio+video |
| LTX-2.5 Uncensored v1.1 | `ltx25_uncensored_v1.1-int8.safetensors` (21.47 GB) | INT8 | 5789 tensors; verified 119.3 s at 768×512 |
| HunyuanVideo 1.5 | `hunyuanvideo1.5_480p_t2v_fp16.safetensors` (16 GB) | FP16 | 480p 4-step / 720p 50-step templates |
| Hunyuan3D v2.1 | `checkpoints/hunyuan_3d_v2.1.safetensors` (6.9 GB) | — | Image → GLB, 11.4–24.1 s |
| Kandinsky 5 Lite | `kandinsky5lite_t2v_sft_5s.safetensors` (4.3 GB) | — | 5 s T2V |

## Audio / music

| Model | Local file(s) | Quantization | Notes |
|---|---|---|---|
| ACE-Step 1.5 XL Turbo | `acestep_v1.5_xl_turbo_bf16.safetensors` (9.3 GB) / `acestep_v1.5_turbo.safetensors` (4.5 GB) | BF16 | 90 s, 48 kHz songs |
| ACE Music v1 Flash | `checkpoints/ace_music_v1_flash_int8_convrot.safetensors` (6.92 GB) | INT8 ConvRot | Needs ComfyUI 0.49.0+ |
| MiniMax Music 3 | `minimax_music3_dit_int8_convrot.safetensors` (2.4 GB) + text encoder (8.6 GB) | INT8 ConvRot | — |
| YuE2 3B | `checkpoints/yue2_3b_int8_convrot.safetensors` (3.7 GB) | INT8 ConvRot | 167.5 s full song verified |
| Stable Audio 3 Medium | `checkpoints/stable_audio_3_medium.safetensors` (8.6 GB) | — | Ambience: river, birds, wind, crowd (~1.6 s prompts) |

## Text encoders & VAEs (selected)

- **Qwen3-VL 32B Heretic MiniMax H3 NVFP4** — `qwen3vl_32b_heretic_minimax_h3_nvfp4.safetensors` (15.68 GB, 1954 keys); also the AWQ variant (15 GB).
- **Gemma4 12B LTX-2.5 Uncensored INT8** — `gemma4_12b_ltx25_uncensored-int8.safetensors` (13.16 GB, 1016 tensors); official NVFP4 variant `gemma4-12b-with-proj-ltx-2.5-int8-convrot` (15 GB).
- **Qwen2.5-VL 7B FP8 scaled** (8.8 GB) — Qwen-Image / HunyuanVideo 1.5.
- **Qwen3 4B / 8B** — FLUX.2 / Z-Image (FP4 mixed, FP8 mixed variants).
- **VAEs:** MiniMax H3 video (4.9 GB) + audio (578 MB); LTX-2.5 video (1.4 GB) + audio (348 MB) and uncensored variants; Wan 2.2 (1.4 GB); Qwen-Image (243 MB / 2.1 BF16 645 MB); Flux2 VAE (321 MB).

## Licences (as recorded during research)

- Apache-2.0: Qwen-Image 2512 / FLUX.2 Klein 4B / Z-Image Turbo / MOSS-Image,
  SnapRef-Moss, ACE-Step 1.5 (MIT), YuE2 code (weights CC BY-NC 4.0).
- Qwen-Image 2.1: Qwen Research License (non-commercial).
- LTX-2.5: free for entities under US$10M revenue, with AI labelling /
  watermarking required and no competing-product use.
- Uncensored merges inherit the base model's licence; they are not
  unconditionally commercial.

## Not present / incomplete

- `qwen_image_2.1_nvfp4.safetensors` — only `.parts` (4.0 GB) + `.meta`
  remained after an interrupted download.
- `flux2-klein-9b-nvfp4.safetensors` referenced by
  `workflows/NEW_flux2_klein_9b_nvfp4_edit.json` is not yet on disk.
- `hunyuanvideo1.5_720p_t2v_fp16.safetensors` referenced by
  `workflows/NEW_hv15_t2v_720p_50step.json` is not yet on disk (only 480p).
