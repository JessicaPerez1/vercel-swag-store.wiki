# Deployment

## Overview

This project is designed to deploy cleanly on Vercel as a Next.js 16 App Router application.

## Recommended Platform

- Vercel (native support for Next.js features, route handlers, image optimization, and edge/CDN caching)

## Pre-deploy Checklist

1. Ensure Node version is compatible (`>=20.9.0` in `package.json`).
2. Install dependencies and verify lockfile is up to date.
3. Run lint and tests:
   - `npm run lint`
   - `npm test`
4. Verify required environment variables are configured.

## Build and Run Locally (Production Mode)

```bash
npm run build
npm start
```

Use this to validate production behavior before shipping.

## Vercel Deployment Steps

1. Push repository to GitHub.
2. Import the project in Vercel.
3. Set environment variables in Project Settings.
4. Trigger deploy from `main` (or configured production branch).

## Build Settings

Default Next.js settings are sufficient for this project:

- Build command: `next build` (via `npm run build`)
- Output: Next.js default
- Install command: `npm install`

## Runtime Notes

- `next.config.mjs` enables image optimization formats (AVIF/WebP).
- Route handler caching and revalidation are configured for product API responses.
- Static asset headers for `/_next/static/*` are set to immutable long-term caching.

## Post-deploy Validation

1. Home page renders and featured products load.
2. Search page filters by query and category.
3. Product detail pages render with image and stock-aware cart flow.
4. Cart interactions work in browser session.
5. No runtime errors in deployment logs.

## Rollback Strategy

- Use Vercel previous deployment promotion for rapid rollback.
- Keep changes small and deploy frequently for safer reversions.
