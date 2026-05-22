# Technical Requirements Document — Backend (Spring Boot)

**Version:** 1.0  
**Date:** 2026-05-22  
**Status:** Draft  
**Folder:** `server/`

---

## 1. Tech Stack

| Tool | Version | Purpose |
|---|---|---|
| Java | 21 | Language |
| Spring Boot | 3.x | Application framework |
| Spring Security | 6.x | JWT auth + role enforcement |
| Spring Data JPA | 3.x | ORM / repository layer |
| Hibernate | 6.x | JPA provider |
| PostgreSQL | 16 | Primary database |
| Flyway | latest | Database migrations |
| JJWT (io.jsonwebtoken) | 0.12.x | JWT creation and validation |
| Lombok | latest | Boilerplate reduction |
| MapStruct | latest | Entity ↔ DTO mapping |
| Maven | 3.9.x | Build tool |

---

## 2. Project Structure

```
server/
├── src/
│   ├── main/
│   │   ├── java/com/smartbasket/
│   │   │   ├── SmartBasketApplication.java
│   │   │   ├── config/
│   │   │   │   ├── SecurityConfig.java
│   │   │   │   ├── JwtConfig.java
│   │   │   │   └── WebConfig.java
│   │   │   ├── controller/
│   │   │   │   ├── AuthController.java
│   │   │   │   ├── UserController.java
│   │   │   │   ├── ProductController.java
│   │   │   │   ├── CartController.java
│   │   │   │   └── OrderController.java
│   │   │   ├── service/
│   │   │   │   ├── AuthService.java
│   │   │   │   ├── UserService.java
│   │   │   │   ├── ProductService.java
│   │   │   │   ├── CartService.java
│   │   │   │   └── OrderService.java
│   │   │   ├── repository/
│   │   │   │   ├── UserRepository.java
│   │   │   │   ├── ProductRepository.java
│   │   │   │   ├── CartRepository.java
│   │   │   │   ├── OrderRepository.java
│   │   │   │   └── CreditTransactionRepository.java
│   │   │   ├── entity/
│   │   │   │   ├── User.java
│   │   │   │   ├── Role.java                 ← enum: SHOPPER, PRODUCT_MANAGER
│   │   │   │   ├── Product.java
│   │   │   │   ├── Cart.java
│   │   │   │   ├── CartItem.java
│   │   │   │   ├── Order.java
│   │   │   │   ├── OrderItem.java
│   │   │   │   ├── CreditTransaction.java
│   │   │   │   └── CreditType.java           ← enum: CREDIT_ADD, PURCHASE
│   │   │   ├── dto/
│   │   │   │   ├── request/
│   │   │   │   │   ├── RegisterRequest.java
│   │   │   │   │   ├── LoginRequest.java
│   │   │   │   │   ├── ProductRequest.java
│   │   │   │   │   ├── AddCartItemRequest.java
│   │   │   │   │   ├── UpdateCartItemRequest.java
│   │   │   │   │   └── AddCreditsRequest.java
│   │   │   │   └── response/
│   │   │   │       ├── AuthResponse.java
│   │   │   │       ├── UserProfileResponse.java
│   │   │   │       ├── ProductResponse.java
│   │   │   │       ├── CartResponse.java
│   │   │   │       ├── OrderResponse.java
│   │   │   │       └── CreditTransactionResponse.java
│   │   │   ├── security/
│   │   │   │   ├── JwtFilter.java
│   │   │   │   └── JwtUtil.java
│   │   │   └── common/
│   │   │       ├── ApiResponse.java
│   │   │       └── GlobalExceptionHandler.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application-dev.properties
│   │       └── db/migration/
│   │           ├── V1__create_users.sql
│   │           ├── V2__create_products.sql
│   │           ├── V3__create_cart.sql
│   │           ├── V4__create_orders.sql
│   │           └── V5__create_credit_transactions.sql
│   └── test/
│       └── java/com/smartbasket/
└── pom.xml
```

---

## 3. JPA Entities

### User
```java
@Entity @Table(name = "users")
public class User {
    @Id @GeneratedValue UUID id;
    @Column(unique = true, nullable = false) String email;
    @Column(nullable = false) String passwordHash;
    String displayName;
    @Enumerated(EnumType.STRING) Role role; // SHOPPER | PRODUCT_MANAGER
    @Column(nullable = false) long creditBalance = 0;
    Instant createdAt;
}
```

### Product
```java
@Entity @Table(name = "products")
public class Product {
    @Id @GeneratedValue UUID id;
    @Column(nullable = false) String name;
    String description;
    @Column(nullable = false) int priceCredits;
    String category;
    @Lob @Column(columnDefinition = "bytea") byte[] imageData;
    String imageMimeType;           // e.g. "image/jpeg", "image/png"
    @Column(nullable = false) int stockQuantity;
    @ManyToOne @JoinColumn(name = "created_by") User createdBy;
    Instant createdAt;
    @Column(nullable = false) boolean isActive = true;
}
```

> `imageData` and `imageMimeType` are excluded from `ProductResponse` DTO. Images are served via a dedicated endpoint to avoid embedding large byte arrays in list/detail responses.

### Cart + CartItem
```java
@Entity @Table(name = "carts")
public class Cart {
    @Id @GeneratedValue UUID id;
    @OneToOne @JoinColumn(name = "user_id", unique = true) User user;
    @OneToMany(mappedBy = "cart", cascade = CascadeType.ALL, orphanRemoval = true)
    List<CartItem> items = new ArrayList<>();
    Instant updatedAt;
}

@Entity @Table(name = "cart_items")
public class CartItem {
    @Id @GeneratedValue UUID id;
    @ManyToOne Cart cart;
    @ManyToOne @JoinColumn(name = "product_id") Product product;
    @Column(nullable = false) int quantity;
}
```

### Order + OrderItem
```java
@Entity @Table(name = "orders")
public class Order {
    @Id @GeneratedValue UUID id;
    @ManyToOne @JoinColumn(name = "user_id") User user;
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL)
    List<OrderItem> items;
    @Column(nullable = false) long totalCredits;
    @Column(nullable = false) String status = "COMPLETED";
    Instant createdAt;
}

@Entity @Table(name = "order_items")
public class OrderItem {
    @Id @GeneratedValue UUID id;
    @ManyToOne Order order;
    @ManyToOne @JoinColumn(name = "product_id") Product product;
    int quantity;
    int unitPriceCredits;
}
```

### CreditTransaction
```java
@Entity @Table(name = "credit_transactions")
public class CreditTransaction {
    @Id @GeneratedValue UUID id;
    @ManyToOne @JoinColumn(name = "user_id") User user;
    long amount;
    @Enumerated(EnumType.STRING) CreditType type; // CREDIT_ADD | PURCHASE
    @ManyToOne @JoinColumn(name = "order_id", nullable = true) Order order;
    Instant createdAt;
}
```

---

## 4. Security

### JWT Filter (`JwtFilter`)
- Extends `OncePerRequestFilter`.
- Extracts `Authorization: Bearer <token>` header.
- Validates signature and expiry using `JwtUtil`.
- Sets `UsernamePasswordAuthenticationToken` in `SecurityContextHolder` with `userId` and `role` as authorities.

### Security Config (`SecurityConfig`)
```
Public:       POST /api/auth/register, POST /api/auth/login
Authenticated: All other /api/** routes
```

Role checks are enforced at the service layer using `@PreAuthorize`, not just at the route level.

### Method-Level Security Examples
```java
// ProductService
@PreAuthorize("hasAuthority('PRODUCT_MANAGER')")
public ProductResponse createProduct(...) { ... }

@PreAuthorize("hasAuthority('PRODUCT_MANAGER')")
public ProductResponse updateProduct(UUID id, ..., UUID currentUserId) {
    Product p = productRepository.findById(id).orElseThrow();
    if (!p.getCreatedBy().getId().equals(currentUserId)) throw new AccessDeniedException("...");
    ...
}
```

### Password Hashing
- `BCryptPasswordEncoder` (strength 12).

---

## 5. Checkout — Atomicity

The checkout operation must be atomic. `OrderService.checkout()` is annotated `@Transactional` and performs:

1. Load cart and validate it is non-empty.
2. For each cart item: check `product.stockQuantity >= requested quantity`. If any fail → throw `409 OutOfStockException`.
3. Calculate `total`.
4. Load user and check `user.creditBalance >= total`. If not → throw `400 InsufficientCreditsException`.
5. Deduct credits: `user.creditBalance -= total`.
6. Decrement stock for each item: `product.stockQuantity -= quantity`.
7. Create `Order` + `OrderItem` records.
8. Create `CreditTransaction` (type `PURCHASE`).
9. Clear the user's cart.
10. Return `OrderResponse`.

If any step throws, the transaction rolls back — no partial state.

---

## 6. Image Storage & Serving

Product images are stored as raw bytes in the `products.image_data` column (`bytea`) alongside `image_mime_type`.

**Upload (create / update product):**
- `ProductController` accepts `multipart/form-data`.
- The image `MultipartFile` is read as `byte[]` via `file.getBytes()` and saved directly on the `Product` entity.
- `imageMimeType` is set from `file.getContentType()`.

**Serving:**
- `GET /api/products/{id}/image` returns the raw bytes with the stored `Content-Type` header.
- The frontend uses this URL directly as the `src` of an `<img>` tag — no base64 encoding needed.

```java
@GetMapping("/{id}/image")
public ResponseEntity<byte[]> getImage(@PathVariable UUID id) {
    Product p = productRepository.findById(id).orElseThrow();
    if (p.getImageData() == null) return ResponseEntity.notFound().build();
    return ResponseEntity.ok()
        .contentType(MediaType.parseMediaType(p.getImageMimeType()))
        .body(p.getImageData());
}
```

**`ProductResponse` DTO** does NOT include `imageData` — it includes only a boolean `hasImage` so the frontend knows whether to render an `<img>` tag. This prevents large byte arrays from bloating list and detail responses.

---

## 7. API Response Wrapper

All controllers return `ResponseEntity<ApiResponse<T>>`:

```java
@Getter @AllArgsConstructor
public class ApiResponse<T> {
    private boolean success;
    private T data;
    private ErrorPayload error;

    public static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>(true, data, null);
    }
    public static <T> ApiResponse<T> fail(String code, String message) {
        return new ApiResponse<>(false, null, new ErrorPayload(code, message));
    }
}
```

---

## 8. Global Exception Handler

`@RestControllerAdvice` on `GlobalExceptionHandler` maps exceptions to responses:

| Exception | Status | Error Code |
|---|---|---|
| `MethodArgumentNotValidException` | 400 | `VALIDATION_ERROR` |
| `InsufficientCreditsException` | 400 | `INSUFFICIENT_CREDITS` |
| `OutOfStockException` | 409 | `OUT_OF_STOCK` |
| `EntityNotFoundException` | 404 | `NOT_FOUND` |
| `AccessDeniedException` | 403 | `FORBIDDEN` |
| `AuthenticationException` | 401 | `UNAUTHORIZED` |
| `Exception` (catch-all) | 500 | `INTERNAL_ERROR` |

---

## 9. CORS

`WebConfig` allows requests from `http://localhost:5173` (Vite dev server) in development.  
In production, restrict to the deployed frontend domain.

---

## 10. Database Migrations (Flyway)

Migrations live in `src/main/resources/db/migration/` and run automatically on startup.

| File | Creates |
|---|---|
| `V1__create_users.sql` | `users` table |
| `V2__create_products.sql` | `products` table |
| `V3__create_cart.sql` | `carts`, `cart_items` tables |
| `V4__create_orders.sql` | `orders`, `order_items` tables |
| `V5__create_credit_transactions.sql` | `credit_transactions` table |

---

## 11. application.properties

```properties
# Server
server.port=8080
spring.application.name=smart-basket

# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/smart_basket
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.open-in-view=false

# Flyway
spring.flyway.enabled=true

# JWT
jwt.secret=${JWT_SECRET}
jwt.expiry-hours=24

# CORS (dev)
cors.allowed-origins=http://localhost:5173
```

---

## 12. Maven Dependencies (pom.xml — key entries)

```xml
<dependencies>
  <dependency>spring-boot-starter-web</dependency>
  <dependency>spring-boot-starter-security</dependency>
  <dependency>spring-boot-starter-data-jpa</dependency>
  <dependency>spring-boot-starter-validation</dependency>
  <dependency>postgresql</dependency>
  <dependency>flyway-core</dependency>
  <dependency>jjwt-api + jjwt-impl + jjwt-jackson (0.12.x)</dependency>
  <dependency>lombok</dependency>
  <dependency>mapstruct</dependency>
</dependencies>
```
