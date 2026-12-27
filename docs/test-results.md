# Test results

All timings are single-run `Prompt executed in …` values from the local
`D:\ComfyUI\user\comfyui*.log` files (or recorded run scripts) on an RTX 5090
Laptop 24 GB with dynamic VRAM loading. They are indicative, not
benchmark-grade. Dates are local run dates.

## Image generation

| Date | Model | Settings | Output | Time |
|---|---|---|---|---|
| 12-16 | Qwen-Image NVFP4 | 4 steps | `NVFP4_TEST_00001.png` | — (startup check) |
| 12-16 | FLUX.1-dev FP8 | 1024², 20 steps, CFG 1.0 | `flux1_dev_text_to_image` | **32.1 s** |
| 12-16 | Qwen-Image 2512 FP8 | 1328², 50 steps, CFG 4.0 | `qwen_image_2512_text_to_image` | **206.7 s** |
| 12-16 | Qwen-Image 2512 FP8 + Lightning LoRA | 1328², 4 steps, CFG 1.0 | `qwen_image_2512_lightning_4steps` | **12.2 s** |
| 12-16 | Qwen-Image 2512 FP8 (Chinese text poster) | 1328², 50 steps, CFG 4.0, 30 Chinese characters | `p3_acceptance_qwen_text_poster` | **202.7 s** |
| 12-24 | Qwen-Image 2.1 Omni v0.2 INT8 ConvRot | 1024², 35 steps, er_sde, CFG 5 | `VERIFY_QwenOmni_v02_00001_.png` (1.5 MB) | **54.2 s** |
| 12-25 | Qwen-Image 2512 FP8 | 1328² (two runs) | `Qwen-Image-2512_00001_.png` (4.4 MB), `_00002_.png` (8.4 MB) | 296.95 s / 224.43 s |
| 12-25 | Qwen-Image (first frame) | — | `LTX25Test_FirstFrame_Qwen_00001_.png` | 96.05 s |
| 12-25 | FLUX (character refs) | — | `char_male_face`, `char_female_face`, full-body | 28.3–28.6 s each |
| 12-25 | Qwen-Image (reference frames) | — | `cypress_ref`, `ground_texture`, `wheat_reference` | 28.5 s / 42.6 s |
| 12-26 | FLUX.2 (image edit) | — | `blue-dress-woman` chain | 25.1 s per pass |

Notes:

- The Lightning LoRA is the single biggest image speedup measured: 50 → 4
  steps, 206.7 s → 12.2 s (17×) at the same 1328² resolution.
- Qwen-Image 2512's 50-step runs vary (202.7–296.95 s) depending on cold
  start / VRAM state; the 12.2 s Lightning run had the LoRA already warm.
- Qwen-Image 2.1 Omni v0.2 staged QwenImage21TE 8916 MB + QwenImage21
  6920 MB + WanVAE 644 MB in dynamic VRAM and still ran cleanly.

## Video generation

| Date | Model | Settings | Output | Time |
|---|---|---|---|---|
| 12-24 | MiniMax H3 10Eros INT8 ConvRot HQ | 480×272, 8 steps, res_multistep, Heretic NVFP4 encoder | `VERIFY_H3_10Eros_HQ_00001_.mp4` (105 KB, 0.917 s) | **24.1 s** |
| 12-24 | MiniMax H3 10Eros HQ (I2V) | 864×480, 73 frames, 3.04 s, 8 steps | `xianxia_bath_h3.mp4` (812 KB) | **56.2 s** |
| 12-25 | LTX-2.5 Uncensored INT8 | 768×512, 97 frames, 4.04 s, 24 fps, 8 ManualSigmas steps | `ltx25_uncensored_bath.mp4` (1.16 MB) | **119.3 s** |
| 12-25 | LTX-2.5 (NVFP4) | 640×384, 61 frames | `MV_219` segment | ~100 s |
| 12-25 | LTX-2.5 (NVFP4) | 1536×1024, 121 frames, 12 steps | final MV segment | **260 s** |
| 12-25 | LTX-2.5 (NVFP4) | 1536×1024, 169 frames, 20 steps | comparison segment | **681 s** |
| 12-25 | LTX-2.5 (NVFP4) | 1920×1056, 121 frames | 1080p test | ~10 min (abandoned) |
| 12-25 | H3 / LTX chain | 3-frame chains | `H3_01/02/03`, `LTX_01/02/03` | 28.3–62.3 s |
| 12-25 | LTX-2.5 / H3 bath test | — | `LTX25Test_H3_Bath`, `LTX25Test_LTX25_Bath` | 41.1 s / 32.8 s |
| 12-25 | SeedVR2 3B INT8 | upscale/restoration | `seedvr2_after/image_00001_.png` (20.7 MB) | 277.67 s |
| 12-17 | LTX-2.5 NVFP4 (MV) | 1728×736 (21:9), 61 frames/segment, 37 segments | `悲伤女声独唱MV_21x9_720p.mp4` (59 MB, 90 s) | 63 min total |

Notes:

- MiniMax H3 stages MiniMaxH3TE 14955 MB + MiniMaxH3 22272 MB + VideoVAE
  4965 MB + AudioVAE 576 MB — over the card's 24 GB — yet runs via dynamic
  loading with no errors.
- LTX-2.5 at 12 steps × 121 frames matched 20 steps × 169 frames visually
  (260 s vs 681 s). 1080p (1920×1056) was ~10 min per segment and was dropped.
- LTX-2.5's `LTXVSeparateAVLatent` input is `av_latent`; `CreateVideo` needs
  the audio output wired in to get a sound track; `SaveVideo` accepts
  `format="auto"`.

## Audio / music

| Date | Model | Settings | Output | Time |
|---|---|---|---|---|
| 12-16 | ACE-Step 1.5 XL Turbo | 90 s, 48 kHz stereo | `悲伤女声独唱.mp3` (2.4 MB) | batch |
| 12-16 | ACE-Step 1.5 XL Turbo | 37 segments × 21:9 | 90 s MV | (see video) |
| 12-17 | ACE-Step + YuE2 | 3 lyric sets × 2 models, 90 s each | `爬山MV\歌曲候选` (6 files) | batch |
| 12-17 | ACE-Step + YuE2 | 3 poetic sets × 2 models, 90 s each | `爬山MV\诗意歌曲候选` (6 files) | batch |
| 12-17 | YuE2 3B INT8 ConvRot | 200 s requested, 40 steps, dpm_2 | `Final_ShanYue_YuE_00001.mp3` (167.48 s, 4.7 MB) | full song |
| 12-25 | ACE-Step (nocturne) | — | `music_nocturne_cand1/cand2_00001.mp3` (3.8 MB each) | 30.63 s / 5.81 s |
| 12-26 | Stable Audio 3 Medium | ambience prompts | `ambience/river-near`, `river-far`, `willow-wind`, `birds`, `crowd-distant`, `rowing` (~1.2 MB each) | **1.60 s** each |

Notes:

- `TextEncodeAceStepAudio1.5` needs `tags` / `lyrics` / `bpm` / `language`
  as separate parameters; `SaveAudioMP3` (audio + filename_prefix + quality)
  is the reliable save path, not `SaveAudioAdvanced`.
- `EmptyYuE2LatentAudio.seconds` must be wired from
  `YuE2GenerateMusic` output — hard-coding it errors with
  "YuE2 latent duration must match".
- Stable Audio 3 Medium ambience prompts ran in ~1.6 s each (StableAudio3
  2771 MB + SA3AudioVAE 3243 MB staged).

## 3D generation

| Date | Model | Settings | Output | Time |
|---|---|---|---|---|
| 12-26 | Hunyuan3D v2.1 | image → GLB, 19 subjects | `output/3d/*.glb` (0.35–9.6 MB) + `output/ref/*.png` | **11.4–24.1 s** per pair |
| 12-26 | Hunyuan3D v2.1 (FLUX.2 edit chain) | flux edit (25.1 s) → 3D | `fishing-woman_00001..00007_.glb` | 25.1 s + 11.4–12.4 s |

Notes:

- The 12-26 run chained a FLUX.2 edit (25.07–25.31 s, FluxClipModel_ 4777 MB
  + Flux 11350 MB staged) into Hunyuan3D v2.1 (Dinov2Model 577 MB +
  Hunyuan3Dv2_1 5818 MB + ShapeVAE 624 MB staged), producing GLBs in
  11.42–24.11 s. 19 subjects were generated (dogs, people, scenes).

## Character consistency (SnapRef-Moss)

| Date | Pipeline | Result |
|---|---|---|
| 12-17 | MOSS-Image int8 + SnapRef-Moss PRE1 (fidelity 0.85), 1536×1024 | 30 scene images, face locked; ~10 min for 30 |
| 12-17 | SnapRef-Moss, 20 hiking scenes | 20 images, front-face detail verified |
| 12-17 | SnapRef-Moss, 25 xianxia scenes | 28 images total; 2 had blue-light artefacts (skipped in video) |

Note: SnapRef only supports MOSS-Image bf16/int8 — not NVFP4. MOSS int8
single image took ~72 s in the initial test.

## Final MV deliverable (2026-12-17)

- Song: YuE2, 《山月照归人》, 167.48 s.
- 34 LTX-2.5 segments (12 steps × 121 frames, 1536×1024), 29 generated in a
  7200 s run (~5.04 s each = 146 s); assembled with loop cover to 167.48 s.
- Lyrics burned in via ASS (SimSun, fade in/out), ffmpeg libass.
- Output: `C:\Users\chenhua\Desktop\video\output\山月照归人_MV_古装仙侠.mp4`
  (167.5 s, 1536×1024, H264+AAC, 137 MB). 5-frame check passed.
