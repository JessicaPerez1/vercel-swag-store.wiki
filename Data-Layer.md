# Data Layer

## API Access Strategy

Data fetching is centralized in two modules:

- `lib/api.ts`
  - Shared typed interfaces (`Product`, `StoreConfig`, etc.)
  - Generic `apiFetch()` helper
  - Product lists, search, promotions, stock, and store config

- `lib/server-api.ts`
  - Server-oriented helpers for route-level fetches
  - Category list and product-by-id lookups

## Environment Variables

- `BASE_URL`
  - Required for `lib/api.ts` requests

- `PROTECTION_BYPASS`
  - Optional header token for protected upstream API access

## Route Handler

- `app/api/products/route.ts`
  - Proxies product requests to upstream API
  - Supports `limit` and `skip` params
  - Adds revalidation and CDN cache headers

## Search and Filtering

- Search behavior is implemented in `searchProducts()` in `lib/api.ts`
- Category filtering can run with or without free-text query
- Default search page mode loads a paged product list

## Notes on Data Shape

The helpers are resilient to multiple response shapes, including:

- `data: Product[]`
- `data: { products: Product[] }`
- direct `products` arrays

This keeps UI code stable if upstream payload shape varies.
