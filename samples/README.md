# Samples index

Generated media lives on the local disk (`D:\ComfyUI\output`, 415 files);
this folder indexes what was produced and when, so the results in
`../docs/test-results.md` can be traced back. No media is committed here.

## By date

### 2026-12-26 — 3D + ambience

- `output/3d/*.glb` (19 files, 0.35–9.6 MB) and `output/ref/*.png`:
  Hunyuan3D v2.1 image→GLB, chained from FLUX.2 edits (25.1 s) and 3D
  passes (11.4–24.1 s). Subjects: dogs, people, scenes, `fishing-woman`
  chain ×7.
- `output/ambience/*.mp3` (6 files, ~1.2 MB): Stable Audio 3 Medium —
  river-near, river-far, willow-wind, birds, crowd-distant, rowing
  (~1.6 s each).

### 2026-12-25 — video / image / audio

- `output/H3_01..03_*.mp4`, `output/LTX_01..03_*.mp4`: chain tests
  (28.3–62.3 s).
- `output/LTX25Test_*`: LTX-2.5 / H3 bath tests + Qwen first frame.
- `output/Qwen-Image-2512_00001_.png` (4.4 MB) and `_00002_.png`
  (8.4 MB), `cypress_ref`, `ground_texture`, `wheat_reference`,
  `char_male/female_*` (FLUX refs).
- `output/audio/music_nocturne_cand1/cand2_00001.mp3` (3.8 MB each).
- `output/video/ComfyUI_00001_.mp4`, `_00002_.mp4`.
- `output/seedvr2_after/image_00001_.png` (20.7 MB) — SeedVR2 3B INT8.

### 2026-12-24 — model verification

- `output/model_gallery/verify__VERIFY_QwenOmni_v02_00001_.png` (1.5 MB,
  54.2 s), `verify__VERIFY_H3_10Eros_HQ_00001_.mp4` (105 KB, 24.1 s).
- `xianxia_bath_qwen.png` (1024×576, 24.1 s) → `xianxia_bath_h3.mp4`
  (864×480, 73 frames, 56.2 s).
- `ltx25_uncensored_bath.mp4` (768×512, 97 frames, 119.3 s).

### 2026-12-16 → 2026-12-17 — MV production

- `Desktop\video\output\悲伤女声独唱MV_21x9_720p.mp4` (1728×736, 90 s,
  59 MB) — 37 LTX-2.5 segments, 63 min.
- `Desktop\video\output\山月照归人_MV_古装仙侠.mp4` (1536×1024, 167.5 s,
  137 MB) — YuE2 song + 29 LTX-2.5 segments + ASS lyrics.
- `Desktop\video\output\第1轮候选\` — 10 ACE-Step songs + 10 cast images,
  SnapRef-Moss 30 scene images.
- `Desktop\video\output\爬山MV\` — poetic lyrics, 6 ACE/YuE2 songs, 20
  hiking cast images.

## Machine snapshot

- `model_inventory_snapshot.json` — generated 2026-12-27 from
  `D:\models\comfyui-models`: 92 weight files with category, size (GB)
  and last-modified date.
