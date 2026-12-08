# Ecommerce UI Prototype

A React single-page storefront prototype built with Vite and React Router.

## Current functionality

- Product catalogue loaded from the Fake Store API.
- Product-detail route.
- Cart and wishlist views.
- About and contact pages.
- Shared header and footer components.

## Tech stack

- React 18
- Vite 5
- React Router 6
- Fake Store API for sample product data

## Run locally

```bash
npm install
npm run dev
```

Create and preview a production build:

```bash
npm run build
npm run preview
```

Run the linter with `npm run lint`.

## Current limitations

- Product data comes from a public demo API, not a production catalogue.
- Cart and wishlist state currently live in React memory and are not persisted across reloads.
- No checkout, payment gateway, user authentication, order history or backend inventory service is included in the inspected implementation.
- The home page still contains generic placeholder copy and should be replaced with real storefront content.

## Roadmap

1. Add persistent cart and wishlist state.
2. Build a real product catalogue and loading/error states.
3. Add authentication and a backend order API.
4. Integrate a sandbox payment flow and verify server-side payment status.
5. Add responsive screenshots, accessibility checks and automated tests.

This is a frontend learning prototype, not a production e-commerce service.