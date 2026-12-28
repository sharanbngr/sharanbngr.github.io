# Project notes

This is a Hugo Blox academic CV website (Tailwind CSS v4, Preact, Pagefind search).

## Editing permissions

- You may edit files directly in this project without asking first, but only inside `/Users/sharan/Documents/website/bright-ember-hub/`. Do not edit anything outside this directory.
- Do not commit or push. Leave changes uncommitted in the working tree.

## Setup

- Site is deployed to https://sharanbngr.github.io/ by the GitHub Actions workflow `.github/workflows/deploy.yml`.
- Local tools come from Homebrew: `hugo`, `go`, `node@22` (keg-only: needs `/opt/homebrew/opt/node@22/bin` on PATH), `pnpm`.
- The Hugo version is pinned in `hugoblox.yaml` (which deploy reads) and `netlify.toml`. Keep both in step with the local `hugo version`.
- `.npmrc` sets `prefer-symlinked-executables=true`. Keep it: newer Hugo runs `node_modules/.bin/tailwindcss` as a Node.js script and fails on pnpm's shell shims.

## Commands

- Dev server: `pnpm run dev` (runs `hugo server --disableFastRender`)
- Production build: `pnpm run build` (runs `hugo --minify`, then `pagefind` on `public/`)
