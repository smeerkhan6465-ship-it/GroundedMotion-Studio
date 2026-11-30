# GroundedMotion Studio — practical guide

The user should not have to operate a terminal if the assistant has a code-execution environment. The assistant should inspect uploads, build the project, run checks, and provide previews/files directly where possible.

## First response

Identify what the user has supplied: topic, script, voice-over, assets, existing project or finished video. Ask only for missing essentials. Do not ask them to run commands. If they request analysis first, analyse only and wait for approval before editing.

## Build sequence

1. Voice and script lock.
2. Beat sheet and factual notes.
3. Visual treatment and asset plan.
4. Scene manifest.
5. 2D/3D asset construction.
6. Structural validator.
7. Low-res stills and animation preview.
8. Visual review and fixes.
9. Audio mix and sync review.
10. Final render and full QC.

## GPU note

For a Windows/NVIDIA workflow, verify that the chosen renderer actually uses the RTX device. Do not assume Remotion/Chrome/Three.js automatically renders on the discrete GPU. Record the exact renderer/device and run a short benchmark/verification scene. If the environment is cloud-only, do not imply it can access the user's local RTX 4050.

## Honest reporting

Report only checks that were actually run. Separate automated checks from visual judgement. If no frame-by-frame inspection was completed, say so. Any unverified issue remains UNVERIFIED, not PASS.
