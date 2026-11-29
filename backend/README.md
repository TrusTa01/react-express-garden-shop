<div align="center">

# Garden Shop · Backend

**The REST API of Garden Shop: catalog, orders and coupon requests. Express 5 on the built-in `node:sqlite`, input checked with zod, 35 tests.**

[![Node.js](https://img.shields.io/badge/Node.js-22.13+-5FA04E?logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-5-404D59?logo=express&logoColor=white)](https://expressjs.com)
[![SQLite](https://img.shields.io/badge/SQLite-node%3Asqlite-003B57?logo=sqlite&logoColor=white)](https://nodejs.org/api/sqlite.html)
[![zod](https://img.shields.io/badge/zod-4-3E67B1?logo=zod&logoColor=white)](https://zod.dev)
[![Tests](https://img.shields.io/badge/tests-35%20passing-success)](#testing)

<img src="https://raw.githubusercontent.com/TrusTa01/TrusTa01/main/assets/lang/seg-en-on.svg" alt="English"><a href="README.ru.md"><img src="https://raw.githubusercontent.com/TrusTa01/TrusTa01/main/assets/lang/seg-ru-off.svg" alt="Русский"></a>

</div>

This folder is one half of the monorepo; the storefront is in [`frontend/`](../frontend/README.md). The [main README](../README.md) covers the whole project and the key decisions.

## Run

Requirements: Node.js **22.13+** (the built-in `node:sqlite` module). No database server is needed.

```bash
npm install
npm run dev           # http://localhost:3333, restarts on file changes
```

On the first start the database file is created and filled from `data/catalog.json`.

| Command | What it does |
|---|---|
| `npm start` | Starts the API |
| `npm run dev` | Starts the API with `node --watch` |
| `npm run seed` | Drops the tables, recreates them and fills them from `data/catalog.json` |
| `npm test` | Runs the tests on `node:test` |

## Settings

Defaults are in [`.env.example`](.env.example). The server reads `.env` from this folder if it exists; real environment variables take priority.

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3333` | API port |
| `DB_PATH` | `data/garden-shop.sqlite` | SQLite file, relative to `backend/`; `:memory:` keeps the database in memory |
| `CORS_ORIGIN` | `*` | Allowed origins, comma-separated |

## API

Bodies are JSON, at most 10 KB.

| Method | Path | Answer |
|---|---|---|
| GET | `/categories/all` | All categories |
| GET | `/categories/:id` | `{ category, data }`: the category and its products |
| GET | `/products/all` | All products |
| GET | `/products/:id` | One product, in an array (as in the original API) |
| POST | `/order/send` | Order, answers `{ "status": "OK", "message": "request processed" }` |
| POST | `/sale/send` | Coupon request, same answer |
| GET | `/category_img/*`, `/product_img/*` | Images from `public/` |

Order body:

```json
{
  "name": "Anna",
  "phone": "+1 555 123-45-67",
  "email": "anna@example.com",
  "products": [{ "id": 3, "quantity": 2 }]
}
```

A coupon request is the same without `products`. Rules: `name` 1–100 characters; `phone` 5–30 characters of digits, spaces and `+ ( ) - .`; `email` contains `@`; `products` is optional, 1–100 items, `quantity` 1–999.

`:id` must be a positive integer without a sign or leading zeros (`1`, `35`); `abc`, `0`, `-1`, `1.5`, `01` give `400`.

### Errors

Every error has the same shape:

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Invalid request body: email must be an e-mail address", "details": [] } }
```

| Code | Status | When |
|---|---|---|
| `VALIDATION_ERROR` | 400 | Path parameter or body fails the zod schema; `details` lists every problem |
| `INVALID_JSON` | 400 | Body is not valid JSON |
| `PAYLOAD_TOO_LARGE` | 413 | Body is over 10 KB |
| `NOT_FOUND` | 404 | Unknown route, category, product or image |
| `INTERNAL_ERROR` | 500 | Anything unexpected; the details go to the server log only |

## How it works

```mermaid
flowchart LR
    R["Routes<br/>+ validate(zod)"] --> C["Controllers"]
    C --> S["Services"]
    S --> RP["Repositories<br/>prepared queries"]
    RP --> DB[("SQLite<br/>node:sqlite")]
    R -. "errors" .-> E["errorHandler"]
```

**Modules.** `categories`, `products` and `orders` each have routes, a controller and a service; the catalog modules also have a repository. Each layer is made by a factory that receives its dependencies, so `createApp({ db, publicDir, corsOrigin })` wires everything together without global state and without opening a port. The tests and the frontend demo build use it directly.

**Validation.** The `validate()` middleware checks `req.params` and `req.body` with zod and puts the parsed values into `req.valid`. Controllers read only from `req.valid`.

**Database.** `schema.sql` creates two tables. The schema itself checks that a price is not negative and that a discount price is not above the price; `products.category_id` is a foreign key with an index. Queries are prepared once when a repository is created and take named parameters.

**Seeding.** `data/catalog.json` is the single source of the catalog (5 categories, 35 products). On start `prepareDatabase()` creates the schema and fills the tables if they are empty; `npm run seed` rebuilds them from scratch in one transaction. `scripts/export-legacy-db.js` is a one-off script that moved the catalog from the original course database into this JSON.

**Orders are not stored.** Validation happens in the route; `orders.service.js` only returns the acknowledgement the storefront expects. Saving orders or sending notifications would go there, and the routes and the storefront would stay as they are.

**Shutdown.** On `SIGINT` or `SIGTERM` the server stops accepting connections, closes the database and exits.

## Testing

```bash
npm test
```

35 tests on `node:test` and supertest. The app is built with `createTestApp()` on a fresh in-memory database filled from `data/catalog.json`.

- `catalog.test.js`: catalog endpoints return exactly what the original API returned (saved responses in `test/fixtures/legacy/`); fractional prices and empty discounts survive the round trip; bad and unknown IDs; images, a missing image, CORS headers and unknown routes.
- `orders.test.js`: both POST endpoints with a valid body, a missing body, an empty name, a bad phone or e-mail and broken JSON, and neither answers `GET`; for orders also a list of items, a non-positive quantity and an oversized body.

## Structure

```
backend/
├── data/catalog.json        # catalog the database is filled from
├── public/                  # category_img/, product_img/
├── scripts/
│   └── export-legacy-db.js  # one-off export from the old database
├── src/
│   ├── server.js            # entry point: config, database, port, shutdown
│   ├── app.js               # createApp(): middleware, modules, error handlers
│   ├── config/              # .env loading and checks for PORT, DB_PATH, CORS_ORIGIN
│   ├── db/                  # schema.sql, connection and seeding, seed.js
│   ├── middleware/          # validate (zod), errors (HttpError, error handler)
│   └── modules/
│       ├── categories/      # routes, controller, service, repository
│       ├── products/        # routes, controller, service, repository
│       └── orders/          # routes, controller, service, zod schemas
└── test/
    ├── catalog.test.js
    ├── orders.test.js
    ├── helpers.js           # createTestApp(), legacy fixtures
    └── fixtures/legacy/     # saved responses of the original API
```
