# URL Shortener — High-Level Design (HLD)

**Scenario:** Design a URL-shortening service. Users submit a long URL and receive a short URL. Opening the short URL redirects the user to the original URL.

> **Document status:** Initial design submission. Values not explicitly supplied by the assignment are marked as assumptions. The design is intentionally scoped to a practical V1.

## Assumptions

| Item | Assumption |
|---|---:|
| New URLs | 100 million per month |
| Read-to-write ratio | 100:1 |
| Average record size | 500 bytes |
| Retention period | 5 years |
| Days per month for estimation | 30 |
| Seconds per day | 86,400 |
| Peak traffic multiplier | 3× average (planning assumption only) |
| HTTP request size for bandwidth example | 1 KB average |
| HTTP response size for bandwidth example | 1 KB average |

The assignment specifies the first four inputs. The 30-day month is a simplifying calculation convention. The peak multiplier and HTTP message sizes are additional illustrative assumptions, not facts supplied by the assignment.

---

# Part 1 — Requirements

## 1.1 Functional Requirements

| ID | Requirement | Description | V1 |
|---|---|---|---|
| FR-01 | Create short URL | Accept a valid original URL and return a short URL. | In scope |
| FR-02 | Redirect | Resolve a short code and redirect the client to the original URL. | In scope |
| FR-03 | Unique short code | Every active mapping must have a unique short code. | In scope |
| FR-04 | Validate URL | Reject malformed or unsupported original URLs. | In scope |
| FR-05 | URL expiration | Allow a short URL to have an expiration time. | In scope |
| FR-06 | Handle expired URLs | Do not redirect when a URL has expired; return an appropriate not-found/gone response. | In scope |
| FR-07 | Custom alias | Allow a user to request a human-readable alias. | Out of scope |
| FR-08 | Disable short URL | Allow an owner/admin to disable an existing short URL. | Out of scope |
| FR-09 | Basic analytics | Track basic click counts for a short URL. | Out of scope |
| FR-10 | Retrieve URL information | Retrieve metadata about a short URL. | Out of scope |

**Scope note:** These are proposed requirements for the design. The assignment asks for at least five functional requirements; the list contains ten. The V1 scope is a design choice and should be confirmed against the product brief if one exists.

## 1.2 Non-Functional Requirements

The following are proposed, measurable targets. They are not supplied by the assignment and would need validation against budget and product expectations.

| ID | Requirement | Proposed measurable target |
|---|---|---|
| NFR-01 | Availability | 99.9% monthly availability for redirect requests. |
| NFR-02 | Redirect latency | p99 server-side redirect response latency below 100 ms under the agreed test load. |
| NFR-03 | Throughput | Support an assumed peak of approximately 11,574 requests/second (3× calculated average total RPS). |
| NFR-04 | Durability | A successfully acknowledged URL creation must be persisted in the primary database and protected by the database recovery strategy. |
| NFR-05 | Uniqueness | Enforce 100% uniqueness of `short_code` through an atomic ID-generation strategy and a database unique constraint. |
| NFR-06 | Security | Serve public endpoints over HTTPS; validate submitted URLs and protect management endpoints with authentication/authorization if introduced. |
| NFR-07 | Scalability | Add stateless application instances without changing application behavior. |
| NFR-08 | Fault tolerance | A single application-instance failure must not make the service unavailable. |
| NFR-09 | Data retention | Retain URL mappings for the configured retention period, subject to expiration and deletion policy. |
| NFR-10 | Cache correctness | Never redirect to a URL after its expiration time, including when a mapping is served from cache. |

## 1.3 Out of Scope for V1

| Feature | Reason |
|---|---|
| Custom aliases | Adds alias validation, reserved-word handling, and collision management; not required for the core shortening flow. |
| Advanced analytics/dashboard | Requires event collection, aggregation, and reporting infrastructure beyond basic shortening and redirecting. |
| User accounts and teams | Adds authentication, authorization, ownership, and account-management requirements. |
| QR-code generation | Useful enhancement, but not necessary for creating and resolving short URLs. |
| Advanced administration tools | Can be added after the core service is operating reliably. |

V1 focuses on the core workflow: validate a long URL, create a unique short code, persist the mapping, and redirect correctly.

---

# Part 2 — Capacity Estimation

## 2.1 Write Requests per Second

Given 100,000,000 new URLs per month and assuming a 30-day month:

\[
Write\ RPS = \frac{100,000,000}{30 \times 24 \times 60 \times 60}
\]

\[
Write\ RPS \approx 38.58
\]

**Average write rate: approximately 38.58 requests/second.**

## 2.2 Read Requests per Second

The read-to-write ratio is 100:1:

\[
Read\ RPS = 38.58 \times 100
\]

\[
Read\ RPS \approx 3,858
\]

**Average read rate: approximately 3,858 requests/second.**

## 2.3 Total Average Request Rate

\[
Total\ RPS = Read\ RPS + Write\ RPS
\]

\[
Total\ RPS \approx 3,858 + 38.58 = 3,896
\]

**Average total request rate: approximately 3,897 requests/second.**

## 2.4 Five-Year Storage

Assuming 100 million new URL records every month for 60 months:

\[
Records = 100,000,000 \times 12 \times 5 = 6,000,000,000
\]

At 500 bytes per record:

\[
Storage = 6,000,000,000 \times 500
\]

\[
Storage = 3,000,000,000,000\ bytes
\]

Using decimal units, this is **3 TB of raw record data** (approximately 2.73 TiB).

This is a raw estimate. It excludes database indexes, replication, backups, logs, temporary space, and operational headroom. Actual provisioned storage must be higher.

## 2.5 Peak RPS (Additional Planning Assumption)

The assignment does not specify a peak multiplier. For an illustrative design estimate, assume peak traffic is 3× average:

\[
Peak\ RPS = 3,896.60 \times 3 \approx 11,690
\]

**Illustrative peak: approximately 11,690 requests/second.**

This is a planning assumption, not a measured peak. A production design should use traffic measurements or a justified peak factor.

## 2.6 Bandwidth In/Out (Illustrative Assumption)

The assignment does not provide HTTP request/response sizes. The 500-byte record size is a database-storage assumption and must not be treated as the HTTP message size.

For a simple illustrative estimate, assume:
- Average inbound HTTP request size = 1 KB.
- Average outbound HTTP response size = 1 KB.
- Total average request rate = 3,896.60 requests/second.

Using decimal KB (1 KB = 1,000 bytes):

\[
Inbound\ bandwidth = 3,896.60 \times 1,000
\]

\[
Inbound\ bandwidth \approx 3.90\ MB/s
\]

\[
Outbound\ bandwidth = 3,896.60 \times 1,000
\]

\[
Outbound\ bandwidth \approx 3.90\ MB/s
\]

These are illustrative application-layer averages. Real bandwidth depends on actual request/response payloads, HTTP headers, TLS overhead, protocol overhead, and traffic mix. For a redirect response, the service returns a small response with a `Location` header; it does not serve the destination website's page content.

---

# Part 3 — High-Level Design

## 3.1 Architecture Diagram

```mermaid
flowchart TB
    C["Clients / Browsers"] --> DNS["DNS"]
    DNS --> LB["Highly Available Load Balancer"]

    subgraph APP["Application Layer"]
        A1[" App Server 1"]
        A2[" App Server 2"]
    end

    LB --> A1
    LB --> A2

    subgraph CACHE["Caching Layer"]
        RP[("Redis Primary")]
        RR[("Redis Replica")]
    end

    A1 <--> RP
    A2 <--> RP
    RP -. "Replication" .-> RR

    subgraph DATA["Persistent Storage"]
        DBP[("PostgreSQL Primary")]
        DBS[("PostgreSQL Standby")]
    end

    A1 <--> DBP
    A2 <--> DBP
    DBP -. "Replication" .-> DBS
```

**Architecture notes:**
- Application instances are stateless so traffic can be distributed across instances.
- PostgreSQL is the source of truth for URL mappings.
- Redis is a cache, not the authoritative data store.
- Redis and PostgreSQL replicas require configured health checks and failover; a replica alone does not guarantee automatic failover.
- The load-balancing entry point must itself be highly available.

## 3.2 Create Short URL — Request Flow

```mermaid
sequenceDiagram
    actor Client
    participant LB as Load Balancer
    participant App as Application Server
    participant DB as PostgreSQL

    Client->>LB: POST /api/v1/short-urls
    LB->>App: Forward request
    App->>App: Validate original URL
    App->>DB: Request atomic sequence ID
    DB-->>App: Unique ID
    App->>App: Encode ID using Base62
    App->>DB: Insert short_code + original_url + metadata
    DB->>DB: Enforce UNIQUE(short_code)
    DB-->>App: Insert successful
    App-->>LB: 201 Created + short URL
    LB-->>Client: 201 Created + short URL
```

**Flow explanation:**
1. The client submits the original URL.
2. The load balancer forwards the request to a healthy application instance.
3. The application validates the URL.
4. The application obtains a unique ID from a shared atomic ID source (initial proposal: PostgreSQL sequence).
5. The application converts the ID to Base62 to create a compact short code.
6. The application persists the mapping in PostgreSQL; a unique constraint protects against duplicate codes.
7. After a successful insert, the application returns the short URL with HTTP 201.

## 3.3 Redirect — Request Flow

```mermaid
sequenceDiagram
    actor Client
    participant App as Application Server
    participant Redis
    participant DB as PostgreSQL

    Client->>App: GET /{shortCode}
    App->>Redis: GET shortCode

    alt Cache Hit
        Redis-->>App: Original URL
    else Cache Miss
        Redis-->>App: Not Found
        App->>DB: Find URL by shortCode
        DB-->>App: Original URL
        App->>Redis: Store URL
    end

    App-->>Client: 302 Redirect

```

**Flow explanation:**
1. The client requests a short code.
2. The application checks Redis first.
3. On a cache hit, the mapping is read from Redis.
4. On a cache miss, the application queries PostgreSQL and caches an active mapping.
5. The application checks the mapping's status and expiration before redirecting.
6. If valid, the application returns HTTP 302 with a `Location` header.
7. If missing, disabled, or expired, the application returns an appropriate error response.

**Cache correctness:** Cached entries must not outlive the URL's expiration time. Updates or disabling a URL must invalidate or update the corresponding cache entry.

## 3.4 Role of Each Component

### Client
The client represents a browser or application using the URL Shortener. It submits long URLs to the create endpoint and receives a short URL in response. It also requests short URLs to trigger redirects. The client follows the HTTP redirect response to navigate to the original destination. Communication with the service uses HTTPS.

### DNS
DNS resolves the URL Shortener's domain name to the public endpoint of the service. It allows clients to use a human-readable domain rather than an IP address. DNS is part of name resolution; it does not perform application-level load balancing by itself. The DNS and endpoint configuration must be designed to support the chosen availability setup.

### Load Balancer
The load balancer receives incoming HTTP/HTTPS traffic and distributes requests across healthy application instances. Health checks help prevent traffic from being sent to unhealthy instances. It provides a stable entry point and supports horizontal scaling. The load-balancing service itself must be deployed with high availability to avoid becoming a single point of failure.

### Application Servers
Application servers implement the URL Shortener's business logic. They validate submitted URLs, obtain unique IDs, encode IDs into Base62 short codes, and persist URL mappings. For redirects, they check Redis and fall back to PostgreSQL on a cache miss. They validate URL status and expiration before returning a redirect. The instances are stateless so multiple instances can serve requests interchangeably.

### Redis Cache
Redis stores frequently accessed short-code mappings in memory to reduce database reads and redirect latency. The application uses a cache-aside pattern: it checks Redis first and queries PostgreSQL on a cache miss. Valid mappings can then be added to Redis with a bounded TTL. An eviction policy such as `allkeys-lru` can remove less recently used keys when memory reaches its configured limit. Redis is not the source of truth and must be recoverable from PostgreSQL.

### PostgreSQL Database
PostgreSQL persistently stores short-code mappings and their metadata, such as original URL, creation time, and expiration time. It is the source of truth for the service. A unique constraint on `short_code` enforces mapping uniqueness, while an index supports lookup by short code. A sequence can provide atomic IDs for Base62 encoding. Replication, backups, indexing, and partitioning must be planned as data volume grows.

### Redis Replica
A Redis replica maintains a copy of data from the primary Redis instance. It can support recovery or failover when combined with an appropriate Sentinel, Cluster, or managed-service configuration. The application must reconnect to the promoted primary after failover. Replication does not replace PostgreSQL persistence because Redis remains a cache.

### PostgreSQL Standby
A PostgreSQL standby receives replicated changes from the primary database. It can be promoted during a primary failure when an appropriate failover mechanism is configured. Replication lag and possible recovery-point loss must be considered. Regular backups and tested restore procedures are still required; a standby is not a substitute for backups.

---

# Part 4 — Key Design Decisions

## 4.1 Short Code Generation: Hash vs Counter vs Pre-generated Keys

### Hash-based generation
A hash function transforms an input URL into a fixed-length digest. Taking only part of the digest can create collisions, so the system must detect collisions and retry with a different input or strategy. The same input URL may produce the same code unless the input includes a unique value or salt.

### Counter-based generation
The system obtains a unique numeric ID from an atomic sequence and encodes it using Base62. This is straightforward and avoids hash collisions as long as ID allocation is unique. A centralized sequence introduces a dependency on the database and can become a coordination bottleneck at higher write rates. Sequential codes are also predictable unless an obfuscation strategy is added.

### Pre-generated keys
The system creates short codes ahead of time and stores them in an available-key pool. A create request atomically claims one unused key and associates it with the original URL. This reduces code-generation work during the request but adds pool management, replenishment, and atomic allocation complexity.

### Selected approach
Use **counter-based IDs with Base62 encoding** for the initial design. A shared PostgreSQL sequence provides atomic unique IDs across application instances. Add a unique constraint on `short_code` as a final integrity safeguard.

Base62 has 62 possible characters. The theoretical capacity of six-character codes is:

\[
62^6 = 56,800,235,584
\]

This is greater than the estimated 6 billion records over five years. Six characters therefore provide sufficient theoretical code space for this estimate, although the actual sequence range and any reserved codes must also be considered.

**Trade-offs:** simple and collision-free ID allocation, but it introduces a database dependency for ID generation and sequential IDs are guessable. For higher write scale, consider range allocation or a distributed ID generator. Base62 is encoding, not encryption.

## 4.2 Database Selection: SQL vs NoSQL

**Selected database: PostgreSQL (SQL).**

The core data is structured and consists mainly of a short-code-to-original-URL mapping with metadata. PostgreSQL provides transactions, unique constraints, indexing, and mature replication options. A unique constraint on `short_code` protects data integrity, and an index supports lookup by the short code.

**Trade-offs:** scaling a relational database to billions of records requires careful capacity planning, partitioning, replication, and potentially sharding. NoSQL could also be appropriate for a very large distributed key-value workload, but a read-heavy workload alone does not automatically make NoSQL the better choice.

Redis will reduce repeated reads, while PostgreSQL remains the source of truth.

## 4.3 Caching Strategy and Eviction Policy

Use **Redis with the cache-aside pattern** between application servers and PostgreSQL.

- Check Redis first for a requested short code.
- On a cache hit, retrieve the mapping from Redis.
- On a cache miss, query PostgreSQL and cache an active mapping.
- Bound the cache TTL by the URL's remaining lifetime.
- Invalidate or update cached entries when a URL is disabled or modified.

Use an LRU-oriented eviction policy, such as Redis `allkeys-lru`, when the cache reaches its configured memory limit. LRU favors recently accessed entries. TTL and eviction are different: TTL controls key expiration by time, while eviction selects keys to remove under memory pressure.

**Trade-offs:** Redis reduces database load and can improve redirect latency, but introduces infrastructure cost, cache misses, invalidation concerns, and increased database load during cache failure. The application needs a controlled fallback and protection against overwhelming PostgreSQL if Redis becomes unavailable.

## 4.4 Single Point of Failure (SPOF)

Potential single points of failure in a single-instance deployment include the load balancer, application server, Redis instance, and PostgreSQL primary.

Mitigations:
- **Load balancer:** use a highly available managed or redundant load-balancing service.
- **Application servers:** deploy multiple stateless instances across failure domains and use health checks.
- **Redis:** use replication with a configured failover mechanism, such as Sentinel, Cluster, or a managed Redis service.
- **PostgreSQL:** use a standby/replica with a tested promotion and failover mechanism, plus regular backups and restore testing.

These measures reduce single-instance dependencies but do not guarantee zero downtime or zero data loss. Failover behavior, replication lag, recovery objectives, and failure-domain placement must be tested.

---

# Final Design Summary

| Area | Decision |
|---|---|
| Core workflow | Create short URL and redirect |
| ID generation | Atomic PostgreSQL sequence + Base62 |
| Primary database | PostgreSQL |
| Cache | Redis, cache-aside |
| Eviction | LRU-oriented policy (`allkeys-lru`) |
| Cache expiration | TTL bounded by URL expiration |
| Application architecture | Multiple stateless instances |
| Database availability | Primary + standby with configured failover |
| Cache availability | Redis replication with configured failover |
| Average total RPS | Approximately 3,897 |
| Illustrative peak RPS | Approximately 11,690 (3× assumption) |
| Five-year raw storage | 3 TB, excluding indexes and overhead |

