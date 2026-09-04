# Base44 Dev Environment

## Project Overview
Astro + Sanity CMS starter. All page content, site config (header/footer), and images
are fetched from Sanity (hosted headless CMS). The app renders nothing without valid
Sanity credentials.

## Stack
- **Framework**: Astro v5 (dev server on port 3000)
- **CMS**: Sanity (external, requires credentials)
- **Styling**: Tailwind CSS v4 + daisyUI v5
- **Node**: v20 (see `.nvmrc`)

## Running the app
```bash
docker compose -f docker-compose.base44.yml up -d
```
The container installs deps (`npm install`) and runs `astro dev --host 0.0.0.0 --port 3000`.

## Required Secrets (external service)
All three are required for the app to render content:
- `SANITY_PROJECT_ID` — Sanity project ID (from https://www.sanity.io/manage)
- `SANITY_DATASET` — dataset name (usually "production")
- `SANITY_TOKEN` — Sanity API read token

Without these, every page returns HTTP 500 ("Dataset not found").

## Key files
- `astro.config.mjs` — Astro + Vite config; `server.allowedHosts: true` is required for preview access
- `src/utils/sanity-client.ts` — Sanity client init + real-time listener (guarded to skip listener when projectId is invalid)
- `src/pages/[...slug].astro` — dynamic route; `getStaticPaths` fetches all pages from Sanity
- `src/data/page.js` — page content queries
- `src/data/siteConfig.js` — site config (header/footer) queries

## Verification
```bash
# Check dev server is up
curl -sf -H "Host: external-preview.example.com" http://localhost:3000/ -o /dev/null -w "%{http_code}"
# With valid Sanity credentials → 200; without → 500
```

## Notes
- The Sanity real-time listener in `sanity-client.ts` is guarded to only activate when
  `SANITY_PROJECT_ID` is set and not "placeholder", preventing crashes during boot without credentials.
- `studio/` directory contains Sanity Studio code (separate app, not needed for the preview).
- `sanity-export/` contains scripts for creating/importing Sanity projects.
