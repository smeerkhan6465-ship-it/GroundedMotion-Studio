# GroundedMotion Studio

GroundedMotion Studio is an upgraded, validation-first successor to the uploaded mobile explainer-reel skill.
It preserves the original Python/Pillow-based reel engine, fonts, SFX, reusable plates/props, templates and example,
while adding strict visual-truth rules, a scene-manifest contract, automated structural preflight and final-video QC.

## What's new

- New name and clearer identity: **GroundedMotion Studio**.
- Validation-first workflow: factual review → scene contract → preflight → proxy preview → visual critique → final render.
- Explicit 2D/3D object contracts for dimensions, units, origin, local axes, front/up direction, placement, depth, support and allowed crop.
- Automated manifest validator: catches missing assets, duplicate IDs, out-of-frame placements, invalid timing, missing visual intent, invalid 3D axes/dimensions and more.
- Basic final-video QC script using `ffprobe`/`ffmpeg` if installed.
- Stronger rules for physics, scientific accuracy, material realism, continuity, narration sync and sound design.
- Optional Three.js/code-built 3D assets when they improve correctness or controllability; no unnecessary 3D.
- Proxy-first rendering and incremental revalidation to reduce wasted render time.
- Honest PASS/FAIL/WARNING/UNVERIFIED reporting; a clean script run is not proof of visual correctness.

## Quick start

1. Read `SKILL.md` and `references/VALIDATION_PIPELINE.md`.
2. Create a project using the included templates and starter project.
3. Fill `SCENE_MANIFEST.json` using `templates/SCENE_MANIFEST_TEMPLATE.json`.
4. Run:

   ```bash
   python scripts/validate_scene_manifest.py path/to/SCENE_MANIFEST.json --report path/to/qc/manifest_report.json
   ```

5. Render low-resolution scene previews and inspect them. Do not skip visual inspection.
6. After final export, run:

   ```bash
   python scripts/qc_video.py path/to/final.mp4 --report path/to/qc/video_report.json
   ```

The original engine remains in `scripts/mm_engine.py`; the original example and reusable assets remain available.

## Important limitation

Automated validation can catch measurable structural problems but cannot guarantee semantic truth, realistic appearance,
correct physical behaviour or perfect object placement. The skill therefore requires rendered-frame inspection and
normal-speed playback before delivery.
