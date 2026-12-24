---
description: Create a Remotion motion graphics video from a brief and render MP4 in the cloud via GitHub Actions.
---

# Workflow: Create Motion Graphics Video

Use this workflow to build Claude-Code-style motion graphics, product promos, kinetic typography, explainers, and YouTube Shorts with **zero local GPU/phone strain**.

## Skills Activated

- `motion-director` — Narrative pacing, visual rhythm, and shot planning
- `remotion-create` / `remotion-best-practices` — Composition structure, timing, spring/interpolation physics
- `remotion-scenes-library` — 201+ reusable scenes in `templates/remotion-scenes/src/scenes/`
- `remotion-captions` — Word-timed animated captions
- `remotion-video-agent` — Delivery & caption quality checks
- `remotion-render` — Cloud render configuration

## Steps

1. **Brief & Storyboard**
   - Copy `templates/motion-briefs/creative-briefs/motion-media-brief.md` to `projects/videos/<slug>/BRIEF.md`.
   - Define target format (`1920x1080` landscape or `1080x1920` vertical Short), FPS (`30` or `60`), duration, tone, and beat sheet.
2. **Scaffold Remotion Project**
   - Copy base config (`package.json`, `tsconfig.json`, `remotion.config.ts`) from `templates/remotion-scenes/` into `projects/videos/<slug>/`.
   - Pull only the needed scene components from `templates/remotion-scenes/src/scenes/<Category>/`.
3. **Optional Free Voiceover & Lip Sync**
   - Use `tube2dscript-video-gen` (`templates/tube2dscript-remotion/`) for free local Kokoro-82M TTS + word timings + Rhubarb mouth shapes, or `agnes-video-generator` for multi-scene TTS narration.
4. **Build Compositions**
   - Wire scenes inside `projects/videos/<slug>/src/Root.tsx` using `<Sequence>` / `<TransitionSeries>`, `interpolate()`, and `spring()`.
   - Run `npx tsc --noEmit` to catch errors before pushing.
5. **Cloud MP4 Render (Android-Safe)**
   - Commit and push changes under `projects/videos/<slug>/` to `main`.
   - `.github/workflows/render.yml` automatically detects the changed Remotion project (or run manually via **Actions → Render Remotion Video → Run workflow**).
   - Download the finished `.mp4` from the GitHub Actions run **Artifacts** section directly on your phone.
