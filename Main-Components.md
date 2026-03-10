# Main Components

## Layout and Shell

- `app/layout.tsx`
  - Global HTML/body shell
  - `generateMetadata()` with API-backed defaults
  - Wraps app in `CartProvider`
  - Includes `SiteHeader`, `SiteFooter`, and Vercel Analytics

- `components/site-header.tsx`
  - Sticky header with desktop/mobile navigation
  - Cart trigger and badge
  - Dynamically loads `CartSheet` only when opened

## Home Page Components

- `components/hero-section.tsx`
  - Main hero presentation

- `components/promo-banner.tsx`
  - Promotional strip rendered with Suspense fallback

- `components/featured-products.tsx`
  - Server component fetching featured products
  - Renders `ProductCard` grid

## Search Experience

- `components/search-controls-client.tsx`
  - Client-side query/category controls synced to URL

- `components/search-results.tsx`
  - Server logic for query/category/default modes
  - Returns `SearchResultsDefaultClient` for no-query mode

## Product Experience

- `components/product-card.tsx`
  - Reusable preview card across home and search

- `components/add-to-cart-form.tsx`
  - Quantity + stock-aware add-to-cart interactions

## Cart State

- `lib/cart-context.tsx`
  - Centralized cart store
  - Add/remove/update/clear actions
  - Derived totals (`totalItems`, `totalPrice`)
  - Session persistence for browser tab lifecycle

## UI Primitives

- `components/ui/*`
  - Shared building blocks from shadcn/Radix patterns
  - Buttons, sheets, selects, badges, inputs, skeletons, etc.
