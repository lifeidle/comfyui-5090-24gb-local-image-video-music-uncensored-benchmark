# ComfyUI 在 RTX 5090 Laptop（24 GB）上 —— 本地最佳模型实测

> 中文首页 · [English homepage](README.md) · 📖 [完整手册（110 KB）](README_EN.md) · 🌐 [交互式站点](index.html)

本页全部内容都在**一台 Windows 笔记本**上跑出来的——RTX 5090 Laptop
（24 GB）、ComfyUI **v0.50.0**、`http://127.0.0.1:8188`。耗时取自本机
`comfyui*.log` 的 `Prompt executed in …`。标 **● 本机实测** 的行是实测；
标 **◐ 第三方** 的行来自厂商/社区数据，未在本机复测。

## 🎯 三张图直接选

### 1. 质量最佳

![质量最佳](assets/zh/pick-quality.svg)

### 2. 速度最佳

![速度最佳](assets/zh/pick-speed.svg)

### 3. 非审查最佳（能力研究）

![非审查最佳](assets/zh/pick-uncensored.svg)

> ⚠ 非审查合并模型继承基座许可，非无条件可商用。ComfyUI-Manager 内置清单
> **0 条**非审查条目，需手动从 Hugging Face / Civitai 下载到 `models/`。

## 📸 本机真实产出

| 图片 | 说明 |
|---|---|
| ![Qwen-Image 2512 vs 2.1 同提示词](assets/shots/cmp_qwen2512_vs_21.jpg) | 中文文字渲染，同提示词、同 1328² |
| ![Qwen-Image 2512 海报](assets/shots/qwen2512_poster.jpg) | Qwen-Image 2512 FP8，50 步 |
| ![FLUX.2 Klein 9B 编辑](assets/shots/flux2klein9b_edit.jpg) | FLUX.2 Klein 9B 编辑 |
| ![视频：一个提示词三条线](assets/shots/cmp_video_3way.jpg) | H3 / LTX / Wan 并排对比 |
| ![SeedVR2 4 倍放大](assets/shots/cmp_seedvr2_4x.jpg) | SeedVR2 3B INT8，768² → 3072² |

## 🆕 最新已验证模型（2026 年 12 月）

| 模型 | 本地文件 | 已验证运行 |
|---|---|---|
| Qwen-Image 2.1 Omni v0.2 INT8 ConvRot | `diffusion_models/qwen-image-2.1-omni-v0.2-INT8-ConvRot-comfy.safetensors`（7.26 GB） | 1024²，35 步，er_sde，CFG 5 — **54.2 s** |
| MiniMax H3 · 10Eros INT8 ConvRot HQ | `diffusion_models/10Eros_Max_H3_FL2VA-INT8-ConvRot-HQ.safetensors`（23.52 GB） | T2V 480×272 **24.1 s** / I2V 864×480 **56.2 s** |
| LTX-2.5 Uncensored v1.1 INT8 | `diffusion_models/ltx25_uncensored_v1.1-int8.safetensors`（21.47 GB） | 768×512，97 帧 — **119.3 s** |
| Qwen-Image 2512 FP8 + Lightning | `qwen_image_2512_fp8_e4m3fn.safetensors` + Lightning LoRA | 1328²，4 步 — **12.2 s**（50 步为 206.7 s） |
| Hunyuan3D v2.1 | `checkpoints/hunyuan_3d_v2.1.safetensors` | 图转 GLB，**11.4–24.1 s** |
| Stable Audio 3 Medium | `checkpoints/stable_audio_3_medium.safetensors` | 环境音提示词 — **约 1.6 s** 每个 |

完整清单（532 GB，92 个权重文件）：[`docs/models.md`](docs/models.md)。

## ⚡ 三条规则

1. **24 GB 上质量优先默认选 INT8 ConvRot。** NVFP4 主要换显存余量，不是提速
   （且必须配 CUDA 13 + 新版 torch/comfy-kitchen）。见
   [`docs/comparisons.md`](docs/comparisons.md)。
2. **蒸馏 / Turbo 变体改变游戏规则** —— Qwen-Image 2512 + Lightning 快 17 倍；
   LTX-2.5 用 12 步 × 121 帧（260 s）替代 20 步 × 169 帧（681 s），画质几乎无差。
3. **动态显存加载让 20 GB+ 模型也能跑** —— MiniMax H3 分阶段约 22 GB 权重，
   仍可在 24 GB 笔记本卡上正常运行。

## 📂 仓库结构

| 路径 | 内容 |
|---|---|
| `workflows/` | 40+ 个 API 格式工作流 JSON（用 `/prompt` 或 `scripts/run_workflow.py` 提交） |
| `data/` | 基准表格、覆盖度审计、下载清单、许可说明 |
| `docs/` | 环境、模型清单、实测结果、对比、升级记录、A/B 方法论 |
| `scripts/` / `tools/` | 下载器、工作流生成器、图表生成器、A/B 指标工具 |
| `assets/` | 选型图（`en/` + `zh/`）与真实产出截图 |
| `samples/` | 输出索引 + 机器生成的模型清单快照 |

## 🚀 快速复现

```bat
:: ComfyUI 已装在 D:/ComfyUI（v0.50.0）
D:/ComfyUI/start_comfyui.bat
:: 用 API 提交工作流 JSON，例如：
D:/aigc/venv/Scripts/python.exe scripts\run_workflow.py workflows\qwen_image_2512_lightning_4steps.json
```

工作流是 API 格式 payload（`{"1": {"class_type": ..., "inputs": {...}}}`），
不是 UI 格式的图。文件内引用的模型名与 [`docs/models.md`](docs/models.md) 一致。

## 📜 历史

ComfyUI **0.43.0 → 0.49.0 → 0.50.0**；2026 年 12 月淘汰约 180 GB 过时模型。
见 [`docs/changelog.md`](docs/changelog.md) 与完整手册 [`README_EN.md`](README_EN.md)。

## 许可

文档与工作流 JSON 仅供参考、按现状提供。模型权重保留各自的许可
（见 `data/licences-and-video-comparison.md` 与 `docs/models.md`），
仓库不分发任何权重文件。
