# Architecture

## Summary

`vercel-swag-store` is a Next.js 16 storefront using the App Router and a server-first rendering strategy.

## Project Structure

```text
app/
  layout.tsx                # Root layout, metadata, providers, analytics
  page.tsx                  # Home page
  search/page.tsx           # Search and category view
  products/[id]/page.tsx    # Product detail page
  api/products/route.ts     # Route handler proxy for products

components/
  featured-products.tsx
  search-results.tsx
  site-header.tsx
  cart-sheet.tsx
  product-card.tsx
  add-to-cart-form.tsx
  ui/*

lib/
  api.ts                    # Shared API helpers and models
  server-api.ts             # Server data helpers
  cart-context.tsx          # Client cart state provider
```

## Rendering Model

- Server Components:
  - Primary pages and async product rendering (`FeaturedProducts`, `SearchResults`)
  - SEO and metadata generation
- Client Components:
  - `SiteHeader` (menu/cart trigger)
  - `CartProvider` and cart interactions
  - Search controls and local UI state

## Main User Flows

1. Home (`/`)
- Renders `PromoBanner`, `HeroSection`, and `FeaturedProducts`
- Uses `Suspense` to stream sections progressively

2. Search (`/search`)
- Reads `q` and `category` from URL search params
- Resolves categories server-side and applies filtering logic

3. Product details (`/products/[id]`)
- Fetches product by id and stock
- Renders optimized product image and add-to-cart flow

4. Cart
- Session-based persistence in `sessionStorage`
- Dynamic cart drawer loading to reduce initial JS cost
