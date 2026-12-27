# ComfyUI on RTX 5090 Laptop (24 GB) — MiniMax H3 · Qwen-Image · Wan 2.2

> English (default) · [中文版 README](README.zh-CN.md)

A real-world, single-machine test log for running ComfyUI on a **laptop RTX 5090
(24 GB VRAM)**. Everything here — timings, model inventory, workflow JSONs,
upgrade history — is taken from an actual Windows workstation, not from
marketing pages. Where a number comes from a third party (vendor or community
benchmark), it is labelled as such.

## What this repo contains

| Path | Contents |
|---|---|
| `workflows/` | API-format workflow JSONs copied verbatim from `D:\ComfyUI\user\workflows` (submit with `/prompt` or `run_workflow.py`) |
| `docs/environment.md` | Hardware, OS, Python/torch, ComfyUI version, custom nodes, directory layout |
| `docs/models.md` | Model inventory by family, quantization, VRAM notes, licences |
| `docs/test-results.md` | Measured runs: images, video, audio, 3D — with timings from `comfyui*.log` |
| `docs/comparisons.md` | Quantization and model comparisons (local measurements vs third-party data) |
| `docs/changelog.md` | ComfyUI and model upgrade history (0.43.0 → 0.49.0 → 0.50.0) |
| `samples/` | Index of local outputs + a machine-generated model inventory snapshot |

Sample media (PNG/MP4/MP3/GLB) stays on the local disk — this repo holds the
workflows, docs and inventory so the setup can be reproduced. The output
folders on the machine total 415 files (see `samples/README.md`).

## Hardware & runtime (measured)

- **GPU:** NVIDIA GeForce RTX 5090 Laptop GPU, 24,463 MiB VRAM, driver 621.47,
  CUDA UMD 13.5 (Blackwell, compute capability 12.0)
- **ComfyUI:** v0.50.0, `D:\ComfyUI`, listening on `http://127.0.0.1:8188`
- **Python:** 3.11.9 in `D:\aigc\venv` (torch 2.14.1+cu130 / CUDA 13.0)
- **Models:** `D:\models\comfyui-models` (junction from `D:\ComfyUI\models`),
  532 GB, 92 weight files
- **Custom nodes:** ComfyUI-Manager, ComfyUI-KJNodes, ComfyUI-SnapRef-Moss,
  ComfyUI-segment-anything-2, comfyui_controlnet_aux

## Headline results (local, from logs)

| Task | Model | Settings | Time |
|---|---|---|---|
| Text → image, 1328² | Qwen-Image 2512 FP8 | 50 steps, CFG 4.0 | **206.7 s** |
| Text → image, 1328² | Qwen-Image 2512 FP8 + Lightning LoRA | 4 steps, CFG 1.0 | **12.2 s** (17× faster) |
| Text → image, 1024² | FLUX.1-dev FP8 | 20 steps, CFG 1.0 | 32.1 s |
| Text → image, 1024² | Qwen-Image 2.1 Omni v0.2 INT8 ConvRot | 35 steps, er_sde, CFG 5 | 54.2 s |
| Image → video, 864×480 | MiniMax H3 (10Eros INT8 ConvRot HQ) | 8 steps, res_multistep | 56.2 s |
| Text → video, 480×272 | MiniMax H3 (10Eros INT8 ConvRot HQ) | 8 steps | 24.1 s |
| Text → video, 768×512 | LTX-2.5 Uncensored INT8 | 8 ManualSigmas steps | 119.3 s |
| Image → 3D (GLB) | Hunyuan3D v2.1 | single pass | 11.4–24.1 s |
| Song, 90 s / 48 kHz | ACE-Step 1.5 XL Turbo | — | batch-generated |
| Song, 167.5 s | YuE2 3B INT8 ConvRot | 40 steps, dpm_2 | full-length song |

Full tables, caveats and the source log lines are in
[`docs/test-results.md`](docs/test-results.md).

## Key findings

1. **INT8 ConvRot is the quality-first default on 24 GB.** On this card it
   routinely beats NVFP4 on fidelity (and sometimes speed); NVFP4 mainly buys
   VRAM headroom. See [`docs/comparisons.md`](docs/comparisons.md).
2. **Distilled / Turbo variants change the game.** Qwen-Image 2512 + Lightning
   drops 50 steps to 4 with a 17× speedup; LTX-2.5 at 12 steps × 121 frames
   took 260 s vs 681 s for 20 steps × 169 frames at near-identical quality.
3. **Dynamic VRAM loading makes 20 GB+ models usable.** MiniMax H3 stages
   ~22 GB of weights and still runs on a 24 GB laptop card via offload.
4. **NVFP4 needs CUDA 13 + current torch/comfy-kitchen**, otherwise it falls
   back to dequantisation and can be slower than FP8.

## Quick start (reproduce a workflow)

```bat
:: start ComfyUI (already installed at D:\ComfyUI)
D:\ComfyUI\start_comfyui.bat
:: then submit a workflow JSON via the API, e.g.
D:\aigc\venv\Scripts\python.exe D:\aigc\run_workflow.py workflows\qwen_image_2512_lightning_4steps.json
```

All workflows in `workflows/` are API-format payloads
(`{"1": {"class_type": ..., "inputs": {...}}}`), not UI-format graphs.
Model file names referenced inside them match the local inventory in
`docs/models.md`.

## Scope & honesty notes

- Timings are single-run `Prompt executed in …` values from local logs, on a
  laptop GPU with dynamic VRAM loading. Treat them as indicative, not
  benchmark-grade.
- Some comparisons are vendor/community numbers (marked in the docs); only the
  "Local" rows were measured on this machine.
- Uncensored / adult-adjacent model testing was done for capability research
  on a private machine; this repo documents only model names, quantization,
  parameters and timings — no prompts or generated media of that kind.

## License

Documentation and workflow JSONs in this repo are provided as-is for
reference. Model weights keep their own licences (see `docs/models.md`);
nothing in this repo redistributes weights.
