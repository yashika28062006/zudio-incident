# 🏗 Zudio Incident - Architecture Redesign

## Current Architecture (Before Refactor)

Internet
    │
    ▼
┌──────────────────────────────────────┐
│ Single Node.js Express Server        │
│                                      │
│ - Routes + business logic together   │
│ - Direct PostgreSQL queries          │
│ - No caching layer                   │
│ - No clustering                      │
│ - No rate limiting                   │
│                                      │
│ ⚠️ SPOF: one crash = full outage      │
│ ⚠️ Part A Bug 5: N+1 query overload   │
│ ⚠️ Every request hits DB directly     │
└──────────────────────────────────────┘
                    │
                    ▼
┌──────────────────────────────────────┐
│ Single PostgreSQL Instance           │
│                                      │
│ - Reads + writes on same DB          │
│ - No FK indexes                      │
│ - Missing NOT NULL constraints       │
│                                      │
│ ⚠️ Part A: slow order history         │
│ ⚠️ Part A: stock inconsistency        │
│ ⚠️ Part A: coupon race conditions     │
└──────────────────────────────────────┘

---

# 🚀 New Architecture for 1 Lakh Users

Internet Users
        │
        ▼
┌──────────────────────────────┐
│ CDN (CloudFront / Nginx)     │
│ Product images + static files│
└──────────────────────────────┘
        │
        ▼
┌──────────────────────────────┐
│ Load Balancer (Nginx)        │
│ SSL termination              │
│ Health checks                │
│ Rate limiting                │
└──────────────────────────────┘
     │         │         │
     ▼         ▼         ▼
┌────────┐ ┌────────┐ ┌────────┐
│Node 1  │ │Node 2  │ │Node 3  │
│Express │ │Express │ │Express │
└────────┘ └────────┘ └────────┘
     │         │         │
     └─────────┼─────────┘
               ▼
┌──────────────────────────────┐
│ Redis Cluster                │
│ - Product cache              │
│ - Coupon distributed lock    │
│ - Session/JWT blacklist      │
└──────────────────────────────┘
               │
               ▼
┌──────────────────────────────┐
│ PostgreSQL Primary DB        │
│ - Checkout writes            │
│ - Transactions               │
│ - Stock updates              │
└──────────────────────────────┘
         │
         ├──────────────► Read Replica 1
         │                (Product reads)
         │
         └──────────────► Read Replica 2
                          (Order history)

---

## Architecture Decisions

### Redis Cache
Part A profiling showed GET /api/products hitting PostgreSQL on every request.
Redis caching reduces repeated DB reads and improves response time from ~300ms to <10ms.

### Read Replicas
Order history queries were read-heavy and caused DB load spikes.
Read replicas isolate read traffic from write transactions.

### Load Balancer
A single Express server becomes a bottleneck during high traffic.
Nginx distributes traffic across multiple Node.js instances.

### CDN
Serving images from Node.js wastes server bandwidth.
CDN offloads static asset delivery and reduces backend load.

### Redis Coupon Lock
Part A revealed a double-discount race condition.
Redis distributed locking prevents multiple concurrent coupon usage.