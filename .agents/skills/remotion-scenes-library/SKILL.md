---
name: remotion-scenes-library
description: Reuse 201+ production-ready Remotion motion graphics scenes (backgrounds, cinematic intros, data viz, effects, layouts, liquid, lists, logos, particles, shapes, text, themes, transitions, UI mockups) from templates/remotion-scenes.
---

# Remotion Scenes Library

Use this skill whenever building motion graphics, product promos, anime intros/outros, kinetic typography, transitions, or data visualizations in Remotion.

## Template Location

All 16 showcase categories live in [`templates/remotion-scenes/src/scenes/`](../../../templates/remotion-scenes/src/scenes/):

- `BackgroundAnimations` — Ambient & procedural backgrounds
- `CinematicAnimations` — Trailer titles, letterbox reveals, dramatic cuts
- `DataAnimations` — Animated charts, counters, KPI callouts
- `DemoAnimations` — Product & app demo sequences
- `EffectAnimations` — Glitch, bloom, grain, light leaks, lens effects
- `LayoutAnimations` — Split screens, grids, card reveals
- `LiquidAnimations` — Fluid morphing shapes and organic reveals
- `ListAnimations` — Staggered bullet lists and feature callouts
- `LogoAnimations` — Brand stingers and logo reveals
- `ParticleAnimations` — Floating dust, embers, confetti, bokeh
- `RollerAnimations` — Slot-machine / kinetic text rollers
- `ShapeAnimations` — Geometric morphs, lines, SVG strokes
- `TextAnimations` — Kinetic typography, typewriter, kinetic titles
- `ThemeAnimations` — Styled theme packs and visual moods
- `TransitionAnimations` — Wipes, slides, iris, zoom cuts
- `UIAnimations` — Animated browser frames, cards, and interactive UI mockups

## How to Use

1. Copy or import the needed scene component from `templates/remotion-scenes/src/scenes/<Category>/` into your video project under `projects/videos/<name>/src/` (or `video/src/`).
2. Register the `<Composition>` inside `src/Root.tsx` with its exported duration constant.
3. Combine with `remotion-best-practices`, `remotion-captions`, and `motion-director` skills for pacing, sound design, and subtitle checks.
4. Push changes to `main` (or trigger `.github/workflows/render.yml` via `workflow_dispatch`) to render MP4 in the cloud without draining an Android device.

## Upstream Attribution

Source: [`lifeprompt-team/remotion-scenes`](https://github.com/lifeprompt-team/remotion-scenes) (MIT License).
