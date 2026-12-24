---
name: tube2dscript-video-gen
description: Turn written scripts into zero-cost long-form 2D videos with local Kokoro-82M TTS (Apache-2.0), Rhubarb lip-sync (MIT), procedural ambience/SFX, and Remotion rendering using templates/tube2dscript-remotion.
---

# tube2dscript — Zero-Cost Local Voiceover & 2D Video Pipeline

Use this skill when producing 100% free, commercially safe narrated videos, anime/character explainers, or horror storytelling videos without any paid TTS or video APIs.

## Pipeline Architecture

```text
script.json -> Kokoro-82M (local Apache-2.0 TTS) -> narration WAV + word timings
                                |
                                +-> Rhubarb Lip Sync (MIT) -> mouth shapes A-H/X
                                |
                make_assets.py -> ambience beds, stingers, film grain
                                |
                 Remotion (cloud CI or local) -> out/video.mp4
```

## Template Location

Code and scripts are in [`templates/tube2dscript-remotion/`](../../../templates/tube2dscript-remotion/):

- `src/components/character/Character.tsx` & `Mouth.tsx` — Code-drawn character rig with Rhubarb A–H/X lip sync
- `src/components/horror/Stage.tsx`, `ShotSequence.tsx`, `Effects.tsx`, `noise.ts` — Procedural atmospheric backdrops, flickering light, fog, and grain
- `src/components/Captions.tsx`, `Background.tsx`, `SceneView.tsx` — Word-timed captions & scene composer
- `scripts/tts.py`, `scripts/phonemise.py`, `scripts/make_assets.py`, `scripts/story.py`, `scripts/batch.py` — Local audio synthesis, alignment, and batch generation
- `scripts/export_capcut.py` — Optional CapCut export bridge
- `script.json` & `plans/` — Example script schema and audio guard documentation

## Licensing Notes (Commercial Safe)

- **Kokoro-82M** & **misaki**: Apache-2.0 (replaces unofficial `edge-tts`)
- **Rhubarb Lip Sync**: MIT
- **Procedural visuals, ambience & SFX**: Generated from scratch in code
- **Remotion**: Free for individuals and teams of ≤3 people

## Quick Commands

```bash
npm install
npm run assets    # generate grain, ambience beds & SFX
npm run voice     # synthesise local narration + word timings
npm run render    # render MP4 locally or via .github/workflows/render.yml
```

## Upstream Attribution

Source: [`vivek09-bit/ai-video-gen`](https://github.com/vivek09-bit/ai-video-gen) (tube2dscript).
