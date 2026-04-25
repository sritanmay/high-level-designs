# LeetCode Platform Design

## Problem Statement

Design a **distributed coding challenge platform** where users can register, submit problems, attempt coding challenges with real-time code execution, and view results on a dynamic leaderboard. The system must support multi-language code execution in isolated sandboxes, persist user submissions for plagiarism detection, and maintain consistent rankings across millions of concurrent users.

### Key Scenarios
1. User signs up → completes profile → views problem library
2. User picks a problem → writes code → submits for execution
3. System executes code in sandbox → runs test cases → returns results
4. User views their statistics and ranking on global leaderboard
5. Users engage in discussion forums attached to each problem

---

## Functional Requirements

### 1. User Management
- User registration with email verification
- Authentication (OAuth2 or JWT)
- User profile with statistics (problems solved, acceptance rate, rank)
- Password reset and account recovery
- User preferences (language preference, theme, notifications)

### 2. Problem Management
- Create and publish coding problems with:
  - Problem statement (description + examples)
  - Multiple test cases (visible + hidden)
  - Difficulty level (Easy, Medium, Hard)
  - Tags (Array, Graph, DP, etc.)
  - Time & space constraints
  - Solution explanations and editorial
- Problem search and filtering
- Problem statistics (submission count, acceptance rate)

### 3. Code Submission & Execution
- Submit code in multiple languages (Python, Java, C++, JavaScript, Go, Rust)
- Real-time syntax validation
- Execute code against test cases
- Display results (passed, failed, runtime error, time limit exceeded, memory limit exceeded)
- Save drafts during development
- Submission history with timestamps

### 4. Discussion & Community
- Problem-attached discussion forums
- Comment threads with upvoting
- User reputation system (badges, points)
- Trending discussions

### 5. Leaderboard & Rankings
- Global leaderboard (sorted by problems solved)
- Problem-specific leaderboard (fastest code by runtime)
- Weekly/monthly contests with ranked standings
- User statistics dashboard (charts, progress tracking)

---

## Non-Functional Requirements

| Requirement | Target | Justification |
|---|---|---|
| **Code Execution Latency** | < 2 seconds total | Include compilation + execution |
| **API Latency** | p99 < 200ms | Millisecond-level response times |
| **Availability** | 99.95% | Brief timeouts acceptable, not critical |
| **Code Execution Availability** | 99.5% | Can fail gracefully; user retries |
| **Scalability** | 1M concurrent users, 100K concurrent submissions | Peak load during contests |
| **Data Durability** | 99.99999% (7 nines) | Submissions are permanent records |
| **Consistency** | Strong for submissions, eventual for leaderboard | Submissions immutable; ranking can lag |
| **Security** | Sandboxed execution, no escape possible | Prevent malicious code from accessing host |

---

## Capacity Estimation

### User Base
- 10M registered users
- 500K daily active users (DAU)
- 100K concurrent users during peak contests
- 1M concurrent code execution requests during contests

### Problem & Submission Volume
- 3000+ problems in library
- 50K submissions/day (normal)
- 500K submissions/day (during contests)
- Average submission size: 5KB

### Storage Requirements
```
Users table:              500K × 5KB      = 2.5GB
Problems:                 3K × 50KB       = 150MB
Submissions:              365 × 50K × 5KB = 91TB/year (archive after 1 year)
Discussion threads:       3K × 1000 × 2KB = 6GB
Indices:                  ~30% overhead   = +27GB/year
Total active:             ~100GB (hot)
Archive:                  ~500GB/year
```

### Bandwidth Requirements
```
Peak submission rate:    100K submissions/sec
Average submission size: 5KB → 500MB/sec bandwidth
Execution result size:   100 bytes → 10MB/sec
Total bandwidth:         ~600MB/sec peak
```

### Execution Capacity
```
Assume: 100K concurrent submissions
- 10% Python:          10K executions
- 20% Java:            20K executions
- 30% C++:             30K executions
- 40% JavaScript/Go:   40K executions

Each execution engine (VM/container):
- Can handle 10 concurrent executions
- Need 10,000 execution nodes
- Distributed across 3 datacenters (3,300 each)
```

---

## Database Schema

### Core Tables

#### `users`
```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) NOT NULL UNIQUE,
    username VARCHAR(50) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    avatar_url VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    country VARCHAR(2),
    bio TEXT,
    INDEX (email),
    INDEX (username),
    INDEX (created_at)
);
```

#### `user_stats`
```sql
CREATE TABLE user_stats (
    user_id BIGINT PRIMARY KEY,
    problems_solved INT DEFAULT 0,
    submissions_total INT DEFAULT 0,
    submissions_accepted INT DEFAULT 0,
    acceptance_rate DECIMAL(5,2),
    global_rank INT,
    language_preference VARCHAR(20),
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    INDEX (global_rank),
    INDEX (problems_solved)
);
```

#### `problems`
```sql
CREATE TABLE problems (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL UNIQUE,
    description TEXT NOT NULL,
    difficulty ENUM('EASY', 'MEDIUM', 'HARD') NOT NULL,
    acceptance_rate DECIMAL(5,2),
    submission_count INT DEFAULT 0,
    created_by BIGINT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    is_published BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (created_by) REFERENCES users(id),
    INDEX (difficulty),
    INDEX (slug),
    INDEX (submission_count)
);
```

#### `test_cases`
```sql
CREATE TABLE test_cases (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    problem_id BIGINT NOT NULL,
    input TEXT NOT NULL,
    expected_output TEXT NOT NULL,
    is_hidden BOOLEAN DEFAULT FALSE,
    explanation VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (problem_id) REFERENCES problems(id) ON DELETE CASCADE,
    INDEX (problem_id, is_hidden)
);
```

#### `submissions`
```sql
CREATE TABLE submissions (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    problem_id BIGINT NOT NULL,
    code TEXT NOT NULL,
    language VARCHAR(20) NOT NULL,
    status ENUM('ACCEPTED', 'WRONG_ANSWER', 'RUNTIME_ERROR', 
                'TIME_LIMIT_EXCEEDED', 'MEMORY_LIMIT_EXCEEDED', 
                'COMPILATION_ERROR') NOT NULL,
    runtime_ms INT,
    memory_usage_mb INT,
    submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_solution BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (problem_id) REFERENCES problems(id),
    UNIQUE KEY (user_id, problem_id, submitted_at),
    INDEX (user_id, problem_id),
    INDEX (problem_id, status),
    INDEX (submitted_at)
);
```

#### `test_case_results` (Result for each test case)
```sql
CREATE TABLE test_case_results (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    submission_id BIGINT NOT NULL,
    test_case_id BIGINT NOT NULL,
    actual_output TEXT,
    passed BOOLEAN NOT NULL,
    error_message VARCHAR(1000),
    execution_time_ms INT,
    FOREIGN KEY (submission_id) REFERENCES submissions(id) ON DELETE CASCADE,
    FOREIGN KEY (test_case_id) REFERENCES test_cases(id),
    INDEX (submission_id)
);
```

#### `discussions`
```sql
CREATE TABLE discussions (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    problem_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    title VARCHAR(500) NOT NULL,
    content TEXT NOT NULL,
    upvotes INT DEFAULT 0,
    downvotes INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (problem_id) REFERENCES problems(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id),
    INDEX (problem_id, upvotes),
    INDEX (created_at)
);
```

#### `discussion_comments`
```sql
CREATE TABLE discussion_comments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    discussion_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    comment TEXT NOT NULL,
    upvotes INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (discussion_id) REFERENCES discussions(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id),
    INDEX (discussion_id, upvotes)
);
```

#### `leaderboard` (Materialized view, updated periodically)
```sql
CREATE TABLE leaderboard (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL UNIQUE,
    rank INT NOT NULL,
    problems_solved INT NOT NULL,
    acceptance_rate DECIMAL(5,2),
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    UNIQUE KEY (rank)
);
```

---

## High-Level Architecture

### System Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER (Web/Mobile)                       │
│                   (Browser, iOS App, Android App)                        │
└────────┬──────────────────────────┬───────────────────────┬──────────────┘
         │                          │                       │
    ┌────▼──────────────────────────▼───────────────────────▼────────┐
    │                 API Gateway (Kong / AWS API Gateway)            │
    │         - Rate limiting                                         │
    │         - Authentication validation                             │
    │         - Request routing                                       │
    │         - SSL/TLS termination                                   │
    └────────┬─────────────────┬─────────────────┬────────────────────┘
             │                 │                 │
       ┌─────▼─────────┐ ┌────▼────────────┐ ┌──▼──────────────────┐
       │  API Servers  │ │  API Servers    │ │  Execution Servers  │
       │ (Stateless)   │ │  (Submission)   │ │  (Isolated Sandbox) │
       │ - 50 replicas │ │  - 20 replicas  │ │  - 10K nodes        │
       │ - Database    │ │  - Message Q    │ │  - Docker/VM        │
       │ - Cache reads │ │  - Submission   │ │  - Multi-language   │
       └─────┬─────────┘ │   queue routing │ │  - Resource limits  │
             │           └────┬────────────┘ └──┬──────────────────┘
             │                │                 │
      ┌──────▼────────────────▼─────────────────▼──────────┐
      │  Cache Layer (Redis Cluster)                       │
      │  - User profiles cache (TTL: 1h)                   │
      │  - Problem metadata cache (TTL: 24h)               │
      │  - Leaderboard cache (TTL: 5min)                   │
      │  - 64GB RAM distributed across 8 nodes             │
      └──────┬────────────────┬──────────────────┬─────────┘
             │                │                  │
    ┌────────▼─────────┬──────▼──────────┐ ┌───▼──────────────┐
    │ PostgreSQL       │ Message Queue   │ │ MongoDB (Archive)│
    │ (Primary DB)     │ (Kafka)         │ │ (Old submissions)│
    │ - Master (PRI)   │ - Topic: exec   │ │ - Sharded by date│
    │ - Replicas (3)   │ - Partitions:   │ │ - Retention: 1yr │
    │ - 500GB SSD      │   100 (by prob) │ │ - Analytics jobs │
    │ - Sharding: by   │ - Retention: 48h│ │                  │
    │   user_id (256)  │                 │ │                  │
    └────────┬─────────┴──────┬──────────┘ └───┬──────────────┘
             │                │                 │
             │  ┌─────────────▼────────────┐   │
             │  │  Analytics Engine        │   │
             │  │  - Batch jobs            │   │
             │  │  - Leaderboard compute   │   │
             │  │  - Plagiarism detection  │   │
             │  └──────────────────────────┘   │
             │                                  │
    ┌────────▼──────────────────────────────────▼────────┐
    │        Object Storage (S3)                         │
    │  - Submission archives                             │
    │  - Problem test case data                          │
    │  - User-generated content                          │
    └────────────────────────────────────────────────────┘
```

### Component Responsibilities

#### API Gateway
- Route requests to appropriate service
- Enforce rate limits: 100 requests/minute per user
- Validate JWT tokens
- Log all requests for audit trail
- Handle graceful circuit breaking if backends fail

#### API Servers (CRUD Operations)
- **Read operations:** User profiles, problem lists, discussion threads
- **Write operations:** User registration, problem creation
- **Delegation:** Submission requests → Message Queue → Execution servers
- **Caching strategy:** Cache-aside pattern for frequently accessed data

#### Execution Servers (Sandboxed Execution)
- **Architecture:** Docker containers or lightweight VMs
- **Isolation:** Complete filesystem isolation, network disabled, CPU/Memory limits
- **Timeout enforcement:** Kill execution if exceeds time limit
- **Resource limits:** Max 512MB memory, 5 second execution
- **Supported languages:**
  - Python (CPython 3.9+)
  - Java (OpenJDK 11+)
  - C++ (GCC 11+)
  - JavaScript (Node.js 16+)
  - Go (1.18+)
  - Rust (1.60+)

#### Message Queue (Kafka)
- **Topic:** `code-executions`
- **Partitions:** 100 (one per problem approximately)
- **Partition key:** `problem_id` (ensure ordering per problem)
- **Retention:** 48 hours
- **Consumers:** Execution servers (auto-scaling based on queue depth)

#### Cache Layer (Redis)
- **Hot data:**
  - User profiles: `user:{user_id} → json(name, rank, stats)`
  - Problem cache: `problem:{problem_id} → json(statement, constraints)`
  - Leaderboard: `leaderboard:global → sorted_set(user_id, score)`
- **Eviction policy:** LRU when memory exceeds 90%
- **Replication:** 3-way replication across datacenters

#### Primary Database (PostgreSQL)
- **Sharding:** Hash-based by `user_id` (256 shards)
- **Replication:** Multi-master async replication across 3 regions
- **Backups:** Daily snapshots to S3
- **Point-in-time recovery:** 30-day window
- **Index strategy:** Composite indexes on frequent query patterns

#### Analytics Engine
- **Leaderboard computation:** Nightly batch job (O(n) scan)
- **User statistics:** Aggregated every 5 minutes
- **Plagiarism detection:** Compare submissions using suffix array or Rabin-Karp
- **Trending analysis:** Weekly report on popular problems

---

## Key Concepts

### 1. **Distributed Code Execution**

#### Challenge: Executing untrusted user code safely
**Solution: Complete Isolation**

```yaml
Execution Environment:
  Container Type: Docker (lightweight, fast startup)
  Isolation Level:
    - Separate filesystem
    - No network access
    - No system call access (seccomp)
    - No shared memory with host
  
  Resource Limits:
    - CPU: 1 core (via cgroup)
    - Memory: 512MB (hard limit + swap disabled)
    - Execution time: 5 seconds (SIGKILL after timeout)
    - Open files: 10
    - Processes: 1 (no fork)

  Startup: ~100ms (cached images)
  Cleanup: Automatic container removal
```

#### Execution Pipeline
```
1. Receive submission from queue
2. Create temporary container
3. Copy code + test cases into container
4. Compile (if needed): Java, C++
5. Execute with timeout (5 seconds)
6. Capture stdout/stderr
7. Compare output with expected
8. Record results
9. Clean up container
10. Publish to results topic
```

### 2. **Consistent Ranking System**

#### Challenge: Millions of users, but only top 100 matter
**Solution: Materialized View with Periodic Refresh**

```sql
-- Materialized view updated every 5 minutes
SELECT 
    user_id,
    problems_solved,
    acceptance_rate,
    ROW_NUMBER() OVER (ORDER BY problems_solved DESC) as rank
FROM user_stats
WHERE is_active = TRUE
```

**Optimization:** Only compute top 1000 users, rest calculated on-demand

### 3. **High-Volume Submission Handling**

#### Challenge: 500K submissions/day, but execution is slow (2s each)
**Solution: Decoupling with Message Queue**

```
User submits → API returns 202 Accepted (immediately)
           ↓
        Kafka Queue
           ↓
    10K execution workers process in parallel
           ↓
    Results published to topic
           ↓
    WebSocket pushes update to user browser
           ↓
    User sees "Accepted" in 2-3 seconds (asynchronously)
```

### 4. **Plagiarism Detection**

**Algorithm:** Rabin-Karp rolling hash + longest common substring

```
For each new submission:
  1. Tokenize code (remove comments, normalize whitespace)
  2. Compute rolling hash of 5-token windows
  3. Compare against hashes of past submissions
  4. If 70%+ match → flag as potential plagiarism
  5. Manual review by moderators
```

### 5. **Caching Strategy for Dynamic Data**

**Leaderboard caching with TTL:**
```
- Global leaderboard: 5-minute TTL (eventual consistency)
- User's personal stats: 1-minute TTL
- Problem difficulty stats: 1-hour TTL (rarely changes)
- Test case results: No cache (always fresh)
```

---

## Trade-offs

### SQL vs NoSQL for Submissions

| Aspect | PostgreSQL | MongoDB |
|--------|-----------|---------|
| **ACID guarantees** | ✅ Strong | ❌ Eventual |
| **Query flexibility** | Medium | High |
| **Scalability** | Sharding required | Built-in |
| **Latency** | 1-5ms | 5-20ms |
| **Consistency** | Strong | Eventual |
| **Chosen** | ✅ (primary) | Archive only |

**Rationale:** Submissions are immutable once recorded; SQL provides ACID guarantees. Move to MongoDB only after 1 year for cold storage.

---

### Synchronous vs Asynchronous Code Execution

| Aspect | Synchronous | Asynchronous |
|--------|-----------|--------------|
| **Latency to user** | 2-5 seconds | 200ms (initial), 2-3s (actual) |
| **User experience** | Blocked form | Responsive form + async update |
| **Scalability** | Limited by server threads | Independent execution workers |
| **Implementation** | Simple | Message queue + async socket |
| **Chosen** | ❌ Poor UX | ✅ Recommended |

**Rationale:** Asynchronous execution provides better UX and infinite scalability. User submits → immediate 202 Accepted → results arrive via WebSocket in 2-3 seconds.

---

### Ranking Freshness vs Computation Cost

| Approach | Frequency | Freshness | CPU Cost | Chosen |
|----------|-----------|-----------|----------|--------|
| Real-time | Per submission | 1 second | Very high | ❌ |
| 5 minutes | Batch job | 5 minutes | Low | ✅ |
| 1 hour | Daily | 1 hour | Negligible | ❌ |

**Rationale:** 5-minute refresh balances freshness and cost. Most users don't check leaderboard that frequently.

---

### Execution Sandboxing: VM vs Container vs Seccomp

| Method | Startup | Overhead | Security | Chosen |
|--------|---------|----------|----------|--------|
| Full VM | ~5 seconds | 2GB/instance | Strongest | ❌ |
| Docker | ~100ms | 50MB/instance | Strong | ✅ |
| Seccomp | <1ms | <1MB | Medium | ❌ |

**Rationale:** Docker provides good balance of startup speed, memory efficiency, and security for 100K concurrent executions.

---

### Problem Difficulty Update Strategy

| Strategy | Accuracy | Computation |
|----------|----------|-------------|
| Real-time | High | O(1) per submission |
| Batch (daily) | Good | One O(n) job |
| Fixed | None | N/A |
| Chosen | | |

**Implementation:** Batch job nightly
- Recalculate acceptance_rate for all problems
- Update difficulty recommendation if acceptance_rate changed significantly

---

## Extensions

### 1. **Real-Time Contests**

**Features:**
- Time-limited competitions (1-3 hours)
- Live leaderboard ranking
- Tie-breaking by submission time
- Prize distribution

**Architecture changes:**
- Contest-specific leaderboard table
- Time-limited submission queue
- Contest-specific WebSocket updates

---

### 2. **AI-Powered Hints & Explanations**

**Integration:**
- LLM API (OpenAI GPT-4, Claude) for hint generation
- Rate-limited: 3 hints/day per user
- Cached hints for popular problems
- User feedback loop to improve hints

---

### 3. **Plagiarism Detection at Scale**

**Enhancement:**
- Deep learning model (trained on known plagiarism patterns)
- MOSS integration for cross-community detection
- Submission similarity reports
- Automatic flagging for review

---

### 4. **Interview Preparation Mode**

**Features:**
- Mock interview scenarios
- Timer similar to real interviews
- Coding + whiteboarding in same environment
- Interviewer notes and feedback
- Recording & playback

---

### 5. **Premium Features**

**Subscription tiers:**
- **Free:** All basic features, 10 submissions/day
- **Pro ($5/month):** Unlimited submissions, solution editorials, detailed analytics
- **Premium ($15/month):** Contest access, mock interviews, AI hints

---

### 6. **Analytics Dashboard**

**User dashboard:**
- Problem solving timeline (calendar heatmap)
- Language proficiency breakdown (pie chart)
- Difficulty distribution (histogram)
- Acceptance rate progression (line chart)
- Weak topic areas (recommendation)

---

### 7. **Multi-Language Support & IDE Features**

**Advanced IDE:**
- Syntax highlighting for all languages
- Auto-completion powered by LSP (Language Server Protocol)
- Real-time error detection
- Code formatting (Black, Prettier, rustfmt)
- Snippet library (common algorithms)

---

### 8. **Community Features**

**Enhancements:**
- Badges & achievements (solved 100, hard problems, streak)
- Following system (follow users, get notified on achievements)
- Team discussions (1-on-1 chat with peers)
- Live pair programming (collaborative editor with execution)
- Problem editorial reviews (upvote best explanations)

---

## Deployment & Operations

### High Availability Setup

```
Region 1: Primary (US-East)
├─ API Servers (50)
├─ Execution Servers (3000)
├─ PostgreSQL Master
└─ Redis Master

Region 2: Standby (US-West)
├─ API Servers (20)
├─ PostgreSQL Replica (async)
└─ Redis Replica

Region 3: DR (EU-West)
├─ API Servers (10)
├─ PostgreSQL Replica (async)
└─ Redis Replica

Traffic routing: Active-Active for reads, Active-Passive for writes
```

### Disaster Recovery Plan

```
RTO (Recovery Time Objective): < 15 minutes
RPO (Recovery Point Objective): < 5 minutes

Failover triggers:
1. Master DB unavailable for 30 seconds
2. API error rate > 10% for 5 minutes
3. Execution queue latency > 30 seconds

Failover process:
1. Detect failure via health checks
2. Promote replica to master (5 seconds)
3. Redirect traffic via DNS + load balancer (10 seconds)
4. Notify on-call engineer
```

### Monitoring & Alerting

```yaml
Key metrics:
  API:
    - Latency (p50, p99, p99.9)
    - Error rate (4xx, 5xx)
    - Request rate
  
  Execution:
    - Queue depth
    - Execution success rate
    - Average execution time
  
  Database:
    - Replication lag
    - Query latency
    - Connection pool utilization
  
  Cache:
    - Hit ratio
    - Memory utilization
    - Eviction rate

Alert thresholds:
  - API p99 latency > 500ms
  - Error rate > 1%
  - Execution queue depth > 100K
  - DB replication lag > 5 seconds
  - Cache hit ratio < 85%
```

---

## Summary

**LeetCode Platform Design** is a **write-heavy, execution-intensive system** prioritizing:

1. **Safe Code Execution** via complete Docker sandboxing
2. **Scalability** through decoupling submission + execution via message queues
3. **Consistency** via PostgreSQL sharding + eventual consistency for leaderboards
4. **Low Latency** via aggressive caching and read replicas
5. **High Availability** via multi-region deployment

This design supports **100K concurrent users, 500K daily submissions, and 1M peak code executions** while maintaining **99.95% availability** and **< 2 second execution latency**.
