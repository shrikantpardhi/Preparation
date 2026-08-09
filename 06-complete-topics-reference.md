# Complete Topics Reference — Everything Required, In Detail

This document is the full syllabus behind the roadmap — every topic you need to actually know, grouped by area, with the specific sub-topics interviewers probe. Use it as a checklist alongside the weekly plan; tick off sub-topics as you get comfortable, not just the headline topic.

---

## 1. Core Java (foundation — must be rock solid at 7 YOE)

- **Language fundamentals**: OOP principles (encapsulation, inheritance, polymorphism, abstraction) with real tradeoffs, not textbook definitions; interfaces vs abstract classes; composition vs inheritance
- **Collections framework**: List/Set/Map implementations and internal working (HashMap internals — hashing, collision handling, resize/rehash; ConcurrentHashMap internals; TreeMap/TreeSet ordering)
- **Concurrency & multithreading**: Thread lifecycle, synchronized vs Lock, wait/notify, ExecutorService and thread pools, CompletableFuture, volatile vs synchronized, deadlocks/livelocks and how to avoid them, thread-safety of common collections
- **JVM internals**: memory model (heap/stack/metaspace), garbage collection (generational GC, common collectors — G1, ZGC — at a conceptual level), classloading basics
- **Exception handling**: checked vs unchecked exceptions, best practices, custom exceptions
- **Java 8+ features**: streams API (map/filter/reduce, parallel streams and when NOT to use them), lambda expressions, Optional, functional interfaces
- **Generics and type erasure** — at least conceptual fluency
- **Modern Java (17+/21) features** if your target companies are current: records, sealed classes, pattern matching, virtual threads (Project Loom) — increasingly asked at companies on modern LTS versions

## 2. Spring / Spring Boot & Microservices

- **Spring core**: dependency injection, bean lifecycle, application context, profiles/configuration management
- **Spring Boot**: auto-configuration, starters, actuator (health checks, metrics)
- **Spring Data JPA / Hibernate**: entity mapping, lazy vs eager loading, N+1 query problem and solutions, transaction management (@Transactional, propagation, isolation levels)
- **REST API design**: proper status codes, versioning strategies, pagination, idempotency for POST/PUT, HATEOAS (know it exists, rarely required in depth)
- **Microservices patterns**: service discovery (Eureka/Consul), API gateway, circuit breaker (Resilience4j/Hystrix concepts), config server, distributed tracing (Zipkin/Jaeger), saga pattern for distributed transactions, event-driven architecture
- **Messaging**: Kafka (topics, partitions, consumer groups, offset management, delivery semantics), or RabbitMQ equivalents — producer/consumer patterns, dead-letter queues, retry strategies
- **Security**: Spring Security basics, OAuth2/JWT flow, authentication vs authorization, securing service-to-service calls
- **Testing**: unit testing (JUnit, Mockito), integration testing (Testcontainers), contract testing basics (Pact) — testing maturity is a real signal at senior level

## 3. React / Frontend

- **Core React**: component lifecycle, hooks (useState, useEffect, useMemo, useCallback, useRef) and when each is actually needed vs overused
- **State management**: local vs global state, Context API limitations, when to reach for Redux/Zustand/other libraries and why
- **Performance**: re-render causes and prevention, memoization, code-splitting/lazy loading, virtualization for long lists
- **Architecture at scale**: component design patterns (container/presentational, compound components), folder/module structure for large apps, micro-frontends (conceptual, if targeting large product orgs)
- **Data fetching**: REST/GraphQL integration patterns, caching strategies (React Query/SWR concepts), handling loading/error states properly
- **Testing**: component testing (React Testing Library), basics of E2E testing (Cypress/Playwright)
- **Browser fundamentals**: event loop, rendering pipeline basics, accessibility (a11y) basics — often overlooked but asked at senior level for full-stack roles

## 4. Python (for AI-integration track)

- **Language fluency**: enough to write production-quality code — typing/type hints, async/await, context managers, decorators
- **Ecosystem for AI work**: requests/httpx for API calls, Pydantic for structured data validation (heavily used in LLM-integration code), FastAPI basics if building AI-serving endpoints
- **Data handling**: pandas basics for any data-adjacent work, basic numpy familiarity

## 5. AI/ML Integration (your differentiator — see `03-ai-ml-upskilling.md` for full plan)

- **LLM fundamentals**: prompting patterns (few-shot, chain-of-thought at a practical level), system vs user prompts, structured/JSON output, function/tool calling, streaming
- **Embeddings & retrieval**: what embeddings represent, cosine/dot-product similarity, chunking strategies and their tradeoffs, vector databases (pgvector, Pinecone, Qdrant, Weaviate — pick one deeply)
- **RAG architecture**: full pipeline (ingest → chunk → embed → store → retrieve → rerank → generate), evaluation of retrieval quality, hallucination mitigation
- **Agents**: tool calling, multi-step planning, memory, when an agent is overkill vs a simple pipeline
- **Production concerns**: cost/latency tradeoffs, caching LLM responses, observability (logging prompts/responses, tracing multi-step calls), guardrails and prompt-injection awareness, evaluation loops (golden datasets, human-in-the-loop review)

## 6. Data Structures & Algorithms (see `02-dsa-prep.md` for schedule)

- **Core structures**: arrays, strings, linked lists (singly/doubly), stacks, queues, hash maps/sets, trees (binary, BST, balanced trees conceptually), heaps/priority queues, tries, graphs (adjacency list/matrix)
- **Core algorithms/patterns**: two pointers, sliding window, binary search (including "binary search on the answer"), BFS/DFS, topological sort, union-find, backtracking, greedy algorithms, dynamic programming (1D, 2D, knapsack family, interval DP, DP on trees/graphs), Dijkstra/Bellman-Ford, minimum spanning tree (Prim's/Kruskal's)
- **Complexity analysis**: Big-O for time and space, being able to state and justify complexity of your own solution unprompted

## 7. System Design (see `01-system-design-prep.md` for full schedule)

- **Fundamentals**: scalability (horizontal vs vertical), load balancing (L4/L7), caching strategies and invalidation, CDNs
- **Data layer**: SQL vs NoSQL tradeoffs, indexing, replication, sharding/partitioning strategies, CAP theorem, consistency models
- **Distributed systems patterns**: message queues, rate limiting algorithms, distributed locks, idempotency, circuit breakers, saga pattern, eventual consistency
- **Classic design problems**: URL shortener, rate limiter, notification system, chat system, payments/ledger system, news feed, search/autocomplete, distributed job scheduler
- **AI-system design** (differentiator): designing a RAG pipeline or agent system at scale — latency, cost, evaluation, and reliability tradeoffs

## 8. Databases (SQL & NoSQL)

- **SQL**: normalization, indexing strategies (B-tree, composite indexes), query optimization/execution plans, transactions and isolation levels, common pitfalls (N+1 queries, missing indexes)
- **NoSQL**: document stores (MongoDB) vs key-value (Redis) vs wide-column (Cassandra) vs graph DBs — when to pick each, consistency tradeoffs
- **Redis specifically**: caching patterns, pub/sub, distributed locks, rate limiting implementation

## 9. Cloud & DevOps (pick AWS unless a target company signals otherwise)

- **Core services**: EC2/compute basics, S3, RDS, Lambda (serverless concepts), VPC/networking basics, IAM (roles/policies)
- **Containers & orchestration**: Docker fundamentals (images, layers, multi-stage builds), Kubernetes basics (pods, deployments, services, ConfigMaps/Secrets) — at least conceptual fluency even if not deep expertise
- **CI/CD**: pipeline design (build/test/deploy stages), basic familiarity with Jenkins/GitHub Actions/GitLab CI
- **Observability**: logging, metrics, distributed tracing — how you'd instrument a production system, not just tool names
- **Infrastructure as Code**: Terraform/CloudFormation at a conceptual level — knowing why it matters more than deep syntax mastery

## 10. Behavioral & Leadership Topics (see `04-resume-linkedin-behavioral.md` for full STAR prep)

- Ownership and end-to-end accountability for a system
- Handling production incidents and postmortems
- Technical conflict resolution and disagreement handling
- Mentoring and unblocking others
- Operating under ambiguity
- Driving cross-team technical decisions and stakeholder alignment
- Learning from failure/mistakes
- Articulating your biggest technical achievement with measurable impact
- "Why this company / why are you leaving" narratives — company-specific research required per target

## 11. Negotiation & Compensation Literacy (see `05-interview-and-application-tracker.md`)

- Understanding total comp structure: base, bonus, RSU/ESOP grants and vesting schedules, joining bonus, refreshers
- Market-rate research per level/company (not just generic "average salary" numbers)
- Running competing offers and timeline compression across pipelines
- Reading equity offers critically (vesting cliffs, back-loading, company stage/valuation context for startups)

---

## How to use this document

- Treat each numbered section as a checklist — go through sub-topics and mark: **Not started / Familiar / Interview-ready**.
- "Interview-ready" means you can explain the topic out loud, unprompted, with a concrete example from your own experience or a project — not just recognize it when you read it.
- Re-visit this list at each monthly self-check (see `00-master-roadmap.md`) to catch gaps before they show up in a real interview.
