# Environment

Measured on the machine on 2026-12-27 (values from `nvidia-smi`, ComfyUI
startup logs and the local filesystem).

## Hardware

| Item | Value |
|---|---|
| GPU | NVIDIA GeForce RTX 5090 Laptop GPU |
| VRAM | 24,463 MiB |
| Driver | 621.47 |
| CUDA UMD | 13.5 |
| Compute capability | 12.0 (Blackwell) |
| OS | Windows 11 (64-bit) |
| Power cap observed | 150 W |

## Software

| Item | Value |
|---|---|
| ComfyUI | v0.50.0 (git `908b255d`, "ComfyUI v0.50.0") |
| Install path | `D:\ComfyUI` |
| Service | `http://127.0.0.1:8188` |
| Python | 3.11.9, `D:\aigc\venv\Scripts\python.exe` |
| PyTorch | 2.14.1+cu130 / CUDA 13.0 |
| comfy-kitchen | 0.2.44 (NVFP4 kernels available) |
| Frontend | 1.61.21, aimdo 0.6.2 |

## Custom nodes (installed)

| Node pack | Notes |
|---|---|
| ComfyUI-Manager | Model/node management; `user/__manager` cache |
| ComfyUI-KJNodes | Required triton-windows to silence errors |
| ComfyUI-SnapRef-Moss | Character-reference adapter for MOSS-Image (Apache-2.0) |
| ComfyUI-segment-anything-2 | SAM 2 segmentation |
| comfyui_controlnet_aux | ControlNet preprocessing (CUDAExecutionProvider) |

## Directory layout

```
D:\ComfyUI\                 ComfyUI v0.50.0 (git checkout)
D:\ComfyUI\models  ->       Junction -> D:\models\comfyui-models
D:\models\comfyui-models\   532 GB, 92 weight files (diffusion_models,
                            checkpoints, text_encoders, vae, loras, ...)
D:\ComfyUI\user\workflows\  11 API-format workflow JSONs (copied to ./workflows)
D:\ComfyUI\output\          415 generated files (see ../samples/README.md)
D:\aigc\                    Python venv, generation scripts, download tools
```

> Pitfall recorded during upgrades: a fresh ComfyUI git checkout ships an
> empty `models/` directory that shadows the Junction. After any reinstall,
> delete it and re-create the Junction to `D:\models\comfyui-models`, then
> re-create the 15 empty category folders.

## VRAM behaviour

ComfyUI keeps loaded models cached in VRAM and does not proactively release
them; after image generation `vram_free` was observed at ~3.7 GB. Switching
models triggers automatic offload. For video work, free VRAM first by
stopping other local servers (e.g. the llama-server on port 8082).
Dynamic VRAM loading stages large models (e.g. MiniMax H3, ~22 GB staged)
and swaps them as needed — this is what makes >20 GB weights usable on a
24 GB laptop card.

## Download tooling

`D:\aigc\mtdownload.py` — multi-threaded downloader with resume. ModelScope
reached ~50–70 MB/s (8–12 threads); hf-mirror.com ~2 MB/s. NVFP4 weights are
mostly only on hf-mirror, so those downloads are slow but resumable.
