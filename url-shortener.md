# URL Shortener Design

## Problem Statement

Design a distributed **URL shortening service** that transforms long URLs into short, unique, and memorable codes. The system must handle millions of requests per second with ultra-low latency and guarantee no collisions between generated short codes. Users should be able to shorten URLs, retrieve original URLs via short codes, and track analytics such as click counts and geographic distribution.

### Example Usage
- **Input:** `https://www.example.com/very/long/path/with/query?params=123`
- **Output:** `https://tiny.url/abc123`

---

## Functional Requirements

1. **URL Shortening**
   - Accept a long URL and return a unique short code (6-8 characters)
   - Support custom short codes (if user provides)
   - Generate codes deterministically (same input → same code, for idempotency)

2. **URL Retrieval**
   - Given a short code, return the original URL with HTTP 301/302 redirect
   - Handle expired URLs and deleted URLs gracefully

3. **Analytics Tracking**
   - Track click count per short URL
   - Record geographic location of clicks
   - Track referrer information
   - Provide user dashboard to view statistics

4. **Management**
   - Users can view all their shortened URLs
   - Users can delete short URLs
   - TTL-based expiration support

---

## Non-Functional Requirements

| Requirement | Target |
|---|---|
| **Latency** | < 50ms for GET (redirect) < 100ms for POST (shorten) |
| **Availability** | 99.99% uptime |
| **Scalability** | 1M requests/sec peak |
| **Consistency** | Eventual consistency acceptable for analytics |
| **Storage** | 1TB per year of short URL mappings |

---

## Capacity Estimation

### Traffic Analysis
- **Assumptions:**
  - 100M active users
  - 10% create a short URL per month: 10M URLs/month
  - Read:Write ratio = 100:1 (most traffic is redirects)

- **Daily Traffic:**
  - Write: 330K URLs/day ≈ 4 requests/sec
  - Read: 33M requests/day ≈ 380 requests/sec
  - Peak: ~5x average = ~2K requests/sec

### Storage Requirements
- **Short URL metadata:** ~500 bytes per entry
  - 10M URLs/month × 12 months × 500 bytes = 60GB/year
- **Analytics (click logs):** 100 bytes per click
  - 33M clicks/day × 100 bytes × 365 days = 1.2TB/year
- **Total:** ~1.3TB/year

### Bandwidth Requirements
- Average response: 1KB per request
- 2K requests/sec × 1KB = 2MB/sec per datacenter
- Multi-region: 5 datacenters × 2MB/sec = 10MB/sec

---

## Database Schema

### Primary Tables

#### `short_urls`
```sql
CREATE TABLE short_urls (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    short_code VARCHAR(8) NOT NULL UNIQUE,
    original_url TEXT NOT NULL,
    user_id BIGINT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NULL,
    is_active BOOLEAN DEFAULT TRUE,
    custom_code BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (user_id) REFERENCES users(id),
    INDEX (user_id, created_at),
    INDEX (expires_at)
);
```

#### `users`
```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) NOT NULL UNIQUE,
    username VARCHAR(50) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    INDEX (email)
);
```

#### `analytics` (Time-series/NoSQL preferred)
```json
{
    "_id": ObjectId,
    "short_code": "abc123",
    "date": "2026-04-25",
    "clicks": 1500,
    "unique_visitors": 800,
    "geography": {
        "US": 600,
        "IN": 150,
        "UK": 50,
        "OTHER": 0
    },
    "referrers": {
        "twitter.com": 400,
        "facebook.com": 300,
        "direct": 200,
        "other": 100
    }
}
```

#### `click_events` (Event stream - optional for real-time analysis)
```sql
CREATE TABLE click_events (
    id BIGINT PRIMARY KEY,
    short_code VARCHAR(8) NOT NULL,
    timestamp BIGINT,
    user_ip VARCHAR(45),
    country VARCHAR(2),
    referrer VARCHAR(2048),
    user_agent VARCHAR(500),
    SHARD KEY (short_code),
    INDEX (short_code, timestamp)
);
```

---

## High-Level Architecture

### System Diagram
```
┌─────────────────────────────────────────────────────────────┐
│                      CLIENT (Browser/App)                    │
└────────┬──────────────────────────────────────────────────┬──┘
         │                                                    │
         │ GET /abc123 (301 redirect)                        │ POST /shorten
         │                                                    │
    ┌────▼────────────────────────────────────────────────────▼─────┐
    │              Load Balancer (Nginx/HAProxy)                     │
    │           - SSL termination                                    │
    │           - Rate limiting                                      │
    └──────────┬─────────────────────────────────────────────────┬──┘
               │                                                  │
      ┌────────▼────────┐                            ┌───────────▼────────┐
      │  API Servers    │◄──── Consistent Hashing ──┤  API Servers       │
      │  (Read Heavy)   │     (Cache+DB routing)    │  (Write Heavy)     │
      │  - Stateless    │                            │  - Stateless       │
      │  - 20-50 nodes  │                            │  - 5-10 nodes      │
      └────────┬────────┘                            └────────┬───────────┘
               │                                              │
      ┌────────▼──────────────┬────────────────────────────┬──▼──────────┐
      │   Redis Cache         │    PostgreSQL (Primary)    │  MongoDB    │
      │   (Hot URLs)          │    (Mappings)              │  (Analytics)│
      │   - 16GB RAM          │    - Master-Slave          │  - Sharded  │
      │   - TTL: 24h          │    - Replication lag: 1ms  │  - 100GB    │
      │   - Hit rate: 95%     │    - 5TB SSD storage       │             │
      └───────┬────────────────┴────────────────────────────┴─────────────┘
              │
      ┌───────▼──────────┐
      │ Message Queue    │
      │ (Kafka/RabbitMQ) │
      │ - Analytics sink │
      │ - 10K msgs/sec   │
      └──────────────────┘
```

### Component Responsibilities

#### API Gateway / Load Balancer
- Accepts all incoming requests
- Routes based on short code hash (consistent hashing)
- Rate limiting per user (1000 URLs/day, 100K clicks/day)
- SSL/TLS termination
- Request logging

#### Application Servers (Stateless)
- **Read Path:** Cache → DB lookup → Cache update → Redirect
- **Write Path:** Validate input → Generate short code → Check collision → Insert → Cache
- **Analytics:** Enqueue click event to message queue

#### Caching Layer (Redis)
- **Data:** Short code → Original URL mapping
- **Strategy:** LRU eviction, 24-hour TTL
- **Replication:** Master-Master across 2 datacenters
- **Key format:** `url:abc123 = "https://original.com/..."`

#### Primary Database (PostgreSQL)
- **Purpose:** Single source of truth for URL mappings
- **Sharding:** By user_id (hash sharding, 256 shards)
- **Replication:** Master-Slave with async replication
- **Indexes:** On short_code (unique), user_id, created_at
- **Backup:** Daily snapshots to S3

#### Secondary Database (MongoDB)
- **Purpose:** Time-series analytics data
- **Sharding:** By date + short_code
- **Retention:** 2 years rolling window
- **Indexing:** TTL indexes for automatic cleanup

#### Message Queue (Kafka)
- **Topic:** `click-events`
- **Partitions:** By short_code (100 partitions)
- **Retention:** 7 days
- **Consumers:** Analytics aggregator, real-time dashboard

---

## Key Concepts

### 1. **Short Code Generation**

#### Base62 Encoding Approach (Recommended)
```
Character set: 0-9, a-z, A-Z (62 characters)
6 characters = 62^6 = 56.8 billion possible codes
8 characters = 62^8 = 218 trillion possible codes

Generation: Use auto-increment ID → Base62 encode
Benefits: Deterministic, collision-free, compact
```

#### Collision Handling
- **Strategy:** Retry with +1 if collision detected
- **Max retries:** 10 (statistically ~1 collision per 1B URLs with 8 chars)
- **Fallback:** If collision detected after retries, use UUID + Base62 conversion

### 2. **Distributed ID Generation**

**Problem:** Multiple API servers generating short codes simultaneously need unique, collision-free IDs.

**Solution: Snowflake-like ID Generator**
```
[Timestamp (41 bits) | Datacenter (5 bits) | Machine (5 bits) | Sequence (12 bits)]
- 41-bit timestamp: supports 69 years (ms precision)
- Datacenter + Machine: 1024 combinations (supports 1K servers across 32 datacenters)
- Sequence: 4096 IDs per millisecond per server
- Total throughput: 1K servers × 4K IDs/ms = 4M IDs/sec
```

### 3. **Caching Strategy**

**Cache-Aside Pattern:**
```
1. Client requests short_code
2. Check Redis (cache hit → return 99% of the time)
3. If miss → Query PostgreSQL
4. Write back to Redis with 24-hour TTL
5. Return to client

Hit rate: ~95% (few URLs are extremely popular)
Tail latency: p99 < 150ms
```

### 4. **Consistency Model**

- **Strong consistency for mappings:** Short code → URL (write-once semantics)
- **Eventual consistency for analytics:** Click aggregation can lag by a few seconds
- **Replication lag:** < 1ms in same region, < 100ms cross-region

### 5. **Sharding Strategy**

**Option 1: By User ID (Chosen)**
- Pros: Good data distribution, easy to scale users independently
- Cons: Hotspot if single user creates many viral URLs

**Option 2: By Short Code**
- Pros: Uniform distribution of codes
- Cons: Cross-shard queries during URL retrieval

---

## Trade-offs

### SQL vs NoSQL for URL Mappings

| Aspect | SQL (PostgreSQL) | NoSQL (MongoDB) |
|--------|-----------------|-----------------|
| **ACID** | ✅ Strong | ❌ Eventual |
| **Scalability** | Sharding required | Built-in scaling |
| **Latency** | 1-5ms | 2-10ms |
| **Cost** | Lower | Higher |
| **Schema** | Rigid | Flexible |
| **Choice** | ✅ Recommended | For analytics only |

**Rationale:** URLs must be immutable once created; SQL's ACID guarantees provide consistency.

### Caching Strategy: TTL vs LRU

| Aspect | TTL | LRU |
|--------|-----|-----|
| **Memory efficiency** | Good | Best |
| **Staleness** | Bounded (24h) | Negligible |
| **Refresh cost** | Periodic resets | On eviction |
| **Choice** | ✅ Recommended | For memory-constrained |

### Redirect: 301 vs 302

| Type | 301 (Permanent) | 302 (Temporary) |
|------|-----------------|-----------------|
| **Browser caching** | Cached | Not cached |
| **Analytics impact** | Misses repeat clicks | Captures all clicks |
| **Use case** | Stable URLs | Dynamic/tracking URLs |
| **Choice** | ❌ Bad for analytics | ✅ Recommended |

**Rationale:** 302 ensures every click is logged; browser caching would undercount.

### Synchronous vs Asynchronous Analytics

| Approach | Sync | Async |
|----------|------|-------|
| **Latency** | +50-100ms | No impact |
| **Accuracy** | 100% (all captured) | ~99.9% (may lose events on crash) |
| **Complexity** | Simple | Message queue + consumer |
| **Choice** | ❌ Too slow | ✅ Recommended |

**Rationale:** Analytics can tolerate slight loss; user experience cannot tolerate latency.

---

## Extensions

### 1. **Premium Features**
- **Custom aliases:** `tiny.url/my-custom-code` (instead of auto-generated)
- **Branded short URLs:** `company-specific-domain.com/abc123`
- **URL expiration:** Set custom TTL instead of default 24h
- **Pricing:** $5/month for 100 custom codes, $20/month for branded domain

### 2. **Advanced Analytics**
- **Real-time dashboard:** Click heatmap, geographic distribution
- **A/B testing:** Split traffic between multiple URLs and compare conversion
- **Export reports:** CSV/PDF download with detailed metrics
- **Webhook integration:** Receive clicks via webhook for external processing

### 3. **Security & Trust**
- **URL preview:** Show destination before redirect (prevent phishing)
- **Blacklist detection:** Cross-check against known phishing/malware databases
- **QR code generation:** Each short URL gets a unique QR code
- **Suspicious activity detection:** Flag URLs with unusual click patterns

### 4. **Collaboration Features**
- **URL sharing:** Share shortened URL with specific users
- **Team management:** Organize URLs into projects/campaigns
- **Permission levels:** Owner, Editor, Viewer roles
- **Audit logs:** Track all changes and access

### 5. **API & Integrations**
- **REST API v2:** Batch shorten, bulk analytics export
- **GraphQL endpoint:** Flexible queries for analytics
- **Webhook support:** Real-time click notifications
- **OAuth integration:** Third-party app integrations (Slack, Teams, Google Workspace)

### 6. **Machine Learning**
- **Trending URLs:** Identify viral URLs in real-time
- **Recommendation engine:** Suggest popular short URLs based on category
- **Spam detection:** ML model to detect spam/abuse patterns
- **Predictive analytics:** Forecast click volume for new URLs

---

## Deployment & Operations

### High Availability Setup

**Multi-region deployment (3 regions):**
- US-East: Primary write region
- US-West: Standby + read replica
- EU-West: Disaster recovery + read replica

**Failover mechanism:**
- Detect master failure within 30 seconds
- Automatic failover to EU region within 5 minutes
- DNS TTL: 60 seconds

### Monitoring & Alerting

```
Metrics to track:
- API latency (p50, p99, p99.9)
- Cache hit ratio
- Database replication lag
- Error rate by endpoint
- Message queue depth
```

### Scaling Plan

| Milestone | RPS | Changes |
|-----------|-----|---------|
| Day 1 | 100 | Single region, 3 API servers |
| Month 3 | 10K | 20 API servers, sharding enabled |
| Year 1 | 100K | 3 regions, dedicated analytics pipeline |
| Year 2 | 1M+ | 5 regions, dedicated write cluster |

---

## Summary

The URL Shortener is a **read-heavy, write-scalable system** that prioritizes:
1. **Ultra-low latency** via aggressive caching (Redis)
2. **Collision-free generation** using Snowflake IDs + Base62 encoding
3. **Scalability** through consistent hashing and sharding
4. **Analytics without impact** via asynchronous message queues

This design supports **1M+ requests/second** while maintaining **< 50ms p99 latency** and **99.99% availability**.
