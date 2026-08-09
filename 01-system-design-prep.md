# System Design Preparation Plan

This is the single highest-leverage skill for reaching ₹1 Cr+ level interviews. Senior/staff loops weight this as heavily as coding, sometimes more.

## How to study (method, not just topics)

1. **Learn the concept** (read/watch, 1 topic at a time).
2. **Apply it** by designing a small system that uses it.
3. **Say it out loud** — system design is a communication skill as much as a technical one. Practice narrating your thinking, not just drawing boxes.
4. Keep a personal "patterns doc" — one page per concept with a diagram and 2-3 sentences on when to use it and its tradeoffs.

## Topic-by-topic plan (Weeks 1–14)

### Weeks 1-2: Fundamentals

**Client-server & networking basics**
- Client-server model, request/response lifecycle
- DNS resolution (how a domain name becomes an IP, TTL, DNS caching)
- HTTP/HTTPS fundamentals: methods, status codes, headers, keep-alive, HTTP/2 vs HTTP/1.1
- TCP vs UDP — when each is used, why WebSockets sit on top of TCP

**Load balancing**
- L4 (transport layer) vs L7 (application layer) load balancing — what each can/can't see and route on
- Load balancing algorithms: round robin, least connections, weighted, consistent hashing
- Health checks, sticky sessions, and when they cause problems

**Scaling fundamentals**
- Horizontal vs vertical scaling — cost, limits, and failure-mode differences
- Stateless vs stateful services — why statelessness is the default goal for horizontal scaling
- Single point of failure identification — practice spotting SPOFs in any design you sketch

**CAP theorem & consistency**
- CAP theorem: what "pick 2 of 3" actually means in practice (you can't really "choose" partition tolerance away in a distributed system)
- Consistency models: strong consistency, eventual consistency, causal consistency — real examples of where each is acceptable
- Read-your-writes consistency, monotonic reads — subtler consistency guarantees that come up in interviews

**Caching**
- Cache-aside (lazy loading), write-through, write-back (write-behind) — tradeoffs of each
- Cache invalidation strategies (TTL-based, event-based) — "the two hard things in computer science" joke exists for a reason, understand why
- CDN basics: edge caching, cache-control headers, when a CDN helps vs doesn't
- In-memory caches (Redis/Memcached) — eviction policies (LRU, LFU), when to use each

- **Practice**: design a simple pastebin/URL shortener

### Weeks 3-4: Data layer

**SQL vs NoSQL**
- Relational model, ACID properties (Atomicity, Consistency, Isolation, Durability) — be able to explain each precisely
- NoSQL categories: key-value (Redis, DynamoDB), document (MongoDB), column-family (Cassandra), graph (Neo4j) — when each fits
- BASE (Basically Available, Soft state, Eventual consistency) as NoSQL's typical tradeoff vs ACID

**Indexing & query performance**
- B-tree indexes — how they work at a conceptual level, why they speed up range queries
- Composite indexes, covering indexes, when an index hurts write performance
- Query optimization basics: N+1 query problem, query plans, avoiding full table scans

**Replication**
- Leader-follower (master-slave) replication — synchronous vs asynchronous, replication lag
- Leader election and failover — what happens when the leader dies
- Multi-leader and leaderless replication — where they're used, why they're harder to reason about

**Partitioning/sharding**
- Range-based sharding, hash-based sharding, geo-based sharding — tradeoffs of each (hot spots, rebalancing cost)
- Consistent hashing — why it's used to minimize data movement when nodes are added/removed
- Cross-shard queries and joins — why they're expensive, how systems avoid them

**Scaling patterns**
- Read replicas for read-heavy workloads
- Connection pooling — why raw connection counts become a bottleneck at scale
- Database connection limits and how services around a DB (like PgBouncer) address them

- **Practice**: design a system with a sharded user database (e.g., a social media user store)

### Weeks 5-6: Microservices & communication patterns

**Communication styles**
- Synchronous (REST, gRPC) vs asynchronous (message queues, event streaming) — latency, coupling, and failure-mode tradeoffs
- REST API design basics: resource modeling, idempotent methods, versioning strategies
- gRPC — when protobuf/binary protocols are worth the complexity over REST/JSON

**Kafka / event streaming (you have real exposure here — deepen it)**
- Topics, partitions, offsets — how partition count relates to parallelism
- Consumer groups — how multiple consumers split partition load
- Delivery guarantees: at-most-once, at-least-once, exactly-once — what each actually costs to implement
- Producer/consumer failure handling, retry and backoff strategies

**Service infrastructure**
- Service discovery (client-side vs server-side, e.g. Eureka/Consul patterns)
- API gateways — routing, auth, rate limiting, request aggregation at the edge
- Circuit breakers — closed/open/half-open states, why they prevent cascading failures
- Bulkheading — isolating failures so one overloaded dependency doesn't take down everything

**Distributed transactions**
- Two-phase commit — why it's rarely used at scale (blocking, coordinator SPOF)
- Saga pattern — choreography vs orchestration, compensating transactions
- Eventual consistency across services — accepting and designing around it rather than fighting it

- **Practice**: design an order processing system for e-commerce (classic saga pattern question)

### Weeks 7-8: Scalability patterns

**Rate limiting**
- Token bucket, leaky bucket, fixed window, sliding window algorithms — how each behaves under bursty traffic
- Where rate limiting lives: client-side, API gateway, or per-service
- Distributed rate limiting — why a naive per-instance counter breaks across multiple servers

**Distributed coordination**
- Distributed locks — Redis-based (Redlock) and Zookeeper-based approaches, and their failure edge cases
- Leader election algorithms at a conceptual level (Zookeeper/etcd-style)
- Consensus basics — Paxos/Raft at a conceptual level (you don't need to implement them, but should know what problem they solve)

**Async processing**
- Message queues for decoupling (SQS/RabbitMQ-style) vs event streams (Kafka-style) — when to use which
- Dead-letter queues — handling poison messages that repeatedly fail processing
- Backpressure — what happens when consumers can't keep up with producers, and how systems handle it

**Idempotency**
- Idempotency keys — why they matter for retried requests (especially payments)
- Designing APIs to be safely retryable

- **Practice**: design a rate limiter; design a distributed job scheduler

### Weeks 9-10: High-stakes classic problems

**Payments/ledger system**
- Double-entry bookkeeping — why it's the standard model for financial correctness
- Idempotency in payment retries, reconciliation processes for catching drift
- Handling partial failures in multi-step payment flows (auth → capture → settlement)

**Notification system**
- Fan-out patterns for push/email/SMS at scale
- Retry policies, exponential backoff, and dead-letter handling for failed notifications
- Deduplication — avoiding double-sends on retry

**Chat/messaging system**
- WebSockets vs long polling vs Server-Sent Events — tradeoffs for real-time delivery
- Message ordering guarantees, and what breaks them across distributed servers
- Delivery guarantees (sent/delivered/read receipts), offline message handling

- **Practice**: pick 2 of the above, design fully in 40 min, then review against a reference solution

### Weeks 11-12: Search, feeds, and AI-integrated systems

**Search/autocomplete**
- Inverted index fundamentals — how text search engines map terms to documents
- Ranking basics (relevance scoring, TF-IDF conceptually)
- Trie-based autocomplete, prefix matching at scale

**Feed/ranking systems**
- Fan-out on write vs fan-out on read — tradeoffs for celebrity/high-follower-count edge cases
- Feed ranking basics — recency vs engagement-based scoring

**RAG-based systems (increasingly asked at AI-forward companies — a genuine differentiator for you)**
- Chunking strategy — fixed-size vs semantic chunking, overlap tradeoffs
- Vector DB choice and indexing (HNSW conceptually) — approximate nearest neighbor search tradeoffs
- Retrieval + reranking — why a second-stage reranker often improves results over raw vector similarity
- Caching embeddings and responses to control cost/latency
- Latency/cost tradeoffs specific to LLM calls (token costs, streaming vs blocking responses)

- This category directly plays to your Python + AI upskilling — it's a genuine differentiator if you can speak to it fluently

### Weeks 13-14: Full mock design sessions
- Do 6-8 full 40-45 minute mock designs, mixing topics above
- Alternate: 1 with a peer/mentor giving live feedback, 1 solo timed and self-graded against a rubric

## Rubric to self-grade every mock (use this every time)

- [ ] Did I clarify requirements and scale (QPS, data size, read/write ratio) before designing?
- [ ] Did I start with a simple high-level design before diving into details?
- [ ] Did I identify the 1-2 hardest tradeoffs and explain my choice, not just list options?
- [ ] Did I address failure modes (what happens when a component goes down)?
- [ ] Did I manage time — high-level design in first 15 min, deep dive in next 20, wrap-up in last 5-10?
- [ ] Did I talk continuously, explaining my thinking, rather than going silent while drawing?

## Resources
- Books: *Designing Data-Intensive Applications* (Kleppmann) — the single best resource, worth reading cover to cover even if slow
- *System Design Interview* Vol 1 & 2 (Alex Xu) — good for interview-specific patterns
- Practice platforms: interviewing.io, Pramp, or a study partner from your network
- Real-world engineering blogs: read how Uber, Netflix, Razorpay, Flipkart actually built specific systems — these give you authentic detail interviewers notice

## Common mistake to avoid
Don't memorize "the" design for each classic problem. Interviewers change constraints mid-interview specifically to see if you're reasoning or reciting. Practice adapting a design when they say "now assume 100x the traffic" or "now assume writes must never be lost."
