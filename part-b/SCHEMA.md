# 🗃 Normalized PostgreSQL Schema

## Users Table

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL CHECK(role IN ('customer', 'admin')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Products Table

```sql
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(10,2) NOT NULL CHECK(price >= 0),
    stock INT NOT NULL CHECK(stock >= 0),
    category VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Orders Table

```sql
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    total DECIMAL(10,2) NOT NULL CHECK(total >= 0),
    status VARCHAR(50) NOT NULL CHECK(status IN ('pending', 'paid', 'cancelled')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Order Items Table

```sql
CREATE TABLE order_items (
    id SERIAL PRIMARY KEY,
    order_id INT NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id INT NOT NULL REFERENCES products(id) ON DELETE RESTRICT,
    unit_price_at_purchase DECIMAL(10,2) NOT NULL,
    quantity INT NOT NULL CHECK(quantity > 0)
);
```

## Coupons Table

```sql
CREATE TABLE coupons (
    id SERIAL PRIMARY KEY,
    code VARCHAR(100) UNIQUE NOT NULL,
    discount DECIMAL(10,2) NOT NULL CHECK(discount >= 0),
    is_used BOOLEAN DEFAULT FALSE
);
```

---

# 📌 Indexes

```sql
CREATE INDEX idx_orders_user ON orders(user_id);

CREATE INDEX idx_order_items_order ON order_items(order_id);

CREATE INDEX idx_order_items_product ON order_items(product_id);

CREATE INDEX idx_products_category ON products(category);

CREATE INDEX idx_orders_user_date
ON orders(user_id, created_at DESC);
```

---

# 🧠 Schema Design Decisions

- NOT NULL prevents orphaned records and invalid data.
- Foreign keys enforce relational integrity.
- CHECK constraints stop invalid stock and quantity values.
- Composite index improves order history query performance.
- ON DELETE CASCADE removes dependent order items automatically.
- ON DELETE RESTRICT prevents deleting products with order history.