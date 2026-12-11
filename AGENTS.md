# AGENTS.md

Guidance for AI coding agents working in this repository. (Same content as CLAUDE.md, for tools that read this filename instead.)

## Commands

```
npm install        # install dependencies
npm run dev        # dev server (serves under /AXHub/, not /)
npm run build       # tsc -b (project-references type check) && vite build -> dist/
npm run preview     # preview the production build locally
```

There is no lint or test script configured yet.

## Architecture

This is the frontend half of the AX Hub toy project (AI-driven customer experience platform). The backend (Java/Spring Boot, calls the Anthropic API) lives in the sibling repo `../AXHub-backend` and is deployed separately — this repo has no server-side code and talks to that backend only over HTTP.

**Deployment target matters for config.** This repo is deployed to GitHub Pages as a *project page* (`chaSJ2112.github.io/AXHub/`), not a user page, so `vite.config.ts` sets `base: '/AXHub/'`. Both `npm run dev` and `npm run build` honor this — the dev server itself serves under `/AXHub/`, not `/`. If a router is added later (e.g. react-router), its `basename` must match this same path, or client-side routes will break on GitHub Pages.

Deploy is automated: `.github/workflows/deploy.yml` builds on every push to `main` and publishes `dist/` via `actions/upload-pages-artifact` + `actions/deploy-pages`. The `configure-pages` step passes `enablement: true` because Pages had never been turned on for this repo via the UI — without it, the workflow 404s trying to read the Pages site.

TypeScript uses the project-references split that current Vite templates generate: `tsconfig.json` is a stub referencing `tsconfig.app.json` (src, `noEmit`) and `tsconfig.node.json` (vite.config.ts, also `noEmit`). Both must keep `noEmit: true` — without it `tsc -b` writes compiled `vite.config.js`/`.d.ts` next to the source and `.tsbuildinfo` files, which have shown up as stray untracked/committed build artifacts before.

## Working style

Act as an experienced (~5 years) developer on this codebase: careful, idiomatic, no over-engineering or speculative abstraction for a toy project at this size. Match the conventions already in the (currently minimal) `src/` rather than introducing a new pattern per feature.
