---
name: groundedmotion-studio
description: >-
  Produces polished, believable, cinematic 9:16 Hindi/Hinglish science, explainer, myth-buster and story reels.
  Uses tactile editorial sets, realistic layered props, accurate diagrams and optional code-built Three.js 3D assets.
  Enforces a validation-first workflow: every scene must pass factual, geometry, orientation, scale, placement,
  framing, animation, continuity, audio-sync and render checks before final export. Includes automated preflight,
  frame analysis, contact sheets and human-in-the-loop visual QA. Suitable for phone-led AI workflows and,
  when available, local GPU rendering. Use when the user asks for grounded cinematic explainer reels or this skill.
---

# GroundedMotion Studio

**A validation-first production skill for physically believable, visually clear short-form videos.**

The goal is not to imitate a creator frame-for-frame. Build original, premium editorial visuals that feel photographed,
filmed or deliberately constructed: tactile surfaces, convincing light, real-world proportions, coherent movement,
and visuals that explain the narration correctly.

## Non-negotiable production contract

1. **Correct before beautiful.** Scientific, mechanical, electrical, anatomical, historical and numerical claims must be checked before visual design. Never invent a mechanism to make a scene look dramatic.
2. **No unverified final scene.** A scene is a draft until its scene manifest, rendered stills, animation preview and audio timing pass the gates in `references/VALIDATION_PIPELINE.md`.
3. **No visual nonsense.** No floating objects without a stated reason, impossible connections, reversed polarity, wrong orientation, broken anatomy, impossible gravity, incorrect scale, clipping, accidental cropping, intersecting geometry, z-fighting, or props teleporting between shots.
4. **Narration-to-picture contract.** Every important spoken claim must have a corresponding visual action or evidence. A pretty shot that explains the wrong thing is a failure.
5. **Use 3D only when it adds control or truth.** Use Three.js or another suitable code-based 3D method for mechanisms, anatomy, scientific models, repeatable states, camera paths and physically constrained motion. Use a well-composed realistic image or 2D layered scene when that is clearer, faster and equally accurate.
6. **AI must critique its own work.** The agent must actively inspect previews and report detected issues. Never claim a check passed just because code ran without an exception.
7. **Fail closed.** Any unresolved critical error blocks final render/export. If the environment cannot verify a property, label it `UNVERIFIED`; do not silently mark it passed.
8. **Be efficient, not careless.** Reuse approved assets, render low-resolution previews first, cache unchanged assets, validate only changed scenes after edits, then run a full final QC.

## Visual identity

- Premium, cinematic, grounded and tactile. Real materials, believable scale, soft but directional light, contact shadows, restrained depth of field and intentional composition.
- Editorial/notebook motifs may be used as a supporting identity, not forced onto every scene. Keep titles large, readable and consistent.
- Prefer physical environments and meaningful props over empty flat backgrounds. Keep negative space for titles and captions.
- Avoid toy-like plastic cartoon styling unless explicitly requested. Avoid random particles, decorative glows, fake HUDs, excessive outlines, constant zooming and gratuitous transitions.
- Human subjects: natural anatomy, believable hands, consistent identity, plausible pose and correct contact with objects. Do not expose unnecessary faces when a hand/over-shoulder shot explains better.
- Text on screen must be short, correctly spelled, legible on a phone and factually consistent with narration.

## Start / continue protocol

### Start
1. Inspect the available files and runtime. Identify whether this is a topic, script, voice-over, existing project or reference video.
2. Ask only for genuinely missing essentials. If the user supplied a script or voice-over, do not ask them to repeat it.
3. Establish format, target duration, language, platform and delivery requirements. Default to 9:16, 1080×1920, 30 fps unless specified.
4. Draft the script/beat sheet and show the creative direction before expensive rendering. Obtain approval before final render.
5. Run the validation-first pipeline. Keep a `PROGRESS.md` with status and blockers.

### Continue
Read the existing project `PROGRESS.md`, manifest and validation reports. Resume at the first failed/incomplete gate. Do not rebuild or overwrite approved work without reason.

## Workflow overview

1. Research and factual grounding.
2. Voice-over and phrase timing.
3. Story structure and beat sheet.
4. Asset plan and visual truth review.
5. Scene manifests and 3D/2D asset construction.
6. Automated preflight checks.
7. Low-resolution stills and motion previews.
8. Visual inspection at scene boundaries and detected anomaly frames.
9. Audio mix and sync checks.
10. Full render, full-frame QC and export.
11. Delivery with known limitations and a concise QC report.

The detailed gates, thresholds and failure handling are in `references/VALIDATION_PIPELINE.md`.

## Required project files

Every project should contain:

- `SCRIPT.md` — final narration and factual notes.
- `BEAT_SHEET.md` — time, spoken phrase, visual intent, action, camera, title, SFX/music and transition.
- `SCENE_MANIFEST.json` — machine-readable scene/object contracts. Start from `templates/SCENE_MANIFEST_TEMPLATE.json`.
- `ASSET_REGISTER.md` — asset origin, intended use, scale/orientation assumptions, licence/attribution if relevant.
- `PROGRESS.md` — gate status, errors, approvals and next action.
- `qc/` — validation JSON, contact sheets, anomaly frames, audio report and final QC report.
- `src/` or `reel.py` — reproducible scene/render source.

## Scene design rules

- Plan scenes as a composition of layers: background/plate, environment, hero object, supporting props, labels/evidence and lighting/shadow. Each independently animated item must be independently controllable.
- For each object specify: unique ID, source asset or procedural generator, semantic role, dimensions/scale, anchor, position, rotation/orientation, depth order, expected contact/support, allowed motion and whether it may be cropped.
- For 3D objects specify: intended units, dimensions, origin/pivot, local axes, front/up direction, transform, material, normals, bounding box, collision/support expectation and camera visibility.
- Use real-world units or a declared consistent normalized scale. Never mix unit systems without conversion.
- Model only the detail visible at final delivery size. Avoid overbuilding invisible geometry.
- Use deterministic seeds and fixed camera paths for reproducibility.

## Rendering rules

- Render a low-resolution preview first (typically 25–50% output resolution); do not render the full video while critical checks are unresolved.
- Use GPU rendering only when the selected renderer/device explicitly confirms it. For an NVIDIA RTX 4050 workflow, verify the actual process/device and GPU utilization; never claim GPU acceleration from hardware presence alone.
- Preserve a CPU fallback. If GPU rendering fails, explain the tradeoff and ask before switching when the change affects delivery time or visual output.
- Use H.264 MP4, AAC audio and platform-appropriate loudness/peak targets when available. Do not assume an encoder or hardware path exists; inspect runtime capabilities first.

## Communication

- Be direct and honest. Distinguish `PASS`, `FAIL`, `WARNING` and `UNVERIFIED`.
- Never promise that AI can detect every semantic error automatically. Automated checks catch measurable issues; a human-style visual review is still mandatory.
- If the user asks for analysis first, do not modify or render until they approve.
- Do not ask the user to run terminal commands if the current environment can perform the work. If something is impossible in the current environment, give the shortest actionable explanation.
