# 📄 REST API Contracts

---

# GET /api/products

**Auth Required:** No

## Success Response - 200

```json
{
  "success": true,
  "products": [
    {
      "id": 1,
      "name": "T-Shirt",
      "price": 499
    }
  ]
}
```

## Error Responses

| Status | Error Code | Description |
|--------|-------------|-------------|
| 400 | INVALID_QUERY | Invalid search query |
| 500 | INTERNAL_ERROR | Server error |

---

# POST /api/auth/register

**Auth Required:** No

## Request

```json
{
  "name": "Yashika",
  "email": "yashi@test.com",
  "password": "password123"
}
```

## Success Response - 201

```json
{
  "success": true,
  "message": "User registered successfully"
}
```

## Error Responses

| Status | Error Code | Description |
|--------|-------------|-------------|
| 400 | VALIDATION_ERROR | Missing fields |
| 409 | EMAIL_EXISTS | Email already registered |
| 500 | INTERNAL_ERROR | Server error |

---

# POST /api/auth/login

## Success Response - 200

```json
{
  "token": "jwt_token"
}
```

## Errors

| Status | Error Code | Description |
|--------|-------------|-------------|
| 401 | INVALID_CREDENTIALS | Wrong email/password |
| 404 | USER_NOT_FOUND | User missing |
| 500 | INTERNAL_ERROR | Server error |

---

# GET /api/orders/history

**Auth Required:** Yes

## Success Response

```json
{
  "orders": []
}
```

## Errors

| Status | Error Code | Description |
|--------|-------------|-------------|
| 401 | UNAUTHORIZED | Missing token |
| 404 | NO_ORDERS | No orders found |
| 500 | INTERNAL_ERROR | Server error |

---

# POST /api/cart/checkout

**Auth Required:** Yes

## Request

```json
{
  "productId": 1,
  "quantity": 2,
  "couponCode": "SAVE10"
}
```

## Success Response

```json
{
  "success": true,
  "message": "Order placed successfully"
}
```

## Errors

| Status | Error Code | Description |
|--------|-------------|-------------|
| 400 | INVALID_COUPON | Coupon invalid |
| 400 | OUT_OF_STOCK | Insufficient stock |
| 401 | UNAUTHORIZED | Missing token |
| 500 | INTERNAL_ERROR | Server error |

---

# PATCH /api/orders/:id/status

## Success Response

```json
{
  "success": true
}
```

## Errors

| Status | Error Code | Description |
|--------|-------------|-------------|
| 401 | ADMIN_ONLY | Admin access required |
| 404 | ORDER_NOT_FOUND | Invalid order |
| 500 | INTERNAL_ERROR | Server error |

---

# GET /api/health

## Success Response

```json
{
  "status": "healthy"
}
```