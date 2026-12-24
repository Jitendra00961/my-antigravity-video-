---
description: Design, architect, build, test, and ship a full-stack web application (Next.js, React, Tailwind, API, DB).
---

# Workflow: Create Full-Stack Website

## Skills Activated

- `spec-driven-development` & `planning-and-task-breakdown` — Turn requirements into a concrete spec & task list
- `app-builder` — Project scaffolding & stack detection (includes Next.js SaaS/fullstack templates)
- `ui_ux_pro_max` — Design system, typography, colors, accessibility & Next.js/React/Tailwind rules
- `frontend-developer` / `react-nextjs-development` / `nextjs-app-router-patterns` — App Router UI, Server/Client components, forms, state
- `backend-architect` & `database-architect` & `api-integration-architect` — API routes, schema design, auth, validation
- `senior-fullstack` & `full-stack-orchestration-full-stack-feature` — End-to-end feature wiring
- `site-motion-excellence-director` — Polished UI micro-interactions & scroll motion
- `security-and-hardening` & `webapp-testing` & `web-performance-optimization` — QA, security, and Lighthouse checks

## Steps

1. **Discover & Spec (`brainstorming`, `spec-driven-development`)**
   - Confirm target users, core pages, auth needs, database entities, and deployment target.
   - Save spec to `projects/websites/<slug>/SPEC.md`.
2. **Design System (`ui_ux_pro_max`)**
   - Run `python3 .agents/skills/ui_ux_pro_max/scripts/search.py` to pull matching palettes, fonts, UX guidelines, and `nextjs` / `html-tailwind` stack rules.
3. **Scaffold (`app-builder`, `nextjs-app-router-patterns`)**
   - Initialize inside `projects/websites/<slug>/` with TypeScript, App Router, Tailwind CSS, and ESLint.
4. **Backend & Data Layer (`backend-architect`, `database-architect`)**
   - Define typed schema, API routes/actions, input validation (Zod), and error handling.
5. **UI & Motion (`frontend-developer`, `site-motion-excellence-director`)**
   - Build responsive mobile-first pages, empty/loading/error states, and accessible interactions.
6. **Verify & Ship (`verification-before-completion`, `security-and-hardening`, `shipping-and-launch`)**
   - Run typecheck, build, lint, and Playwright/browser verification before committing.
