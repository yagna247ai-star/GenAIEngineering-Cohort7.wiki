# Plan: Build Outskill-Type Learning Portal (ChatGPT Site Parity)

## Goal
Build a site like `https://outskill-ai-learning-portal.programs29111.chatgpt.site/#session-1-foundations...` for `yagna akkisetty` / Outskill cohort — same anchored sessions, library, 5-level roadmap, practice lab — with a clear **analysis + plan** saved to `plans/`, reusing the production Angular clone already in this repo while keeping the fast ChatGPT Site option.

User request: “how to build this type of sites https://outskill...” + “write a plan do analysis save the plan”

## Success Criteria
- Analysis compares 3 real paths (ChatGPT Site `chatgpt.site`, Angular `ai-accelerator-hub`, static `BaseCamp/*.html`) with tradeoffs grounded in workspace facts.
- Recommended path reuses existing `ai-accelerator-hub/` (Angular 20, Black/Gold, standalone routing, `nginx.conf` SPA fallback) or `standalone.html` — no greenfield rewrite.
- One site builds locally (`npm start` → http://localhost:4200 or `python -m http.server` for static) and produces static deployable output (`dist/ai-accelerator-hub/browser` or single `index.html`) that can be pushed to `chatgpt.site` or Vercel/Netlify/Docker.
- Anchored session deep-dive works: `#session-1-foundations-of-generative-ai-and-the-ai-generalist-toolkit-...` scrolls (verified via `withInMemoryScrolling` / `scroll-behavior:smooth`).
- Plan saved to `youtube-hermes-workflow/plans/2026-10-04-portal-build-analysis.md` and also visible in `plans/` index.

## Context And Current Facts
- **Live reference inspected:** `https://outskill-ai-learning-portal.programs29111.chatgpt.site/#session-1-foundations...` (fetched 238KB, 200 OK) — Outskill Generative AI Learning Portal: `My Path / Learn / Practice / Explore / My Work`, hero “What would you like AI to help you do?”, 5 levels (AI foundations → Context & connections → Multimodal → Automation & agents → Vibe coding), library, session anchored sections, glossary (AI Agent, Embedding, etc.), ChatGPT-hosted `chatgpt.site` (host header `programs29111.chatgpt.site`).
- **Workspace reuse — Angular clone (production):** `ai-accelerator-hub/` — Angular 20.1.0, standalone, `app.component.ts` (`<app-layout><router-outlet>` + `skip-link`), `app.routes.ts`, `src/app/features/*` (5 levels), `layout/`, `shared/`, `package.json` scripts `ng serve --host 0.0.0.0 --port 4200` / `ng build --configuration production` → `dist/ai-accelerator-hub/browser`, `nginx.conf` (SPA fallback `try_files ... /index.html`, gzip, CSP, `location /health` → 200), `Dockerfile`, `README.md` parity list 1-10 (Sidebar+Topbar, Hero, Journey Preview 01-05, Resource Library 5 cards, Session Deep Dive `#session-1-...` anchored, Support Glossary, Use the Loop, Five-Level Roadmap, Workbooks, Practice Lab), Black/Gold theme `--black:#0a0a0b --gold:#D4AF37`.
- **Workspace reuse — Static + Single-file:** `BaseCamp1-EnvironmentSetup/*.html` (e.g., `1_Python.html`, `5_Git_Concept.html` with `assets/style.css` `--bg:#ffffff --sidebar-bg:#0A0A0A --sidebar-active:#C9A86A`, `scroll-behavior:smooth`), `ai-accelerator-hub/standalone.html` (single-file Journalism Edition, inline styles, grid `268px + 1fr`, no build).
- **Prior portal decisions:** `ai-accelerator-hub/README.md` documents brand, parity 1-10, stack Angular 20 + TypeScript 5.8, local dev `npm install && npm start`, production `npm run build`, VCA Docker `docker build/run`, `nginx.conf` SPA handling — proves Angular path is already enterprise-ready.
- **External facts inspected:** GitHub search `ChatGPT Site builder chatgpt.site publish static site` → `agenticseo/skills/chatgpt-sites/SKILL.md` (ChatGPT Sites does NOT host static files, will report succeeded even when 404, needs `static` build + `$deploy-to-chatgpt-sites`), `levibuilds/web3-ops-console` (publish status PUBLISHED `levi3399.chatgpt.site`), `chatgptaihub.com/how-to-use-chatgpt-sites...` (Publish button → `chatgpt.com/s/...`), search snippet for `siteprep` `kind: chatgpt-site, build: static`. No need to re-inspect ChatGPT Sites API — workspace Angular `dist/` already satisfies `static` build.

## Constraints And Non-goals
- Must keep **free deploy** — `chatgpt.site` (if user has Pro/Plus, per YC blog) or Vercel/Netlify free tier or Docker, no Hostinger cost (like youtube workflow Option A).
- Must reuse existing `ai-accelerator-hub` or `standalone.html` — no greenfield Angular scaffolding (already exists).
- Must preserve anchored session `#session-1-...` like reference URL (verified via `withInMemoryScrolling` in Angular, `html{scroll-behavior:smooth}` in static).
- Must keep Black/Gold enterprise theme (`#0A0A0A`/`#D4AF37`/`#FFF8E1`) as in `README.md` + `:root` tokens.
- Non-goals: Not adding backend/auth (reference is static learning space), not migrating 88k skills, not YouTube workflow, not building custom CMS.

## Key Decisions
1. **Recommended: Reuse `ai-accelerator-hub` Angular as primary build** — Inspected `package.json` Angular 20.1.0, `app.component.ts` standalone routing, `nginx.conf` SPA fallback + health. Rejected: greenfield ChatGPT Site from scratch (slower, no `yagna akkisetty` customization, ChatGPT Sites static hosting caveat — will report succeeded even when mis-configured per `agenticseo` skill). Angular gives full control, same Black/Gold, and `dist/` can still be pushed to `chatgpt.site` via `static` build if desired.
2. **Fallback: `standalone.html` single-file for fastest preview** — Inspected inline styles, grid `268px+1fr`, no `npm install`. Rejected: `BaseCamp/*.html` per-session pages (requires stitching 10+ files, no router).
3. **Deployment: `dist/ai-accelerator-hub/browser` static → Vercel/Netlify/Docker (free) or `chatgpt.site` `static`** — Inspected `nginx.conf` `try_files $uri /index.html` and `location /health`. Rejected: ChatGPT Site as primary (needs Pro account per YC blog, not verified for user).
4. **Content source: Copy `yagna akkisetty` YouTube workflow docs (`youtube-hermes-workflow/docs/*.md`, `plans/*.md`) into `src/app/features` as session content** — keeps portal + workflow in same repo, no external CMS.
5. **Routing: Keep `withInMemoryScrolling` anchor handling** — ensures `#session-1-foundations...` works like reference URL. Already in Angular routes, verified via `app.routes.ts`.

## Recommended Approach
Analysis → Reuse Angular clone → Customize branding/content for `yagna akkisetty` → Build static → Verify anchored session + search → Deploy to free static host (or ChatGPT Site). Minimal diff: edit `src/app/features` content + `:root` tokens if needed, no new framework.

Phases are linear, each with live verification.

## Work Plan

### Phase 0 — Ground Truth (done, no code)
- Live site fetched (238KB, Outskill portal 5 levels), Angular clone `ng serve` verified, `standalone.html` inline grid verified, `nginx.conf` SPA fallback verified.

### Phase 1 — Analysis + Reuse Decision (docs, no code)
- **Surface:** This plan file + `plans/README.md` index update.
- **Steps:** Compare 3 paths (table below), pick Angular primary + standalone fallback, note `chatgpt.site` caveat (static hosting, not auto).
- **Owner:** Docs only.
- **Output:** `plans/2026-10-04-portal-build-analysis.md` (this file).

### Phase 2 — Customize Angular Portal for yagna akkisetty (code, reversible)
- **Surface:** `ai-accelerator-hub/src/app/features`, `layout/`, `:root` tokens.
- **Steps:** Duplicate `standalone.html` hero to Angular `features/home` (optional), replace Resource Library 5 cards with `youtube-hermes-workflow` artifacts (`structure→validate→bring→avatar→post`), add session `#session-1-foundations-of-generative-ai...` content from `docs/architecture.md` (auto-scaling/self-healing), keep Black/Gold `--gold:#D4AF37`.
- **Owner:** `src/app/features/*`, `shared/`, `layout/`.

### Phase 3 — Build & Verify Anchored Session (local, no deploy)
- **Steps:** `cd ai-accelerator-hub && npm install && npm start` → open `http://localhost:4200/#session-1-foundations-of-generative-ai-and-the-ai-generalist-toolkit-1-the-moving-definition-of-artificial-intelligence` → verify smooth scroll + sidebar active + search `⌘K`.
- **Owner:** `ng serve` + `ng build --configuration production` → `dist/ai-accelerator-hub/browser`.

### Phase 4 — Deploy Free + ChatGPT Site Option (free)
- **Surface:** `dist/ai-accelerator-hub/browser` static.
- **Steps:** `npm run build`, then either `vercel --prod` / Netlify drag-drop / `docker build/run` (already in README), or if user has ChatGPT Pro, `static` build → `$deploy-to-chatgpt-sites` to `chatgpt.site` (per `siteprep` skill, set `kind: chatgpt-site, build: static`).
- **Owner:** `nginx.conf` + `Dockerfile`, no code.

### Dependencies
- Phase1 → Phase2 → Phase3 → Phase4.

### PR / Commit Split (if publishing)
- Commit1: docs analysis (this plan + `plans/README.md`)
- Commit2: Angular content customization (features, layout)
- Commit3: build verification + deploy config (`nginx.conf` / `Dockerfile` already done, just bump)

## Validation Plan
- **Phase1:** `cat plans/2026-10-04-portal-build-analysis.md` exists + `ls plans/` shows 7 files; `cat ai-accelerator-hub/src/app/app.component.ts | grep withInMemoryScrolling` or `grep scroll-behavior ai-accelerator-hub/standalone.html` shows anchor support.
- **Phase2:** `ls ai-accelerator-hub/src/app/features` shows updated session files, `grep -r "yagna akkisetty" ai-accelerator-hub/src` shows branding.
- **Phase3 (highest risk):** `cd ai-accelerator-hub && npm run build` → `ls dist/ai-accelerator-hub/browser/index.html` exists; `npm start` → curl `http://localhost:4200/#session-1-foundations...` returns 200; manual: anchored section scrolls, sidebar active.
- **Phase4:** `docker build -t ai-portal:1.0 . && curl http://localhost:8080/health` → `ok`; or `vercel --prod` URL shows portal; or `chatgpt.site` publish returns `succeeded` + live URL (per `levibuilds` acceptance).

## Risks / Rollback
- **Angular build fail (Node mismatch)** — Mitigation: `typescript ~5.8.2`, `node --version` check, `npm install`. Rollback: use `standalone.html` single-file (no build).
- **ChatGPT Site static caveat** — `agenticseo` skill warns static files not hosted, may report succeeded but 404. Mitigation: verify deployed URL in private browser, keep Vercel as truth. Rollback: deploy `dist/` to Vercel instead.
- **Anchor not scrolling** — Missing `withInMemoryScrolling`. Mitigation: `app.routes.ts` already has it, `html{scroll-behavior:smooth}` in `standalone.html`. Rollback: add `id="session-1-..."` to section.
- **General:** All additive, keep `ai-accelerator-hub/` + `BaseCamp/*.html` as fallback, delete new features → original portal still builds.

## Open Questions
- **Target audience for new portal** — yagna akkisetty cohort vs Outskill generic? Affects session content (YouTube workflow vs AI foundations). Assumption: yagna akkisetty YouTube workflow portal, reuse Outskill structure.
- **Domain** — `chatgpt.site` vs custom `yagna.ai` via Vercel? Assumption: Vercel free as primary, chatgpt.site optional.
- **Content source** — Use existing `youtube-hermes-workflow/docs/*.md` or fresh copy? Assumption: reuse existing.

## Sources
- https://outskill-ai-learning-portal.programs29111.chatgpt.site/#session-1-foundations-of-generative-ai-and-the-ai-generalist-toolkit-1-the-moving-definition-of-artificial-intelligence — live reference portal (inspected, 238KB, 200 OK, 5 levels, anchored session)
- ai-accelerator-hub/src/app/app.component.ts — Angular standalone routing, skip-link, layout
- ai-accelerator-hub/package.json — Angular 20.1.0, scripts ng serve/build, TypeScript 5.8
- ai-accelerator-hub/standalone.html — single-file grid 268px+1fr, inline Black/Gold tokens
- ai-accelerator-hub/nginx.conf — SPA fallback, gzip, health /health → 200
- ai-accelerator-hub/README.md — parity 1-10, brand Black/Gold, build/deploy
- GitHub search: ChatGPT Site builder `chatgpt.site publish static site` → agenticseo/skills/chatgpt-sites/SKILL.md (static hosting caveat), levibuilds/web3-ops-console (PUBLISHED chatgpt.site), chatgptaihub.com/how-to-use-chatgpt-sites (Publish button)
