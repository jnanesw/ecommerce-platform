# E-Commerce Application Architecture

## 🏗️ System Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                           PRESENTATION LAYER (Frontend)                       │
│                    React + Redux + React Router + Tailwind CSS                │
└──────────────────────────────────────────┬───────────────────────────────────┘
                                           │ HTTP/REST API
┌──────────────────────────────────────────▼───────────────────────────────────┐
│                         API LAYER (Controllers)                               │
├──────────────────────────────────────────────────────────────────────────────┤
│  AuthController  │ ProductController │ CartController │ OrderController      │
│  CategoryController  │ AddressController                                      │
└──────────────────────────┬──────────────────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────────────────┐
│                    BUSINESS LOGIC LAYER (Services)                           │
├──────────────────────────────────────────────────────────────────────────────┤
│ ProductService │ CartService │ OrderService │ CategoryService               │
│ AddressService │ StripeService │ FileService                                 │
└──────────────────────────┬──────────────────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────────────────┐
│                  DATA ACCESS LAYER (Repositories)                            │
├──────────────────────────────────────────────────────────────────────────────┤
│ UserRepo │ ProductRepo │ CartRepo │ OrderRepo │ AddressRepo                 │
│ CategoryRepo │ PaymentRepo │ RoleRepo │ CartItemRepo │ OrderItemRepo        │
└──────────────────────────┬──────────────────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────────────────┐
│                     DATABASE LAYER (PostgreSQL/MySQL)                        │
└──────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│                      SECURITY LAYER (JWT + Spring Security)                  │
├──────────────────────────────────────────────────────────────────────────────┤
│ JwtUtils │ AuthTokenFilter │ UserDetailsImpl │ AuthEntryPointJwt             │
└──────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│                     CONFIGURATION LAYER (Spring Config)                      │
├──────────────────────────────────────────────────────────────────────────────┤
│ SecurityConfig │ AppConfig │ WebConfig │ AppConstants                        │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 📊 Database Entity Relationships

```
                              ┌──────────────┐
                              │  Category    │
                              └──────┬───────┘
                                     │ 1:Many
                                     │
        ┌────────────┐     ┌─────────▼──────────┐
        │   Role     │     │     Product        │
        └─────┬──────┘     └────┬───────┬───────┘
              │                 │       │
          Many:Many         Many:1  Many:1
              │                 │       │
              │        ┌────────┴───┐   │
              │        │   Seller   │   │
              │        │   (User)   │   │
              │        └────┬───────┘   │
              │             │           │
        ┌─────▼─────┐       │     ┌─────▼──────────┐
        │   User    │◄──────┘     │  CartItem      │
        └─┬──┬──┬───┘             └─────┬────┬─────┘
          │  │  │ 1:1                   │    │
          │  │  └──────────┐      Many:1  Many:1
          │  │             │            │    │
          │  │          ┌──▼──┐         │    │
          │  │          │Cart │         │    │
          │  │          └──┬──┘         │    │
          │  │ 1:Many      │   ┌────────┘    │
          │  │             │   │             │
          │  │             │   └─────────────┘
          │  │ 1:Many      │
          │  │             ▼
          │  │         ┌──────────┐
          │  │         │OrderItem │
          │  │         └────┬─────┘
          │  │              │
          │  │         Many:1
          │  │              │
          │  │         (ref to Product)
          │  │
          │  └──1:Many──┐
          │             │
          │          ┌──▼────────┐
          │          │  Address  │
          │          └──┬────────┘
          │             │
          │          Many:1
          │             │
          │         ┌────▼────┐
          │         │  Order  │
          │         └────┬─────┘
          │              │ 1:1
          │              ▼
          │         ┌──────────┐
          │         │ Payment  │
          │         │ (Stripe) │
          │         └──────────┘
          │
          └─────1:1──────┐
                         │
                         ▼
                    ┌────────┐
                    │  Cart  │
                    └────────┘
```

---

## 📋 Quick Reference

### **Controllers (API Entry Points)**
| Controller | Endpoints | Purpose |
|-----------|-----------|---------|
| **AuthController** | /api/auth/signin, /signup | User login & registration |
| **ProductController** | /api/products, /admin/products | Product management |
| **CartController** | /api/carts | Shopping cart operations |
| **OrderController** | /api/order | Order placement & payment |
| **CategoryController** | /api/categories | Category management |
| **AddressController** | /api/addresses | User addresses |

### **Services (Business Logic)**
| Service | Functions |
|---------|-----------|
| **ProductService** | Search, filter, add, update, delete products |
| **CartService** | Add/remove items, calculate total, validate stock |
| **OrderService** | Create orders, map cart→order, update inventory |
| **AddressService** | CRUD operations for user addresses |
| **StripeService** | Handle Stripe payment processing |
| **CategoryService** | Manage product categories |
| **FileService** | Handle image uploads |

### **Key Entities**
- **User** - 1:1 Cart, 1:Many Addresses, 1:Many Products (seller)
- **Product** - Many:1 Category, Many:1 User (seller), 1:Many CartItems
- **Cart** - 1:1 User, 1:Many CartItems
- **Order** - Many:1 Address, 1:Many OrderItems, 1:1 Payment
- **Address** - Many:1 User
- **Payment** - 1:1 Order (Stripe integration)

---

## 🔐 Security & Authentication

**JWT Flow:**
1. User login → Credentials validated → JWT token generated
2. Token stored in frontend
3. Token sent in `Authorization: Bearer {token}` header
4. AuthTokenFilter validates token on each request
5. User authorities set in SecurityContext

**Roles:**
- `ADMIN` - Full access
- `SELLER` - Can create/manage products
- `USER` - Browse & purchase

---

## 🌊 Main Data Flows

### 1. **Product Browsing**
```
GET /api/products 
  → ProductController 
    → ProductService (apply filters/sorting/pagination)
      → ProductRepo (query DB)
        → Return paginated ProductDTOs
```

### 2. **Add to Cart**
```
POST /api/carts/products/{id}/quantity/{qty}
  → CartController
    → CartService (validate stock)
      → Create CartItem
        → Update cart total
          → Return CartDTO
```

### 3. **Place Order**
```
POST /api/order/users/payments/{method}
  → OrderController
    → OrderService (TRANSACTIONAL)
      → Create Order
      → Create Payment
      → Create OrderItems
      → Update Product quantity
      → Clear Cart
        → Return OrderDTO
```

### 4. **User Login**
```
POST /api/auth/signin
  → AuthController
    → AuthenticationManager
      → UserDetailsService (load user)
        → Validate password
          → JwtUtils (generate token)
            → Return JWT
```

---

## 📦 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Spring Boot 3.5.3 |
| **Security** | Spring Security + JWT (JJWT) |
| **Database** | PostgreSQL / MySQL + Hibernate JPA |
| **ORM** | Spring Data JPA |
| **DTO Mapping** | ModelMapper |
| **Validation** | Jakarta Bean Validation |
| **Payment** | Stripe API |
| **Logging** | SLF4J + Logback |
| **File Upload** | MultipartFile (local storage) |

---

## 🔄 Transaction Management

Critical operations are marked `@Transactional`:
- Order placement (ensures all-or-nothing)
- Cart updates
- Inventory management

If any step fails → entire transaction rolls back

---

## ✅ Summary

- **Layered Architecture** - Clean separation of concerns
- **JWT Authentication** - Stateless, scalable security
- **RBAC** - Different access levels per role
- **Transactional Operations** - Data consistency
- **Pagination & Sorting** - Performance optimization
- **Global Exception Handling** - Consistent error responses
- **DTO Pattern** - API isolation from entities
- **Stripe Integration** - Secure payment processing

