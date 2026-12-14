# System design (HLD)
 
Building blocks on Saturdays in Phase 2, full designs in Phases 3 and 5. Back to the [master plan](./00-master-plan.md).
 
## 1. The 45-minute framework
 
| Minutes | Step | What to produce |
|---|---|---|
| 0–5 | Requirements | Three to five functional requirements; scale, latency and availability targets; what is out of scope |
| 5–10 | Estimation | Requests per second, storage per year, read-to-write ratio |
| 10–15 | API and data model | Endpoints with request and response; main tables or documents and their keys |
| 15–25 | High-level design | Boxes and arrows for the main read and write paths |
| 25–40 | Deep dive | Two components in detail, chosen by you or the interviewer |
| 40–45 | Wrap-up | Bottlenecks, failure modes, what you would monitor |
 
At SDE-2 level you are judged on driving this structure yourself and on naming trade-offs, not on knowing exotic technology.
 
## 2. Numbers to remember
 
- One day is 86,400 seconds, roughly 10^5.
- One million requests a day is about 12 a second.
- One billion requests a day is about 12,000 a second.
- Memory access takes nanoseconds, an SSD read takes around 100 microseconds, a call within a data centre takes around a millisecond, a cross-region call takes tens to hundreds of milliseconds.
- 99.9% availability allows about 8.8 hours of downtime a year; 99.99% allows about 53 minutes.
 
## 3. Building blocks
 
### Estimation, latency and throughput (week 4)
 
1. Estimate requests per second and storage for a service with 10 million daily users.
2. Latency vs throughput: how can raising one hurt the other?
3. Why design to p99 and not the average?
4. Vertical vs horizontal scaling: where does each stop working?
 
### Databases and indexing (week 5)
 
1. When do you pick relational, key-value, document, wide-column and search stores?
2. How do you choose a primary key and a partition key?
3. What does an index cost on writes?
4. How do you store and query time-series data?
5. Where do you keep large files, and what goes in the database?
 
### Caching (week 6)
 
1. Where can caches sit between the browser and the database?
2. What do you cache, with what key and what TTL?
3. How do you keep the cache and the database consistent?
4. What happens when the cache cluster goes down?
5. How does a CDN decide what to serve?
 
### Load balancing and scaling (week 7)
 
1. Layer 4 vs layer 7 load balancing.
2. Round robin, least connections, consistent hashing: when each?
3. Why should services be stateless, and where does session state go?
4. How does autoscaling decide when to add instances?
5. How do health checks remove a bad instance?
 
### Queues and async processing (week 8)
 
1. When do you put a queue between two services?
2. Queue vs log-based stream.
3. What is back-pressure, and how do you apply it?
4. How do you process a message exactly once from the user's point of view?
5. How do you order messages for one user while processing users in parallel?
 
### Replication, consistency and CAP (week 9)
 
1. Leader–follower vs multi-leader vs leaderless replication.
2. Synchronous vs asynchronous replication: what do you lose with each?
3. State CAP in one sentence, with an example of choosing availability and one of choosing consistency.
4. Strong vs eventual vs read-your-writes consistency.
5. What is a quorum?
6. How does a system elect a new leader, and what is split brain?
 
### Partitioning and consistent hashing (week 10)
 
1. Range vs hash partitioning.
2. What is a hot partition, and how do you fix one?
3. How does consistent hashing reduce data movement when nodes change? What do virtual nodes add?
4. How do you query across partitions?
5. How do you generate unique IDs across many machines?
 
### Reliability (week 11)
 
1. Timeouts, retries, circuit breakers, bulkheads: what failure does each address?
2. What is graceful degradation? Give an example.
3. How do you design for a whole region failing?
4. Recovery time objective vs recovery point objective.
5. What would you alert on, and what would you only put on a dashboard?
6. How do you deploy a risky change safely?
 
## 4. Design problems
 
For each: do it alone on paper in 45 minutes, then compare with a reference, then present it aloud a week later.
 
### URL shortener (week 12)
 
- **Must discuss:** ID generation (counter with base-62, or hash with collision handling), read-heavy path with cache, redirect status code, expiry.
- **Follow-ups:** How do you support custom aliases? How do you count clicks without slowing redirects? How do you stop abuse?
 
### Rate limiter (week 13)
 
- **Must discuss:** algorithms and their burst behaviour, where the limiter runs (gateway or service), counters in Redis, atomic check-and-increment.
- **Follow-ups:** What happens when Redis is down: fail open or fail closed? How do you limit per user, per IP and per API key together? How do limits stay accurate across regions?
 
### Notification system (week 14)
 
This is Project 1. Make it your strongest design.
 
- **Must discuss:** API to queue to workers, retry with backoff, dead-letter queue, idempotency, user preferences, provider failover, at-least-once delivery.
- **Follow-ups:** How do you send 10 million notifications in an hour? How do you prioritise an OTP over a marketing message? How do you prove a notification was sent?
 
### Job scheduler (week 15)
 
- **Must discuss:** storing jobs with their next run time, workers claiming jobs without duplicates, leases and heartbeats, retries, recurring jobs.
- **Follow-ups:** What happens when a worker dies mid-job? How do you run a job at an exact time at scale? How do you avoid a thundering herd at midnight?
 
### Document storage and search (week 16)
 
This is Project 2.
 
- **Must discuss:** metadata in a database and content in object storage, upload flow, search index, pagination, access control, caching.
- **Follow-ups:** How do you keep the search index in step with the database? How do you handle a 5 GB upload? How do you make sure users only find documents they may see?
 
### News feed (week 21)
 
- **Must discuss:** fan-out on write vs fan-out on read, the celebrity problem, feed cache, ranking, pagination.
- **Follow-ups:** How do you mix both fan-out approaches? How do you handle a deleted post?
 
### Chat system (week 22)
 
- **Must discuss:** persistent connections, message storage and ordering, delivery and read receipts, offline users, group chats.
- **Follow-ups:** How do you route a message to the server holding the recipient's connection? How do you sync several devices?
 
### Enterprise RAG platform (week 23)
 
Read [05-genai.md](./05-genai.md) first.
 
- **Must discuss:** ingestion pipeline, chunking, embedding, vector and keyword indexes, retrieval with permission filters, reranking, generation with citations, evaluation, cost and latency.
- **Follow-ups:** How do you handle 10 million documents? How do you re-index when a document changes? How do you stop one tenant seeing another tenant's data? How do you know answers are getting better or worse?
 
### Extra designs for Phase 6
 
- **Payment or ledger service** (bank GCCs): idempotency, double-entry, reconciliation, exactly-once from the customer's view.
- **API gateway** (your edge): authentication, quotas, routing, observability, zero-downtime configuration changes.
- **Ticket booking:** seat holds and contention.
- **Typeahead search:** tries or prefix indexes, ranking, caching.
- **Distributed cache:** partitioning, replication, eviction.
- **Metrics and logging pipeline:** ingestion, storage tiers, querying.
 
## 5. Questions interviewers ask about any design
 
1. What is the single point of failure here?
2. What breaks first at ten times the load?
3. What happens if this call times out?
4. Where can data be lost?
5. Where can the same action happen twice?
6. How do you know it is working in production?
7. What would you build first if you had two weeks?
8. What did you choose not to build, and why?
 
## 6. Common mistakes
 
- Starting to draw before asking about scale.
- Naming a technology without saying why.
- Designing only the happy path.
- Going deep on one component and never finishing the end-to-end flow.
- Staying silent while thinking.
