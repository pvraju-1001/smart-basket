# Technical Requirements Document — Smart Basket (Overview)

**Version:** 1.0  
**Date:** 2026-05-22  
**Status:** Draft

---

## 1. System Architecture

Smart Basket follows a standard SPA + REST API architecture.

```
┌─────────────────────────┐        HTTPS / JSON        ┌──────────────────────────┐
│   React SPA             │  ─────────────────────────▶ │   Spring Boot REST API   │
│   (client/)             │ ◀─────────────────────────  │   (server/)              │
└─────────────────────────┘                             └──────────┬───────────────┘
                                                                   │
                                                        ┌──────────▼───────────┐
                                                        │     PostgreSQL        │
                                                        │  (primary DB +        │
                                                        │   image bytea cols)   │
                                                        └──────────────────────┘
```

- The React SPA runs in the browser and communicates with the backend exclusively via REST API.
- The Spring Boot server owns all business logic, data persistence, and security enforcement.
- Product images are stored as `bytea` in PostgreSQL alongside product metadata — no separate file system or object storage.

---

## 2. Tech Stack Summary

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, TypeScript |
| Backend | Spring Boot 3.x, Java 21 |
| Database | PostgreSQL 16 |
| Auth | JWT (RS256 or HS256) |
| Image Storage | PostgreSQL `bytea` column (no external storage) |
| Build — client | Vite |
| Build — server | Maven |

---

## 3. Monorepo Layout

```
smart-basket/
├── client/          ← React frontend
├── server/          ← Spring Boot backend
└── docs/            ← PRD, TRD files
```

`client/` and `server/` are independent projects. They share no build tooling or dependencies.

---

## 4. Authentication Design

- On login, the server issues a signed JWT containing: `userId`, `email`, `role`.
- The client stores the token in `localStorage` and attaches it as `Authorization: Bearer <token>` on every API request.
- Token expiry: **24 hours** (configurable).
- Role enforcement happens server-side (Spring Security). Client-side role checks are UI convenience only.
- No refresh token in v1 — users re-login after expiry.

---

## 5. REST API Base URL

| Environment | Base URL |
|---|---|
| Development | `http://localhost:8080/api` |
| Production | `https://<domain>/api` |

---

## 6. API Endpoints

### Auth
| Method | Path | Role | Description |
|---|---|---|---|
| POST | `/auth/register` | Public | Register new user (default role: `shopper`) |
| POST | `/auth/login` | Public | Login, returns JWT |

### Products
| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/products` | Authenticated | List active products (supports `?search=` and `?category=`) |
| GET | `/products/{id}` | Authenticated | Get product detail (no image bytes) |
| GET | `/products/{id}/image` | Authenticated | Stream product image (`Content-Type` from stored MIME type) |
| POST | `/products` | `product_manager` | Create product (`multipart/form-data`) |
| PUT | `/products/{id}` | `product_manager` (own) | Update product (`multipart/form-data`) |
| PATCH | `/products/{id}/deactivate` | `product_manager` (own) | Deactivate product |

### Cart
| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/cart` | Authenticated | Get current user's cart |
| POST | `/cart/items` | Authenticated | Add item to cart |
| PUT | `/cart/items/{productId}` | Authenticated | Update item quantity |
| DELETE | `/cart/items/{productId}` | Authenticated | Remove item from cart |

### Checkout
| Method | Path | Role | Description |
|---|---|---|---|
| POST | `/orders/checkout` | Authenticated | Place order, deduct credits, decrement stock |

### Profile & Credits
| Method | Path | Role | Description |
|---|---|---|---|
| GET | `/users/me` | Authenticated | Get current user profile + balance |
| POST | `/users/me/credits` | Authenticated | Add credits to balance |
| GET | `/users/me/credit-transactions` | Authenticated | List credit top-up history |

---

## 7. Standard Response Envelope

All API responses follow this shape:

```json
{
  "success": true,
  "data": { ... },
  "error": null
}
```

Errors:
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "INSUFFICIENT_CREDITS",
    "message": "Your credit balance is too low to complete this order."
  }
}
```

---

## 8. Common HTTP Status Codes

| Status | When |
|---|---|
| 200 | Successful GET / PATCH |
| 201 | Successful POST (resource created) |
| 400 | Validation error |
| 401 | Missing or invalid JWT |
| 403 | Authenticated but insufficient role or ownership |
| 404 | Resource not found |
| 409 | Conflict (e.g., out-of-stock at checkout) |
| 500 | Unexpected server error |

---

## 9. Environment Variables

### Client (`client/.env`)
```
VITE_API_BASE_URL=http://localhost:8080/api
```

### Server (`server/src/main/resources/application.properties`)
```
spring.datasource.url=jdbc:postgresql://localhost:5432/smart_basket
spring.datasource.username=...
spring.datasource.password=...
jwt.secret=...
jwt.expiry-hours=24
```
