# Release Checklist

Use this checklist for consistent, low-risk releases.

## 1. Pre-Release Validation

- [ ] Confirm branch is up to date with production branch.
- [ ] Run lint:
  - `npm run lint`
- [ ] Run tests:
  - `npm test`
- [ ] Run production build locally:
  - `npm run build`
  - `npm start`
- [ ] Verify no critical runtime errors in local logs.

## 2. Environment and Config Checks

- [ ] Verify required environment variables are set in target environment.
- [ ] Confirm `BASE_URL` is correct for target environment.
- [ ] Confirm `PROTECTION_BYPASS` is set where upstream protection requires it.
- [ ] Confirm Next.js image remote hosts and headers are still valid (`next.config.mjs`).

## 3. Functional Smoke Test

- [ ] Home page renders and featured products load.
- [ ] Search page supports query and category filtering.
- [ ] Product detail page renders image, details, and stock-aware cart interactions.
- [ ] Cart drawer opens and quantity updates persist in session.

## 4. Deployment

- [ ] Push to deployment branch (`main` or configured branch).
- [ ] Confirm Vercel build completes successfully.
- [ ] Confirm no post-deploy runtime errors in logs.

## 5. Post-Deployment Verification

- [ ] Open production URL and verify core routes:
  - `/`
  - `/search`
  - `/products/[id]`
- [ ] Check Core Web Vitals and analytics for regressions.
- [ ] Confirm API route responses are healthy (`/api/products`).
- [ ] Verify static assets are serving with expected cache behavior.

## 6. Wiki and Documentation Sync

- [ ] Update docs in `docs/wiki` for notable architecture or behavior changes.
- [ ] Publish docs to GitHub Wiki:
  - `./scripts/push-wiki.sh`
- [ ] Ensure wiki Home includes any new pages.

## 7. Rollback Readiness

- [ ] Identify previous stable deployment in Vercel.
- [ ] Confirm rollback owner/on-call is available.
- [ ] Prepare brief incident note template if rollback is needed.
