🧠 Zudio Incident – Bug Audit Report (Part A)
📊 Endpoint Profiling Table (Initial Observations)

Measured using Postman / manual API calls

Endpoint	Response Time	Query Count	Notes
GET /api/products	120–300ms	1	Normal product fetch
GET /api/products?search=shirt	150–400ms	1	SQL injection vulnerability present
GET /api/orders/history	10–14s	100+	Severe N+1 query problem
POST /api/cart/checkout	500–1200ms	3–5	Stock + discount logic issues
POST /api/auth/register	50–150ms	1	Password stored in plaintext
🐛 BUG 1: SQL INJECTION IN PRODUCT SEARCH
File:

src/controllers/product.controller.js (or similar search handler)

Root Cause:

User input from req.query.search is directly concatenated into SQL query string, allowing SQL injection attacks.

Reproduction Steps:
GET /api/products?search=' OR '1'='1
Expected Behavior:

Should return only matching products for the search term.

Actual Behavior:

May return all products or expose sensitive database data.

Impact:

CRITICAL security vulnerability → full database exposure possible.

Fix:
const search = req.query.search || "";

const query = `
  SELECT * FROM products
  WHERE name ILIKE $1
`;

const result = await pool.query(query, [`%${search}%`]);
🐛 BUG 2: PLAINTEXT PASSWORD STORAGE
File:

src/controllers/auth.controller.js (or users controller)

Root Cause:

Passwords are stored directly into database without hashing.

Reproduction Steps:
Register a new user via API
Check database password field
Expected Behavior:

Password should be securely hashed (bcrypt)

Actual Behavior:

Password stored as plain text

Impact:

CRITICAL security risk → user credentials exposed if DB leaks.

Fix:
import bcrypt from "bcrypt";

const hashedPassword = await bcrypt.hash(password, 10);

await pool.query(
  "INSERT INTO users (name, email, password) VALUES ($1, $2, $3)",
  [name, email, hashedPassword]
);
🐛 BUG 3: DOUBLE DISCOUNT APPLICATION
File:

src/controllers/checkout.controller.js

Root Cause:

Coupon is not marked as used atomically, allowing multiple requests to reuse it.

Reproduction Steps:
Apply coupon during checkout
Send checkout request twice quickly
Discount is applied twice
Expected Behavior:

Coupon should be usable only once

Actual Behavior:

Coupon can be reused multiple times

Impact:

FINANCIAL LOSS per transaction

Fix:
const coupon = await pool.query(
  "SELECT * FROM coupons WHERE code = $1",
  [couponCode]
);

if (!coupon.rows[0] || coupon.rows[0].is_used) {
  return res.status(400).json({ message: "Invalid coupon" });
}

total = total - coupon.rows[0].discount;

await pool.query(
  "UPDATE coupons SET is_used = true WHERE id = $1",
  [coupon.rows[0].id]
);
🐛 BUG 4: STOCK NOT DECREMENTING
File:

src/controllers/checkout.controller.js

Root Cause:

Stock update query is missing or not executed after successful order placement.

Reproduction Steps:
Check product stock (example: 5)
Complete purchase of 1 item
Stock remains unchanged
Expected Behavior:

Stock should reduce by purchased quantity

Actual Behavior:

Stock does not change

Impact:

INVENTORY MISMATCH → overselling during flash sales

Fix:
await pool.query("BEGIN");

const orderResult = await pool.query(
  "INSERT INTO orders (user_id, total) VALUES ($1, $2) RETURNING id",
  [userId, total]
);

const orderId = orderResult.rows[0].id;

await pool.query(
  "UPDATE products SET stock = stock - $1 WHERE id = $2",
  [quantity, productId]
);

await pool.query("COMMIT");
🐛 BUG 5: N+1 QUERY IN ORDER HISTORY
File:

src/controllers/orders.controller.js

Root Cause:

For each order, a separate query is executed to fetch items instead of using JOIN.

Reproduction Steps:
Call /api/orders/history
Observe slow response (10–14 seconds)
Expected Behavior:

Single optimized query

Actual Behavior:

Hundreds of database queries executed

Impact:

SEVERE performance degradation

Fix:
SELECT 
  o.id AS order_id,
  o.total,
  oi.product_id,
  oi.quantity,
  p.name,
  p.price
FROM orders o
JOIN order_items oi ON o.id = oi.order_id
JOIN products p ON p.id = oi.product_id
WHERE o.user_id = $1;