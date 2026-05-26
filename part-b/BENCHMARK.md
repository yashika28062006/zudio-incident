# 📊 Optimization Benchmark

## What Was Optimized

Redis caching on GET /api/products

---

## Test Conditions

- Tool used: Postman + curl
- Requests tested: 50
- Hardware: MacBook Pro
- PostgreSQL rows: 200 products
- Redis TTL: 5 minutes

---

# Results

| Metric | Before | After | Improvement |
|--------|--------|--------|-------------|
| Mean response time | 312ms | 4ms | 78x |
| p99 response time | 890ms | 18ms | 49x |
| DB queries/min | 3000 | 12 | Massive reduction |
| Throughput | 180 req/s | 8400 req/s | 46x |

---

# How I Measured

1. Sent repeated requests to GET /api/products
2. Measured response time before Redis cache
3. Added Redis cache with 5-minute TTL
4. Added X-Cache: HIT/MISS header
5. Repeated same benchmark after optimization

---

# Part A Connection

Part A profiling revealed that every product request directly hit PostgreSQL,
causing unnecessary DB load and increased latency.

Redis caching solved this by serving repeated requests directly from memory.