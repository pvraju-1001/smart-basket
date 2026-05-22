# Technical Requirements Document — Frontend (React)

**Version:** 1.0  
**Date:** 2026-05-22  
**Status:** Draft  
**Folder:** `client/`

---

## 1. Tech Stack

| Tool | Version | Purpose |
|---|---|---|
| React | 18.x | UI framework |
| TypeScript | 5.x | Type safety |
| Vite | 5.x | Build tool and dev server |
| React Router | v6 | Client-side routing |
| Axios | latest | HTTP client |
| React Query (TanStack Query) | v5 | Server state, caching, loading/error states |
| Zustand | latest | Client-only UI state (auth token, cart badge count) |
| React Hook Form | latest | Form state and validation |
| Zod | latest | Schema validation (paired with React Hook Form) |
| Tailwind CSS | v3 | Styling |
| shadcn/ui | latest | Pre-built accessible UI components |

---

## 2. Project Structure

```
client/
├── public/
├── src/
│   ├── api/                  ← Axios instance + per-resource API functions
│   │   ├── axios.ts
│   │   ├── auth.api.ts
│   │   ├── products.api.ts
│   │   ├── cart.api.ts
│   │   ├── orders.api.ts
│   │   └── users.api.ts
│   ├── components/           ← Shared, reusable UI components
│   │   ├── layout/
│   │   │   ├── Navbar.tsx
│   │   │   └── PageWrapper.tsx
│   │   ├── product/
│   │   │   ├── ProductCard.tsx
│   │   │   └── ProductForm.tsx
│   │   └── ui/               ← shadcn/ui re-exports
│   ├── hooks/                ← Custom React hooks
│   │   ├── useAuth.ts
│   │   └── useCart.ts
│   ├── pages/                ← One file per route/screen
│   │   ├── LoginPage.tsx
│   │   ├── RegisterPage.tsx
│   │   ├── CatalogPage.tsx
│   │   ├── ProductDetailPage.tsx
│   │   ├── AddProductPage.tsx
│   │   ├── EditProductPage.tsx
│   │   ├── CartPage.tsx
│   │   ├── CheckoutPage.tsx
│   │   ├── OrderConfirmationPage.tsx
│   │   └── ProfilePage.tsx
│   ├── routes/
│   │   ├── AppRouter.tsx     ← Route definitions
│   │   ├── ProtectedRoute.tsx       ← Redirects to /login if not authenticated
│   │   └── RoleRoute.tsx            ← Redirects to /catalog if wrong role
│   ├── store/
│   │   └── authStore.ts      ← Zustand store: JWT, user info, role
│   ├── types/                ← TypeScript interfaces matching API models
│   │   ├── user.types.ts
│   │   ├── product.types.ts
│   │   ├── cart.types.ts
│   │   └── order.types.ts
│   ├── utils/
│   │   └── formatCredits.ts
│   ├── App.tsx
│   └── main.tsx
├── index.html
├── tailwind.config.ts
├── tsconfig.json
├── vite.config.ts
└── .env
```

---

## 3. Routing

| Path | Component | Guard |
|---|---|---|
| `/login` | `LoginPage` | Public (redirect to `/catalog` if already logged in) |
| `/register` | `RegisterPage` | Public |
| `/catalog` | `CatalogPage` | `ProtectedRoute` |
| `/products/:id` | `ProductDetailPage` | `ProtectedRoute` |
| `/products/new` | `AddProductPage` | `RoleRoute` (`product_manager`) |
| `/products/:id/edit` | `EditProductPage` | `RoleRoute` (`product_manager`) |
| `/cart` | `CartPage` | `ProtectedRoute` |
| `/checkout` | `CheckoutPage` | `ProtectedRoute` |
| `/orders/:id/confirmation` | `OrderConfirmationPage` | `ProtectedRoute` |
| `/profile` | `ProfilePage` | `ProtectedRoute` |

---

## 4. Authentication Flow

1. On login success, store JWT in `localStorage` and decode the payload to extract `userId`, `email`, `role`.
2. Persist these in the Zustand `authStore`.
3. `axios.ts` attaches the token via a request interceptor:
   ```ts
   axiosInstance.interceptors.request.use(config => {
     const token = authStore.getState().token;
     if (token) config.headers.Authorization = `Bearer ${token}`;
     return config;
   });
   ```
4. A 401 response interceptor clears the store and redirects to `/login`.
5. On app load (`App.tsx`), rehydrate auth state from `localStorage` if a valid (non-expired) token exists.

---

## 5. State Management

| State | Tool | Why |
|---|---|---|
| Auth token + user info | Zustand | Needs to be accessible outside React tree (Axios interceptor) |
| Server data (products, cart, profile) | React Query | Handles caching, refetching, loading/error states automatically |
| Form state | React Hook Form | Local to each form component |
| Cart badge count | Derived from React Query cart data | No separate store needed |

---

## 6. Key Components

### `ProtectedRoute`
Wraps any route that requires authentication. Redirects to `/login` if no valid token.

### `RoleRoute`
Wraps routes that require `product_manager`. Redirects to `/catalog` with a toast if role does not match.

### `ProductForm`
Shared form used by both `AddProductPage` and `EditProductPage`. Receives initial values as props (empty for add, populated for edit). Handles image upload with preview.

### `ProductCard`
Displays product in catalog grid. Shows "Out of Stock" badge when `stockQuantity === 0`. Shows Edit icon for `product_manager` users on their own products.

### `Navbar`
Shows the **Add Product** link only when `role === 'product_manager'`. Shows cart icon with badge. Shows credit balance for quick reference.

---

## 7. Forms & Validation

All forms use React Hook Form + Zod resolver.

### Register / Login
```ts
z.object({
  email: z.string().email(),
  password: z.string().min(6),
  displayName: z.string().min(1).optional(), // register only
})
```

### Add / Edit Product
```ts
z.object({
  name: z.string().min(1).max(100),
  description: z.string().max(500).optional(),
  priceCredits: z.number().int().positive(),
  category: z.string().optional(),
  stockQuantity: z.number().int().min(0),
  image: z.instanceof(File).optional(),
})
```

### Add Credits
```ts
z.object({
  amount: z.number().int().positive(),
})
```

---

## 8. API Layer (`src/api/`)

All API functions return typed promises. Example:

```ts
// products.api.ts
export const getProducts = (params?: { search?: string; category?: string }) =>
  axiosInstance.get<ApiResponse<Product[]>>('/products', { params }).then(r => r.data.data);

export const createProduct = (data: FormData) =>
  axiosInstance.post<ApiResponse<Product>>('/products', data).then(r => r.data.data);

// Image is fetched directly by the browser via <img src> — no API function needed.
export const getProductImageUrl = (productId: string) =>
  `${import.meta.env.VITE_API_BASE_URL}/products/${productId}/image`;
```

Product images are stored as `bytea` in the database and served by the backend at `GET /api/products/{id}/image`. The frontend renders them using:

```tsx
{product.hasImage && (
  <img src={getProductImageUrl(product.id)} alt={product.name} />
)}
```

Image **upload** still uses `multipart/form-data` — the browser sends the file bytes; the backend stores them directly in the DB. No base64 encoding is used anywhere.

---

## 9. TypeScript Types

```ts
// user.types.ts
export type Role = 'shopper' | 'product_manager';

export interface User {
  id: string;
  email: string;
  displayName: string;
  role: Role;
  creditBalance: number;
}

// product.types.ts
export interface Product {
  id: string;
  name: string;
  description?: string;
  priceCredits: number;
  category?: string;
  hasImage: boolean;    // true if image bytes exist in DB; use getProductImageUrl(id) for src
  stockQuantity: number;
  isActive: boolean;
  createdBy: string;
}

// cart.types.ts
export interface CartItem {
  productId: string;
  product: Product;
  quantity: number;
}

export interface Cart {
  items: CartItem[];
  total: number;
}

// order.types.ts
export interface Order {
  id: string;
  items: { product: Product; quantity: number; unitPriceCredits: number }[];
  totalCredits: number;
  status: 'completed';
  createdAt: string;
}
```

---

## 10. Error Handling

- Axios response interceptor maps `error.response.data.error.message` into user-facing toasts.
- React Query `onError` callbacks trigger toasts for query/mutation failures.
- Form validation errors render inline below each field.
- 403 responses show a "You don't have permission" toast and redirect to `/catalog`.

---

## 11. Non-Functional

| Area | Decision |
|---|---|
| Code splitting | Vite lazy-loads each page via `React.lazy` + `Suspense` |
| Environment config | All env vars prefixed `VITE_` in `.env` |
| Linting | ESLint + Prettier |
| No SSR | Pure client-side rendering; no Next.js |
