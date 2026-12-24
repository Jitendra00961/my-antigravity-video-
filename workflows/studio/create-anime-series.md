---
description: Plan, script, storyboard, prompt, voice, and assemble a multi-episode (up to 30-episode) AI anime or short-drama series scene-by-scene.
---

# Workflow: Create 30-Episode Anime Series (Scene-by-Scene)

Use this workflow to produce a cohesive, character-consistent multi-episode anime or motion-comic series without hitting context limits or losing continuity across episodes.

## Skills Activated

- `short-drama` — Master router for the 12-skill drama production pipeline
- `short-drama-novel-analyze` — Extract arcs, hooks, characters, and twists from a source story/novel
- `short-drama-develop` — Series bible, 30-episode outline, cliffhanger map, world rules
- `short-drama-assets` — Persistent character sheets, outfits, props, locations, voice IDs
- `short-drama-write` — Episode scripts with dialogue, beats, and SFX cues
- `short-drama-breakdown` — Split each episode into timed scenes & shots
- `short-drama-storyboard` — Shot composition, camera movement, eyelines, framing
- `short-drama-image-prompts` — Character-consistent keyframe prompts
- `short-drama-video-prompts` — Motion/I2V prompts per shot
- `short-drama-edit` & `short-drama-produce` — Audio sync, subtitles, pacing, final assembly
- `short-drama-review` — Continuity & pacing QA gate
- `dramaclaw` / `interactive-story` / `sketch-storyboard-director` — Episode orchestration & storyboard refinement
- `agnes-video-generator` — Free multi-shot story pipeline (`templates/agnes-video-pipeline/`)
- `tube2dscript-video-gen` — Free Kokoro-82M TTS + Rhubarb lip-sync + Remotion 2D assembly

## Directory Structure per Series

```text
projects/anime/<series-slug>/
├── SERIES_BIBLE.md          # World rules, tone, art style anchor, 30-episode arc map
├── CHARACTERS.md            # Locked character appearance sheets + voice profiles
├── ASSETS.md                # Recurring locations, props, color palettes
├── episodes/
│   ├── ep01/
│   │   ├── script.md
│   │   ├── breakdown.json
│   │   ├── storyboard.md
│   │   ├── image_prompts.md
│   │   ├── video_prompts.md
│   │   └── voiceover.json
│   └── ... (ep02 through ep30)
└── remotion/                # Optional Remotion episode compositor for cloud MP4 rendering
```

## Phase-by-Phase Execution (Batch Safe)

1. **Series Bible & 30-Episode Arc (`short-drama-develop`)**
   - Generate Episodes 1–30 one-line loglines, 3-act season arc, Episode 10 / 20 mid-points, and every episode's ending cliffhanger hook.
2. **Lock Characters & Assets (`short-drama-assets`)**
   - Define exact hair, eyes, clothing, proportions, negative traits, and reference prompt tags for every recurring character so Episode 30 matches Episode 1.
3. **Batch Script Generation (`short-drama-write`)**
   - Write **3–5 episodes per turn** (`ep01–ep05`, `ep06–ep10`, ...) so quality stays high and context stays clean.
4. **Scene-by-Scene Breakdown & Storyboard (`short-drama-breakdown`, `short-drama-storyboard`)**
   - For the active episode, break into numbered shots (`S01`–`S12`+) with duration (3–6s), camera angle, action, dialogue, and transition.
5. **Keyframe & Video Prompts (`short-drama-image-prompts`, `short-drama-video-prompts`)**
   - Generate ready-to-paste image prompts (with locked character tags) and matching motion/I2V prompts for every shot.
6. **Free Voiceover & Subtitles (`tube2dscript-video-gen` / `agnes-video-generator`)**
   - Map dialogue lines to distinct free Kokoro-82M voices (`script.json`) and word-timed SRT captions.
7. **Review & Assemble (`short-drama-review`, `short-drama-edit`, `remotion-render`)**
   - Run continuity check against `CHARACTERS.md` and `SERIES_BIBLE.md`.
   - Assemble in `remotion/` and push to trigger `.github/workflows/render.yml` for cloud MP4 output.
