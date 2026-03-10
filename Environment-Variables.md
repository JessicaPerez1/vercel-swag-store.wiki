# Environment Variables

## Overview

This project relies on environment variables for upstream API access and optional protected-preview bypass behavior.

## Variable Reference

### `BASE_URL`

- Required: Yes
- Used by: `lib/api.ts`
- Purpose: Base URL for API requests used by shared data helpers.
- Example:

```bash
BASE_URL=https://vercel-swag-store-api.vercel.app/api
```

If missing, calls through `lib/api.ts` will throw `Missing BASE_URL in environment variables`.

### `PROTECTION_BYPASS`

- Required: Optional (depends on environment protection settings)
- Used by: `lib/api.ts`, `lib/server-api.ts`, `app/api/products/route.ts`
- Purpose: Sends `x-vercel-protection-bypass` header to upstream endpoints.
- Example:

```bash
PROTECTION_BYPASS=your_token_here
```

## Local Development Setup

1. Create local env file:

```bash
cp .env.example .env.local
```

2. If no `.env.example` exists, create `.env.local` manually.
3. Add required values (`BASE_URL` at minimum).
4. Restart dev server after changes.

## Vercel Setup

1. Open Project Settings -> Environment Variables.
2. Add values for Production/Preview/Development as needed.
3. Redeploy after updating critical variables.

## Security Notes

- Do not commit real secrets in `.env.local`.
- Rotate bypass tokens if accidentally exposed.
- Prefer scoped tokens and least-privilege configurations where possible.

## Quick Verification

- Home page and search pages load product data.
- Product detail and stock requests do not fail.
- No `Missing BASE_URL` errors in logs.
