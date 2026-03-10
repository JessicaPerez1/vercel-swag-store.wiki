# Testing and Quality

## Tooling

- Jest (`jest.config.mjs`)
- React Testing Library (`@testing-library/react`)
- User-event simulation (`@testing-library/user-event`)
- Jest DOM assertions (`@testing-library/jest-dom`)

## Existing Test Coverage

- `__tests__/cart-context.test.tsx`
  - Cart state behavior and mutations

- `__tests__/add-to-cart-form.test.tsx`
  - Add-to-cart UX and form interactions

- `__tests__/promo-banner.test.tsx`
  - Promo banner behavior

- `__tests__/smoke.test.tsx`
  - Basic render/smoke safety checks

## Scripts

- `npm test`
- `npm run test:watch`
- `npm run test:coverage`

## Quality Gates

- `npm run lint` for static analysis
- TypeScript used across routes/components/lib for safer refactors

## Suggested Future Additions

1. Add route-level integration tests for `app/search/page.tsx` and `app/products/[id]/page.tsx`.
2. Add API contract tests for response-shape changes from upstream endpoints.
3. Add end-to-end checkout/cart flow tests if checkout is introduced.
