---
name: agnes-video-generator
description: Build free multi-shot AI videos, storyboards, TTS narration, and word-level subtitles using the Agnes Video Generator pipeline templates in templates/agnes-video-pipeline.
---

# Agnes Video Generator Pipeline

Use this skill when generating free multi-shot story videos, narrated explainers, anime recaps, or poem/manuscript videos with free TTS narration and synchronized word-level subtitles.

## Template Location

Reference pipelines, data models, and runner scripts live in [`templates/agnes-video-pipeline/`](../../../templates/agnes-video-pipeline/):

- `pipelines/simple_video.py` — Single text/image-to-video clip generation
- `pipelines/simple_image.py` — Single image generation step
- `pipelines/multi_scene.py` — Multi-shot sequential story video assembly
- `pipelines/creative_video.py` — Creative video workflow with `pipelines/creative/` helpers
- `pipelines/manuscript_video.py` — Script/manuscript-driven narrated video pipeline
- `pipelines/poetry_video.py` — Rhythm-synced poetic visual storytelling
- `pipelines/anchor_video.py` — Presenter/anchor-style narrated clips
- `pipelines/ref_slots.py` — Character/scene reference-slot consistency helper
- `models/task.py` — Task state and artifact schema
- `scripts/scene_runner.py` — Scene-by-scene execution helper
- `docker-compose.yml` & `.env.example` — Self-hosted configuration templates

## Workflow Integration

1. Pair with `short-drama-write` and `short-drama-storyboard` to generate structured episode scripts and shot lists (for 30-episode anime or short-drama series).
2. Map each scene's narration line, visual prompt, and character reference slots into `multi_scene.py` or `manuscript_video.py`.
3. For 100% offline/CPU voiceover without external APIs, switch to the `tube2dscript-video-gen` skill (Kokoro-82M + Rhubarb lip-sync).
4. Clone the full upstream app only when self-hosting its web UI or backend server.

## Upstream Attribution

Source: [`lcy362/agnes-video-generator`](https://github.com/lcy362/agnes-video-generator).
