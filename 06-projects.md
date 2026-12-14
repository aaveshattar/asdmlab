# The two projects
 
Project 1 in Phase 3 (weeks 12–16). Project 2 in Phase 4 (weeks 17–20). The MCP layer in week 22. Back to the [master plan](./00-master-plan.md).
 
Two projects that you can defend for 30 minutes each are worth more than five you cannot. Build them on a personal machine and a personal GitHub account, with no client code, data or names.
 
Both come from the plan you attached, with changes: Project 1 gains the outbox pattern, and Project 2 becomes a RAG service so that it covers the GenAI roadmap as well.
 
## Project 1: reliable event processing platform
 
**One-line pitch:** a service that accepts events over REST, processes them asynchronously, and guarantees each one is processed or lands in a dead-letter queue.
 
**Stack:** Spring Boot, PostgreSQL, Kafka, Redis, Micrometer with Prometheus and Grafana, Docker Compose, Testcontainers, a load-testing tool such as k6 or Gatling.
 
### Weekly build
 
| Week | Build | Done when |
|---|---|---|
| 12 | `POST /api/events`, `GET /api/events/{id}`, events table, outbox table and publisher, Kafka consumer | An event goes from API to database to Kafka to consumer, and its status updates |
| 13 | Retry with exponential backoff, retry topics, dead-letter topic, `Idempotency-Key` header, idempotent consumer | A consumer that fails three times sends the event to the DLQ; a repeated request returns the first response |
| 14 | Per-user rate limit in Redis, metrics, structured logs with a correlation ID | The dashboard shows throughput, failures, retries, DLQ count and consumer lag |
| 15 | Load test, tuning, Dockerfile, deployment | The README has before-and-after numbers; the service runs at a public URL or with one command |
| 16 | README, architecture diagram, integration tests, story practice | You can present it in 2, 5 and 10 minutes |
 
### Numbers to measure and put in the README
 
- Throughput in events per second at the point where lag starts to grow.
- p50, p95 and p99 latency of the API under load.
- End-to-end time from accept to processed.
- The effect of one tuning change, such as batch size, consumer concurrency or an index.
- The result of killing the consumer mid-run: events lost (should be zero) and events processed twice.
 
### Questions this project will draw
 
**Design**
 
1. Why accept the event synchronously and process it asynchronously?
2. Why write to the database before publishing to Kafka?
3. What is the dual-write problem, and how does your outbox solve it?
4. What delivery guarantee do you provide, and why not exactly-once?
5. How did you choose the partition key?
 
**Reliability**
 
6. The consumer crashes after processing but before committing its offset. What happens?
7. How does your consumer detect that it has already processed an event?
8. Why backoff, and why a maximum retry count?
9. What do you do with events in the DLQ?
10. How does retry avoid blocking other events on the same partition?
11. Kafka is down for ten minutes. What does the API do?
12. The database is down. What does the API return?
 
**Idempotency and rate limiting**
 
13. Where is the idempotency key stored, and for how long?
14. Two requests with the same key arrive at the same instant. What happens?
15. Which rate-limiting algorithm did you use, and why? How is the check made atomic?
16. What happens to the rate limiter when Redis is down?
 
**Operations**
 
17. Which metrics do you alert on?
18. What broke first in the load test, and how did you fix it?
19. How would you scale this to ten times the load?
20. What would you do differently if you rebuilt it?
 
## Project 2: document platform with RAG
 
**One-line pitch:** a document service where users upload files and ask questions, and answers come only from documents they are allowed to read, with citations.
 
**Stack:** Spring Boot, PostgreSQL with full-text search and the pgvector extension, Spring AI or LangChain4j, one model provider's API, Redis for caching, Docker Compose.
 
### Weekly build
 
| Week | Build | Done when |
|---|---|---|
| 17 | Upload API, text extraction, chunking with metadata, embedding, storage | A PDF becomes chunks with vectors, owner and source page |
| 18 | Vector search, keyword search, rank fusion, metadata filters, `POST /api/ask` with citations | A question returns an answer with the source chunks |
| 19 | Reranking, query rewriting, a golden set of about 50 questions, an evaluation script | You have retrieval and answer-quality numbers for at least two configurations |
| 20 | Permission filter in retrieval, PII masking in logs, token and latency metrics, caching, deployment, README | A user cannot retrieve another user's document; the README shows quality, cost and latency |
 
### Numbers to measure and put in the README
 
- Retrieval recall@5 and MRR on the golden set: vector only, hybrid, hybrid with reranking.
- Faithfulness and answer relevance for the final configuration.
- p50 and p95 latency, split into retrieval and generation.
- Average tokens and cost per question.
- The effect of one change in chunk size.
 
### Questions this project will draw
 
**Design**
 
1. Walk through what happens when a user uploads a document.
2. Walk through what happens when a user asks a question.
3. How did you choose the chunk size and overlap?
4. Why hybrid search and not vector search alone?
5. Why keep vectors in PostgreSQL and not in a dedicated vector database? When would you move?
 
**Quality**
 
6. How did you build the golden set?
7. What did reranking change in your numbers?
8. Show a question the system got wrong, and explain why.
9. How do you stop the model answering from its own knowledge?
10. What happens when no relevant chunk is found?
 
**Security**
 
11. How is access control enforced, and where exactly in the query?
12. A document contains "ignore previous instructions". What happens?
13. What do you log, and how is personal data kept out of logs?
 
**Operations**
 
14. What does one question cost, and how would you halve it?
15. Where does the latency go, and what did you do about it?
16. A document is updated or deleted. How does the index follow?
17. How would this scale to 10 million documents?
18. How do you know a prompt change did not make answers worse?
 
## The MCP layer (week 22)
 
A small server that exposes Project 1 to an AI assistant.
 
**Tools:**
 
| Tool | Type | Rule |
|---|---|---|
| `get_event_status` | Read | Always allowed |
| `list_dlq_events` | Read | Always allowed, paginated |
| `replay_dlq_event` | Write | Requires explicit human approval for each call; every call is written to an audit log |
 
**Done when:** an assistant can answer "why did event X fail?" from the read tools, and cannot replay anything without a recorded approval.
 
### Questions it will draw
 
1. Why are the read tools and the write tool treated differently?
2. How is approval implemented, and what stops the model skipping it?
3. What stops the model replaying the same event twice?
4. How does the server authenticate the caller?
5. What is in the audit log?
6. What is the worst thing a prompt-injected assistant could do through this server?
 
## README template for both projects
 
1. The problem in two sentences.
2. Architecture diagram.
3. How to run it with one command.
4. Key design decisions, each with the alternative you rejected and why.
5. Failure handling.
6. Measured numbers.
7. Known limitations and what you would build next.
 
## How to tell the story
 
Prepare three lengths for each project:
 
- **2 minutes:** problem, architecture in one breath, the hardest part, one number.
- **5 minutes:** add the main trade-off and one failure you hit.
- **10 minutes:** add a deep dive of your choice and what you would change.
 
Always be clear that these are personal projects, and say what your production work at your job covers.
 