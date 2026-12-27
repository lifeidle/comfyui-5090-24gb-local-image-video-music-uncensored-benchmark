# RTX 5090 Laptop（24 GB）上的 ComfyUI —— MiniMax H3 · Qwen-Image · Wan 2.2

> 中文版 · [English README](README.md)

一份真实的单机测试记录：在一台 **Windows 笔记本（RTX 5090 24 GB 显存）** 上跑
ComfyUI 的全部实测数据——耗时、模型清单、工作流 JSON、升级历史——全部取自本机
日志与实际产出，不是营销页面的数字。凡是来自厂商或社区的第三方数据，文档里都
会明确标注来源。

## 仓库里有什么

| 路径 | 内容 |
|---|---|
| `workflows/` | 从 `D:\ComfyUI\user\workflows` 原样拷贝的 API 格式工作流 JSON（可用 `/prompt` 或 `run_workflow.py` 提交） |
| `docs/environment.md` | 硬件、系统、Python/torch、ComfyUI 版本、自定义节点、目录结构 |
| `docs/models.md` | 各模型家族清单、量化方式、显存占用、许可 |
| `docs/test-results.md` | 实测运行记录：图像、视频、音频、3D，耗时均取自 `comfyui*.log` |
| `docs/comparisons.md` | 量化与模型对比（本机实测 vs 第三方数据分开标注） |
| `docs/changelog.md` | ComfyUI 与模型升级历史（0.43.0 → 0.49.0 → 0.50.0） |
| `samples/` | 本机输出索引 + 机器生成的模型清单快照 |

样张媒体（PNG/MP4/MP3/GLB）保留在本机磁盘，仓库只放工作流、文档与清单，
以便复现整套配置。本机 `output` 目录共 415 个文件，见 `samples/README.md`。

## 硬件与运行环境（实测）

- **显卡：** NVIDIA GeForce RTX 5090 Laptop GPU，24,463 MiB 显存，驱动 621.47，
  CUDA UMD 13.5（Blackwell，计算能力 12.0）
- **ComfyUI：** v0.50.0，位于 `D:\ComfyUI`，监听 `http://127.0.0.1:8188`
- **Python：** `D:\aigc\venv` 内 3.11.9（torch 2.14.1+cu130 / CUDA 13.0）
- **模型：** `D:\models\comfyui-models`（`D:\ComfyUI\models` 的 Junction），
  532 GB，92 个权重文件
- **自定义节点：** ComfyUI-Manager、ComfyUI-KJNodes、ComfyUI-SnapRef-Moss、
  ComfyUI-segment-anything-2、comfyui_controlnet_aux

## 头条实测结果（取自日志）

| 任务 | 模型 | 参数 | 用时 |
|---|---|---|---|
| 文生图 1328² | Qwen-Image 2512 FP8 | 50 步，CFG 4.0 | **206.7 s** |
| 文生图 1328² | Qwen-Image 2512 FP8 + Lightning LoRA | 4 步，CFG 1.0 | **12.2 s**（快 17 倍） |
| 文生图 1024² | FLUX.1-dev FP8 | 20 步，CFG 1.0 | 32.1 s |
| 文生图 1024² | Qwen-Image 2.1 Omni v0.2 INT8 ConvRot | 35 步，er_sde，CFG 5 | 54.2 s |
| 图生视频 864×480 | MiniMax H3（10Eros INT8 ConvRot HQ） | 8 步，res_multistep | 56.2 s |
| 文生视频 480×272 | MiniMax H3（10Eros INT8 ConvRot HQ） | 8 步 | 24.1 s |
| 文生视频 768×512 | LTX-2.5 Uncensored INT8 | 8 步 ManualSigmas | 119.3 s |
| 图转 3D（GLB） | Hunyuan3D v2.1 | 单次 | 11.4–24.1 s |
| 歌曲 90 s / 48 kHz | ACE-Step 1.5 XL Turbo | — | 批量生成 |
| 歌曲 167.5 s | YuE2 3B INT8 ConvRot | 40 步，dpm_2 | 全曲生成 |

完整表格、注意事项与日志出处见 [`docs/test-results.md`](docs/test-results.md)。

## 核心结论

1. **24 GB 上质量优先默认选 INT8 ConvRot。** 本机实测它在保真度上普遍优于
   NVFP4（有时也更快）；NVFP4 主要换来显存余量。见
   [`docs/comparisons.md`](docs/comparisons.md)。
2. **蒸馏 / Turbo 变体改变游戏规则。** Qwen-Image 2512 + Lightning 从 50 步降到
   4 步，快 17 倍；LTX-2.5 用 12 步 × 121 帧 260 s，替代 20 步 × 169 帧的
   681 s，画质几乎无差。
3. **动态显存加载让 20 GB+ 模型也能跑。** MiniMax H3 峰值分阶段约 22 GB 权重，
   靠卸载/回载在 24 GB 笔记本卡上正常运行。
4. **NVFP4 必须配 CUDA 13 + 新版 torch/comfy-kitchen**，否则回退反量化，
   可能比 FP8 还慢。

## 快速复现

```bat
:: 启动 ComfyUI（已装在 D:\ComfyUI）
D:\ComfyUI\start_comfyui.bat
:: 用 API 提交工作流 JSON，例如：
D:\aigc\venv\Scripts\python.exe D:\aigc\run_workflow.py workflows\qwen_image_2512_lightning_4steps.json
```

`workflows/` 里的全部文件都是 API 格式 payload
（`{"1": {"class_type": ..., "inputs": {...}}}`），不是 UI 格式的图。
文件内引用的模型文件名与 `docs/models.md` 的本地清单一一对应。

## 范围与诚实说明

- 耗时均为本机日志中单次运行的 `Prompt executed in …` 数值，笔记本 GPU +
  动态显存加载环境，仅供参考，不是基准测试级数据。
- 部分对比数据来自厂商/社区（文档中已标注），只有标「本机」的行是实测。
- 去审查（uncensored）模型仅在本机做能力研究；仓库只记录模型名、量化方式、
  参数与耗时，不包含相关提示词或生成媒体。

## 许可

本仓库的文档与工作流 JSON 仅供参考、按现状提供。模型权重保留各自的许可
（见 `docs/models.md`），仓库不分发任何权重文件。
