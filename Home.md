# Vercel Swag Store Wiki

Welcome to the technical wiki for the `vercel-swag-store` project.

This app is built with Next.js 16 (App Router), React 19, TypeScript, and Tailwind CSS. It uses a hybrid rendering model with Server Components for data-heavy views and Client Components for interactive UI (cart, nav, and search controls).

## Quick Links

- [[Architecture]]
- [[Main Components]]
- [[Data Layer]]
- [[Next.js 16 and Performance]]
- [[Testing and Quality]]
- [[Deployment]]
- [[Release Checklist]]
- [[Environment Variables]]
- [[Troubleshooting]]

## Repository Areas

- `app/`: Routes, layouts, and route handlers (App Router)
- `components/`: Reusable UI and feature components
- `lib/`: Data fetching, shared utilities, and cart state
- `__tests__/`: Unit and interaction tests with Jest + Testing Library

## Runtime Overview

1. Server renders core pages and product data.
2. Client-only code hydrates interactive features.
3. API access is centralized in `lib/api.ts` and `lib/server-api.ts`.
4. Caching and Suspense are used to keep rendering fast.
