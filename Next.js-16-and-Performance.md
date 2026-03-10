# Next.js 16 and Performance

## Next.js 16 Features in Use

### App Router

- File-based route composition in `app/`
- Dynamic route segment: `app/products/[id]/page.tsx`
- Route handler: `app/api/products/route.ts`

### Async Route Primitives

- Async `params` and `searchParams` patterns are used in route files
- Enables clean server data access in route boundaries

### Server and Client Component Split

- Server-first rendering for pages and product data sections
- Client code limited to interactive concerns (cart, menu, controls)

### Metadata API

- `generateMetadata()` in `app/layout.tsx`
- SEO fields populated from store config API

### Image Optimization

- `next/image` usage with dimensions and `sizes`
- `next.config.mjs` allows AVIF/WebP and trusted remote hosts

### Component Caching

- `cacheComponents: true` set in `next.config.mjs`
- Additional caching behavior in fetch helpers and route handlers

## Performance Optimizations

### Fetch Caching

- Shared API helper defaults to `cache: 'force-cache'`
- Store config fetch is explicitly cache-friendly

### Revalidation and CDN Caching

- Route handler uses `next: { revalidate: 60 }`
- Response header includes:
  - `s-maxage=60`
  - `stale-while-revalidate=300`

### Suspense and Skeletons

- Home and search routes use `Suspense` with skeleton fallbacks
- Improves perceived loading while async sections resolve

### Reduced Initial JavaScript

- `CartSheet` is dynamically imported (`ssr: false`) and mounted on demand
- Limits cart UI code from initial page payload

### Render-Time Optimizations

- Cart context uses `useMemo` and `useCallback` to avoid needless recalculation
- Session persistence avoids extra server round-trips for local cart state
