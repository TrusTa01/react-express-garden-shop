<div align="center">

# Garden Shop · Frontend

**The React storefront of Garden Shop: catalog with filters, product pages, cart and checkout. Talks to the [Express API](../backend/README.md) or, in demo mode, to static JSON files.**

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-2-764ABC?logo=redux&logoColor=white)](https://redux-toolkit.js.org)
[![React Router](https://img.shields.io/badge/React_Router-7-CA4245?logo=reactrouter&logoColor=white)](https://reactrouter.com)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vite.dev)

<img src="https://raw.githubusercontent.com/TrusTa01/TrusTa01/main/assets/lang/seg-en-on.svg" alt="English"><a href="README.ru.md"><img src="https://raw.githubusercontent.com/TrusTa01/TrusTa01/main/assets/lang/seg-ru-off.svg" alt="Русский"></a>

</div>

This folder is one half of the monorepo. Features, screenshots and the live demo are in the [main README](../README.md).

## Run

Requirements: Node.js 22+. The storefront needs the API running on `http://localhost:3333`, so the easiest way is to start both from the repository root:

```bash
npm run install:all
npm run dev           # API on :3333, storefront on http://localhost:5173
```

To run only the storefront from this folder:

```bash
npm install
npm run dev
```

| Command | What it does |
|---|---|
| `npm run dev` | Vite dev server on port 5173 (`npm start` is the same) |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serves the production build on port 5173 |
| `npm run build:demo` | Static demo for GitHub Pages, see [Demo build](#demo-build) |
| `npm run lint` | ESLint 9 with the React, Hooks and React Refresh plugins |

## Settings

Defaults are in [`.env.example`](.env.example); copy it to `.env` to change them.

| Variable | Default | Purpose |
|---|---|---|
| `VITE_API_URL` | `http://localhost:3333` | API address, no trailing slash |
| `VITE_BASE` | `/` | Path the app is served from; also passed to React Router as `basename` |
| `VITE_DEMO` | not set | `true` switches on demo mode; `build:demo` sets it itself |

## Pages

| Route | Page |
|---|---|
| `/` | Home: hero, categories, promo band, coupon form, products on sale |
| `/categories` | All categories |
| `/categories/:id` | Products of one category |
| `/products` | All products |
| `/products/:id` | Product page with related products |
| `/discounted-items` | Products on sale |
| `/cart` | Cart and order form |
| `*` | 404 page |

## How it works

**Catalog loaded once.** The `useCatalog` hook requests `/products/all` and `/categories/all` the first time a page needs them and keeps them in Redux. Category pages, the sale page, product pages and related products are built from that list without new requests. If loading fails, the page shows the error and a retry button.

**Filters in the browser.** `useProductFilters` filters by price and discount, sorts by price or date and splits the result into pages of 12. The same hook serves the category, all-products and sale pages.

**State.** Four Redux Toolkit slices: `products`, `categories`, `cart`, `notifications`. The cart is saved to `localStorage` on every change; if storage is full or disabled, the cart keeps working until the tab is closed. One product is capped at 999 pieces, the limit the API accepts.

**Forms.** The order and coupon forms use React Hook Form. The rules in `utils/contactRules.js` repeat the server's zod schema, so the browser rejects the same input the API would. If the API still returns an error, the form shows its `message`.

**API client.** `config/api.js` has two functions, `getJson` and `postJson`. They turn a network failure or a non-2xx answer into an `Error` with a readable message, so pages do not parse responses themselves.

**Styles.** CSS Modules, one file per component. Colors, spacing, radii, shadows and breakpoints are defined only in `styles/tokens.css`; components use `var(--…)`. Fonts (Fraunces, Inter) come from Fontsource packages, so nothing is loaded from external CDNs.

**Accessibility basics.** A "Skip to content" link, the page scrolls to the top on every route change, and every page sets its own tab title (`usePageTitle`).

## Demo build

`npm run build:demo` produces a static site for GitHub Pages:

1. builds the app with `VITE_DEMO=true` and `VITE_BASE=/react-express-garden-shop/` (override with `VITE_BASE`);
2. starts the backend app on an in-memory database and saves each `GET` response into `dist/demo-api/`;
3. copies product and category images from `backend/public/` into `dist/`;
4. copies `index.html` to `404.html`, so direct links like `/products/12` open the right page.

In demo mode the app reads those JSON files and simulates form submission without a request. The script needs the backend dependencies (`npm install --prefix ../backend`).

## Structure

```
frontend/
├── index.html
├── vite.config.js           # base path from VITE_BASE, port 5173
├── eslint.config.js
├── scripts/build-demo.mjs   # static demo for GitHub Pages
└── src/
    ├── main.jsx             # router, Redux store, fonts, global styles
    ├── App.jsx              # layout and routes
    ├── pages/               # one folder per page
    ├── components/          # cards, filters, pagination, modal, header, footer, ui/
    ├── hooks/               # useCatalog, useProductFilters, usePageTitle
    ├── store/slices/        # products, categories, cart, notifications
    ├── config/api.js        # API address, demo mode, getJson / postJson
    ├── utils/               # price helpers, form rules
    └── styles/              # tokens.css, global.css
```

## Testing

The storefront has no automated tests; it was checked by hand on desktop (1440 px) and mobile (390 px). `npm run lint` runs on every push to `main` together with the backend tests.
