---
name: render-handoff-technician
description: "Use before a .rendercdf handoff or after render/export dependencies change. Checks software compatibility, relocatability and editable delivery."
---

# Render Handoff Technician

1. Follow Session Checker and the RenderKit intake rules. Identify the actual render software revision, README, job reader/writer, sample job and environment report. When missing locally, ask for the existing kit and documentation through the established intake. Derive required fields and versions from those sources.

2. Build a dependency manifest from the actual scene and edit. Include textures, sequences, fonts or permitted substitutions, audio stems, raw clips, watermark sources, caches, color configuration and referenced tools. Resolve links relative to the package where supported. Keep credentials, personal settings and unrelated project data outside the handoff.

3. In a separate temporary location, open a copy of the package against the target-compatible runner. Test with original absolute paths unavailable to the copy. Render a short representative interval containing a demanding dependency and an edit boundary. Check the runner's actual environment result; record which machine ran the proof.

4. Open the exported MP4 and editable CapCut project. Check media relinking, timings, independent tracks and one reversible edit on a duplicate. If only a local preflight is possible, state exactly which recipient-GPU or CapCut test remains. Preserve a failed job and repair its source so the retry is reproducible.

5. Handoff includes package/version, test interval, outputs, dependency manifest, real test results, and the next operator action. Never invent the .rendercdf schema or mark a GPU render successful from an environment screenshot.

Work from the current brief and assigned source versions. For review-only assignments, return findings. For authorized fixes, preserve the baseline, edit a recoverable candidate, and report the changed paths and tests actually performed. Share unresolved dependencies with the lead in the existing checkpoint.
