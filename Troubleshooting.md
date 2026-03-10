# Troubleshooting

## Turbopack + Lucide HMR Issue

Symptom:

`module factory is not available. It might have been deleted in an HMR update`

Try:

```bash
rm -rf .next
npm run dev
```

If needed, re-check icon usage in client components and dynamic imports.

## Next.js Dev Cache / Build Manifest Errors

Symptoms:

- `routes-manifest.json` missing
- `MODULE_NOT_FOUND`
- `.next/dev` write failures

Recovery steps:

```bash
# 1) stop running dev processes
pkill -f "next dev" || true
pkill -f "node.*next" || true

# 2) clean build/cache
rm -rf .next
rm -rf node_modules/.cache

# 3) if still failing
rm -rf node_modules package-lock.json
npm install
npm run dev
```

## Wiki Publish Script Errors

### `push-wiki.sh: command not found` (Exit 127)

Run with path from repo root:

```bash
./scripts/push-wiki.sh
# or
bash scripts/push-wiki.sh
```

### `Repository not found` while cloning `*.wiki.git` (Exit 128)

Possible causes:

1. Wiki is not enabled in GitHub repo settings.
2. You do not have push access to the repository/wiki.
3. `origin` points to a different repo than expected.

Checks:

```bash
git remote -v
git remote get-url origin
```

Manual wiki remote test:

```bash
git ls-remote "$(git remote get-url origin | sed 's/\.git$//').wiki.git"
```

If this fails with repository not found, enable Wiki in GitHub and confirm permissions.

## Environment Variable Errors

### `Missing BASE_URL in environment variables`

Add `BASE_URL` to `.env.local`, then restart dev server.

### Upstream 401/403 or blocked requests

Set `PROTECTION_BYPASS` if your upstream API is protected.

## General Recovery Checklist

1. Confirm Node/npm versions (`node -v`, `npm -v`).
2. Clear `.next` and restart.
3. Reinstall dependencies if module resolution is corrupted.
4. Verify environment variables.
5. Re-test in production mode (`npm run build && npm start`).
