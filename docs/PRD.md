# Product Requirements Document — Smart Basket

**Version:** 1.1  
**Date:** 2026-05-22  
**Status:** Draft

---

## 1. Overview

Smart Basket is a product catalog and shopping application where authorized users can add and manage products, and any registered user can browse, add items to a cart, and check out using pre-loaded in-app credits. There is no real-money payment integration; all transactions occur through a virtual credit system.

---

## 2. Goals

- Provide a controlled product addition flow restricted to users with the Product Manager role.
- Enable a seamless, self-contained shopping experience using virtual credits.
- Keep the system simple — no payment gateway, no invoicing, no refund workflows.

---

## 3. User Roles

| Role | Description |
|---|---|
| **Shopper** | Default role for any registered user. Can browse products, manage cart, top up credits, and check out. |
| **Product Manager** | An assigned role. Can do everything a Shopper can, plus add new products. |

Role assignment is done by an admin (out of scope for v1 UI — assigned directly in the database or via a backend script). A user holds exactly one role at a time.

---

## 4. Feature Areas

### 4.1 Authentication & Role-Based Access

- Users register and log in with email + password.
- Standard session management (JWT or session cookie).
- The JWT/session payload includes the user's role (`shopper` or `product_manager`).
- Protected routes and API endpoints check the role server-side on every request.
- A Shopper attempting to access the Add Product screen is redirected to the catalog with an "Access denied" message.
- The **Add Product** nav item is only visible to users with the `product_manager` role.

---

### 4.2 Add / Edit Product Screen

Accessible only to users with the `product_manager` role.

The same screen is used for both creating and editing a product. When editing, all fields are pre-populated with the existing values.

**Fields:**

| Field | Type | Required | Notes |
|---|---|---|---|
| Product Name | Text | Yes | Max 100 characters |
| Description | Textarea | No | Max 500 characters |
| Price (in credits) | Number | Yes | Positive integer; represents credit cost |
| Category | Select / Text | No | Free-form or predefined list |
| Product Image | File upload | No | Single image; JPEG/PNG; max 2 MB |
| Stock Quantity | Number | Yes | 0 = out of stock |

**Actions:**
- **Save Product** — validates and persists the product (create or update); shows success confirmation.
- **Deactivate Product** *(edit mode only)* — marks the product as inactive; it is immediately hidden from the catalog. A confirmation prompt is shown before deactivating.
- **Cancel** — returns to the previous screen without saving.

**Permissions:**
- A Product Manager can only edit or deactivate products they created (`created_by = current user`).
- Attempting to edit another manager's product returns a 403 error.

---

### 4.3 Product Catalog / Browse Screen

- Displays all active products as a grid or list (name, image, price in credits, stock status).
- Basic search by name.
- Filter by category.
- Tapping a product opens a **Product Detail** screen with full description, image, price, and an **Add to Cart** button.
- Out-of-stock products are visible in the catalog and their detail page is fully accessible, but the **Add to Cart** button is replaced with an "Out of Stock" label.
- Product Managers see an **Edit** button on the detail page for products they created.

---

### 4.4 Shopping Cart

- Persistent per user (survives page refresh / re-login).
- Displays: product name, unit price (credits), quantity, line total, and cart grand total.
- User can change quantity or remove items.
- Cart shows a warning if the user's credit balance is insufficient for the total.
- **Checkout button** is disabled when balance < cart total or cart is empty.

---

### 4.5 Checkout Flow

1. User taps **Checkout** from the cart.
2. Order summary screen shows items, quantities, and grand total in credits.
3. User confirms with **Place Order**.
4. System validates:
   - Credit balance ≥ order total.
   - All items still in stock at required quantities.
5. On success:
   - Credits are deducted from the user's balance.
   - Stock quantities are decremented.
   - Order is recorded with a status of **Completed**.
   - User sees a confirmation screen with order ID and updated balance.
6. On failure (insufficient credits or stock changed):
   - User is returned to the cart with a clear error message.
   - No credits are deducted.

**Out of scope:** Order history UI (v1), cancellations, refunds, partial fulfillment.

---

### 4.6 Profile Screen & Credits

**Profile screen displays:**
- Display name, email (read-only).
- Current credit balance (prominently).
- Add Credits section.

**Add Credits:**

- User enters a credit amount to add (e.g., 100, 500, 1000).
- Predefined quick-select buttons for common amounts (100 / 500 / 1000 / Custom).
- Tapping **Add** immediately increases the balance — no payment step.
- There is no maximum credit balance; users may accumulate any amount.
- A simple log of credit top-ups is shown (date, amount added) for transparency.

> Since there is no payment management, the Add Credits action is effectively free and self-serve. This is intentional for v1.

---

## 5. Screens Summary

| Screen | Access |
|---|---|
| Register / Login | Public |
| Product Catalog | Authenticated (any role) |
| Product Detail | Authenticated (any role) |
| Shopping Cart | Authenticated (any role) |
| Checkout | Authenticated (any role) |
| Order Confirmation | Authenticated (any role) |
| Profile & Credits | Authenticated (any role) |
| Add Product | `product_manager` role only |
| Edit / Deactivate Product | `product_manager` role only, own products only |

---

## 6. Data Models (Logical)

### User
```
id, email, password_hash, display_name, role (shopper | product_manager), credit_balance, created_at
```

### Product
```
id, name, description, price_credits, category, image_url, stock_quantity, created_by, created_at, is_active
```

### Cart
```
id, user_id, items: [{ product_id, quantity }], updated_at
```

### Order
```
id, user_id, items: [{ product_id, quantity, unit_price_credits }], total_credits, status, created_at
```

### CreditTransaction
```
id, user_id, amount, type (credit_add | purchase), reference_order_id (nullable), created_at
```

---

## 7. Non-Functional Requirements

| Area | Requirement |
|---|---|
| Role Enforcement | Role checked server-side on every protected API endpoint and page route; client-side hiding is UI-only |
| Credit Consistency | Credit deduction and stock decrement must be atomic (single transaction) |
| Input Validation | All form inputs validated client-side and server-side |
| Image Storage | Product images stored in object storage (e.g., S3-compatible); URLs stored in DB |
| Responsiveness | UI works on desktop and mobile browsers |

---

## 8. Out of Scope (v1)

- Real payment processing or integration with any payment gateway.
- Order history / order management screen.
- Email notifications (order confirmation, credit top-up receipt).
- Admin dashboard for managing users or promoting roles via UI (role assignment is done directly in the database).
- Product editing or deletion after publishing.
- Ratings, reviews, or wishlists.
- Multi-image support for products.

---

## 9. Decisions Log

| Question | Decision |
|---|---|
| Maximum credit balance? | No limit — users may hold any amount |
| Out-of-stock product visibility? | Shown in catalog and detail page; Add to Cart replaced with "Out of Stock" label |
| Can Product Managers edit/deactivate their own products? | Yes — edit and deactivate are available for products the manager created |
