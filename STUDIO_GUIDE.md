# AI Creation Studio Guide

Your all-in-one, **100% free** AI Creation Studio — built to run smoothly from Android, web, or desktop with **zero local GPU strain**.

All agent skills live in `.agents/skills/` (243 curated skills), slash-command workflows live in `workflows/`, reusable code templates live in `templates/`, and your generated outputs go in `projects/`. See [`CATALOG.md`](CATALOG.md) for the full skill index.

---

## Quick Slash-Command Cheat Sheet

| Goal | Workflow File | Example Prompt / Command |
| :--- | :--- | :--- |
| **Motion Graphics Video** | `workflows/studio/create-motion-video.md` | `"Follow workflows/studio/create-motion-video.md to build a 30s vertical product promo in projects/videos/launch-reel using TextAnimations and CinematicAnimations from remotion-scenes-library."` |
| **30-Episode Anime Series** | `workflows/studio/create-anime-series.md` | `"Follow workflows/studio/create-anime-series.md to create a 30-episode cyberpunk anime series Bible, locked character sheets, and Ep 01–05 scripts in projects/anime/neon-ronin."` |
| **Full-Stack Website** | `workflows/studio/create-fullstack-web.md` | `"Follow workflows/studio/create-fullstack-web.md to build a SaaS landing page + dashboard in projects/websites/my-saas using Next.js, Tailwind, and ui_ux_pro_max."` |
| **Android / iOS App** | `workflows/studio/create-mobile-app.md` | `"Follow workflows/studio/create-mobile-app.md to build a habit tracker Android app in projects/mobile/habit-flow with Kotlin + Jetpack Compose (or Flutter / React Native)."` |
| **2D / 3D Game** | `workflows/studio/create-game.md` | `"Follow workflows/studio/create-game.md to route and build a playable roguelike platformer in projects/games/pixel-dash using Phaser (or Godot / Unity / Three.js)."` |
| **UI / UX Design System** | `workflows/ui_ux_pro_max.md` | `"/ui_ux_pro_max Design a modern dark-mode mobile UI system for Flutter and Jetpack Compose."` |
| **Code Review & Quality** | `workflows/code_review.md` | `"/code_review Audit the latest changes for bugs, security, and performance."` |
| **Debug & Root Cause** | `workflows/debug_issue.md` | `"/debug_issue Find and fix why this component crashes on render."` |
| **Architecture Plan** | `workflows/software_architecture.md` | `"/software_architecture Plan the folder structure and data flow before coding."` |
| **Security Audit** | `workflows/security_audit.md` | `"/security_audit Scan this project for auth, injection, and secret leaks."` |

---

## 1. Motion Graphics & Cloud MP4 Rendering (Android-Safe)

Never render heavy MP4s on your phone. Let GitHub Actions render them for free on Ubuntu cloud runners.

### Create a New Video
1. Ask the agent:
   > *"Use `remotion-create`, `remotion-scenes-library`, and `motion-director` to create a 15-second 1080×1920 YouTube Short in `projects/videos/my-short`."*
2. Push to `main`.
3. [`.github/workflows/render.yml`](.github/workflows/render.yml) automatically detects the changed Remotion project, installs dependencies + headless Chrome, renders `out/video.mp4`, and uploads it as an **Artifact** (kept for 30 days).
4. On Android: open the GitHub app/browser → **Actions** → latest **Render Remotion Video** run → **Artifacts** → tap to download the MP4!

### Manual Cloud Render (Any Template or Composition)
Go to **Actions → Render Remotion Video → Run workflow**, and optionally set:
- `project_dir`: e.g. `templates/remotion-scenes` or `projects/videos/my-short`
- `composition`: e.g. `TextShowcase` (leave blank to auto-detect)
- `codec`: `h264` (default), `h265`, `vp8`, `vp9`
- `gl_renderer`: `swangle` (default for headless Linux)

### Free Voiceover + Lip Sync (Zero Paid APIs)
- **`tube2dscript-video-gen`** (`templates/tube2dscript-remotion/`): Uses **Kokoro-82M** (Apache-2.0 local TTS), **Rhubarb Lip Sync** (MIT mouth shapes A–H/X), procedural ambience/SFX, and Remotion 2D rigs.
- **`agnes-video-generator`** (`templates/agnes-video-pipeline/`): Multi-shot story pipeline with free TTS narration and word-level subtitles.

---

## 2. 30-Episode Anime Series Generation (Scene-by-Scene)

Use the 12-skill `short-drama*` pipeline (`zenstory-ai/drama-skills`) + `dramaclaw` + free voiceover templates to keep characters consistent from Episode 1 to Episode 30.

### Recommended 6-Prompt Flow
1. **Series Bible & 30-Ep Map**
   > *"Use `short-drama-develop` to create `projects/anime/<slug>/SERIES_BIBLE.md` with a 30-episode season arc, Episode 10 & 20 twists, and a cliffhanger ending for every episode."*
2. **Lock Character & World Sheets**
   > *"Use `short-drama-assets` to write `CHARACTERS.md` and `ASSETS.md` with exact locked appearance tags, outfits, negative prompts, and Kokoro voice assignments."*
3. **Write Scripts in Batches (3–5 Episodes at a Time)**
   > *"Use `short-drama-write` to write Episodes 1–5 into `projects/anime/<slug>/episodes/ep01/script.md` through `ep05/script.md`."*
4. **Scene-by-Scene Breakdown & Storyboard**
   > *"Use `short-drama-breakdown` and `short-drama-storyboard` on Episode 1 to split it into numbered 3–6 second shots (`S01`–`S12`) with camera angles, framing, dialogue, and transitions."*
5. **Image & Video Prompts**
   > *"Use `short-drama-image-prompts` and `short-drama-video-prompts` on Episode 1 using the locked tags in `CHARACTERS.md`."*
6. **Review, Voice & Cloud Render**
   > *"Use `short-drama-review` to verify continuity, generate `voiceover.json` with `tube2dscript-video-gen`, and wire the episode into `remotion/` so GitHub Actions renders `ep01.mp4`."*

---

## 3. Full-Stack Website Building

1. **Plan:** `"Use spec-driven-development and planning-and-task-breakdown to spec my app in projects/websites/<slug>/SPEC.md."`
2. **Design Tokens:** `"Use ui_ux_pro_max for Next.js + Tailwind color palette, typography, and UX rules."`
3. **Scaffold & Build:** `"Use app-builder, nextjs-app-router-patterns, backend-architect, and senior-fullstack to build the complete frontend and API."`
4. **Polish & Test:** `"Use site-motion-excellence-director, webapp-testing, and security-and-hardening before shipping."`

---

## 4. Android / iOS Mobile App Creation

Supports **React Native (Expo)**, **Flutter**, **Kotlin + Jetpack Compose**, and **SwiftUI** — all backed by dedicated stack guidelines inside `.agents/skills/ui_ux_pro_max/data/stacks/`.

- **Android (Native):** `"Use ui_ux_pro_max (jetpack-compose stack) and android-jetpack-compose-expert to build projects/mobile/<slug>."`
- **Cross-Platform (Flutter):** `"Use ui_ux_pro_max (flutter stack) and flutter-expert to build projects/mobile/<slug>."`
- **Cross-Platform (React Native):** `"Use ui_ux_pro_max (react-native stack), react-native-architecture, and mobile-developer to build projects/mobile/<slug>."`
- **iOS (Native):** `"Use ui_ux_pro_max (swiftui stack) and ios-developer to build projects/mobile/<slug>."`

---

## 5. Game Development (12 Engines)

Just describe your game and invoke `gamedev-router` — it selects the right engine, genre, and discipline skills automatically:
- **Web / Mobile Instant Play:** `phaser-*`, `threejs-*`, `pixijs-rendering`, `web-game-playtest`
- **Cross-Platform 2D/3D:** `godot-*` (16 skills), `unity-*` (9 skills), `unreal-*` (6 skills)
- **Other Engines:** `bevy-ecs`, `roblox-*` (8 skills), `pygame-core`, `love2d-core`, `defold-core`, `ebitengine-game`
- **Genres:** `platformer`, `roguelike`, `rpg`, `puzzle`, `fps-shooter`, `card-game`, `tower-defense`, `survival-crafting`, `visual-novel`

---

## 6. Core Claude Code Superpowers & Engineering

Always available for any task in this repo:
- **Superpowers (`obra/superpowers`):** `brainstorming`, `writing-plans`, `executing-plans`, `subagent-driven-development`, `dispatching-parallel-agents`, `systematic-debugging`, `test-driven-development`, `verification-before-completion`, `requesting-code-review`, `using-git-worktrees`
- **Engineering (`addyosmani/agent-skills`):** `spec-driven-development`, `frontend-ui-engineering`, `api-and-interface-design`, `ci-cd-and-automation`, `security-and-hardening`, `shipping-and-launch`, plus checklists under `workflows/engineering/`
- **Document & Design Utilities (`ComposioHQ/awesome-claude-skills`):** `artifacts-builder`, `canvas-design`, `theme-factory`, `brand-guidelines`, `doc-pdf`, `doc-pptx`, `doc-docx`, `doc-xlsx`, `mcp-builder`, `skill-creator`, `webapp-testing`

---

## Repository Structure

```text
.
├── .agents/
│   ├── skills/              # 243 ready-to-use SKILL.md agent skills
│   └── catalog.json         # Machine-readable skill index
├── .github/
│   └── workflows/
│       └── render.yml       # Cloud Remotion MP4 renderer (free GitHub Actions)
├── workflows/
│   ├── *.md                 # 23 Antigravity slash-command workflows
│   ├── studio/              # 5 master AI Creation Studio workflows
│   ├── engineering/         # addyosmani commands, agents & checklists
│   ├── motion-playbooks/    # Motion design playbooks, patterns & schemas
│   └── gamedev-templates/   # Game development doc templates
├── templates/
│   ├── remotion-scenes/     # 201+ Remotion motion graphics scenes (MIT)
│   ├── motion-briefs/       # Creative brief & SITE_MOTION_SPEC templates
│   ├── drama-docs/          # Short-drama design docs & references
│   ├── agnes-video-pipeline/# Free multi-scene TTS/video pipeline references
│   └── tube2dscript-remotion/# Zero-cost Kokoro TTS + Rhubarb lip-sync + Remotion
├── projects/                # Your creations live here
│   ├── videos/
│   ├── anime/
│   ├── websites/
│   ├── mobile/
│   └── games/
├── CATALOG.md               # Complete searchable list of all 243 skills
└── STUDIO_GUIDE.md          # You are here
```

---

## Credits (13 Open-Source Upstream Repositories + Additional Skills)

1. [`obra/superpowers`](https://github.com/obra/superpowers)
2. [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills)
3. [`sickn33/agentic-awesome-skills`](https://github.com/sickn33/agentic-awesome-skills) (selected core web, mobile, backend & full-stack skills)
4. [`ComposioHQ/awesome-claude-skills`](https://github.com/ComposioHQ/awesome-claude-skills) (core non-connector skills; 833 SaaS OAuth connectors omitted to keep repo lean)
5. [`remotion-dev/skills`](https://github.com/remotion-dev/skills)
6. [`frankxai/awesome-motion-design-agent-skills`](https://github.com/frankxai/awesome-motion-design-agent-skills)
7. [`lifeprompt-team/remotion-scenes`](https://github.com/lifeprompt-team/remotion-scenes)
8. [`zenstory-ai/drama-skills`](https://github.com/zenstory-ai/drama-skills)
9. [`dramaclaw/dramaclaw`](https://github.com/dramaclaw/dramaclaw) (lightweight skills, playbooks & references)
10. [`lcy362/agnes-video-generator`](https://github.com/lcy362/agnes-video-generator) (pipeline templates & docs)
11. [`vivek09-bit/ai-video-gen`](https://github.com/vivek09-bit/ai-video-gen) (tube2dscript source & scripts; heavy media omitted)
12. [`krishnakanthb13/antigravity_global_skills`](https://github.com/krishnakanthb13/antigravity_global_skills) (all 23 skills including `ui_ux_pro_max` + 23 slash workflows)
13. [`gamedev-skills/awesome-gamedev-agent-skills`](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) (router + all 82 game dev skills)
14. [`lemomo-ai/lemo-opuscar`](https://github.com/lemomo-ai/lemo-opuscar) (`lemo-opuscar` code-to-film skill)
15. [`deenukhan/deenu-anime-story`](https://github.com/deenukhan/deenu-anime-story) (`deenu-anime-story` anime story skill)
