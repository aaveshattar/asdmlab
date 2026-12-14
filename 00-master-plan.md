# Career plan: Java full-stack (Accenture, ₹15.48 LPA) to SDE-2
 
Prepared 14 December 2026. Covers 14 December 2026 to October 2027.
 
## 1. Goal
 
Primary goal: an SDE-2 offer at **₹30–40 LPA total compensation by August 2027**.
 
Positioning: *a Java backend engineer who owns production services and can ship GenAI features safely.* You stay Java-first. GenAI is a layer on top, not a restart.
 
| Tier | Example company and level | Avg total comp (Levels.fyi, Dec 2026) |
|---|---|---|
| Today | Accenture SSE / Team Lead | ₹12.2 / ₹17.0 LPA |
| Likely | JPMorgan 601, Oracle IC-2, Goldman Analyst | ₹27.9 / ₹28.0 / ₹30.1 LPA |
| Target | Walmart P3, Flipkart SDE-2, Oracle IC-3, Goldman Associate, JPMorgan 602 | ₹33.7 / ₹37.0 / ₹37.1 / ₹39.6 / ₹42.2 LPA |
| Stretch | Salesforce MTS, Microsoft 61, Amazon L5 | ₹47.3 / ₹49.4 / ₹63.1 LPA |
 
Total compensation includes stock and bonus, so fixed pay is lower than these figures.
 
## 2. Assumptions
 
Change any of these and the plan shifts.
 
- **Time:** 12 hours a week. At 8 hours a week, add about three months (stretch Phases 2 and 6).
- **Notice period:** 90 days. Confirm the real number and the buyout policy in week 1.
- **DSA level:** basic to average. If you have already solved 150+ problems, compress Phase 2 to five weeks.
- **Daily work:** Java and Spring Boot, with some frontend.
- **Location:** open to Bengaluru, Hyderabad or Pune.
 
Build the projects on a personal machine and a personal GitHub account. Never use client code, data or names.
 
## 3. Weekly routine (12 hours)
 
| Day | Time | What |
|---|---|---|
| Mon–Fri | 45 min | DSA: the week's problems, one or two a day |
| Mon–Fri | 45 min | Track of the week (Java/backend, project, or GenAI) |
| Saturday | 3 h | 90 min design (LLD or HLD) and 90 min project or build work |
| Sunday | 90 min | Re-solve three problems from the error log; answer the week's questions aloud; plan next week |
 
## 4. Phases
 
| Phase | Weeks | Dates | Focus | Topic file |
|---|---|---|---|---|
| 1 | 1–3 | 14 Dec – 3 Jan | Java, Spring and JPA depth; start DSA | [01](./01-java-backend.md), [02](./02-dsa.md) |
| 2 | 4–11 | 4 Jan – 28 Feb | DSA core, weekly LLD, HLD building blocks | [02](./02-dsa.md), [03](./03-lld.md), [04](./04-system-design.md) |
| 3 | 12–16 | 1 Mar – 4 Apr | Project 1 and core HLD designs | [06](./06-projects.md), [04](./04-system-design.md) |
| 4 | 17–20 | 5 Apr – 2 May | GenAI fundamentals and Project 2 (RAG) | [05](./05-genai.md), [06](./06-projects.md) |
| 5 | 21–24 | 3 May – 30 May | Agents and MCP, mocks, first applications | [05](./05-genai.md), [07](./07-interviews-and-job-search.md) |
| 6 | 25–37 | 31 May – 29 Aug | Interview loops and negotiation | [07](./07-interviews-and-job-search.md) |
| 7 | — | Sep – Oct 2027 | Resign on a written offer, serve notice, join | — |
 
## 5. Week-by-week calendar
 
Problem numbers are LeetCode numbers; titles are in [02-dsa.md](./02-dsa.md).
 
### Phase 1: refresh what you already use
 
| Week | Dates | Backend track | DSA | Design | Other |
|---|---|---|---|---|---|
| 1 | 14–20 Dec | Core Java, collections, HashMap internals, generics | 1, 26, 121, 217, 238, 53 | — | Get notice and buyout policy in writing; start the tracker |
| 2 | 21–27 Dec | Concurrency, executors, CompletableFuture, JVM memory and GC | 189, 88, 122, 283, 560, 128 | — | Resume v1; LinkedIn and Naukri profiles |
| 3 | 28 Dec – 3 Jan | Spring core, Boot, MVC, transactions, JPA, SQL indexes | 242, 49, 387, 383, 347, 3 | SOLID refresh | List 30 target companies and people who could refer you |
 
### Phase 2: DSA core, LLD, HLD building blocks
 
| Week | Dates | Backend track | DSA | LLD (Saturday) | HLD building block |
|---|---|---|---|---|---|
| 4 | 4–10 Jan | REST design, validation, error handling | Two pointers: 125, 167, 11, 15, 80, 42 | Parking lot | Latency, throughput, estimation |
| 5 | 11–17 Jan | Security: JWT, OAuth2, filter chain | Sliding window: 424, 567, 76, 239, 18 | Vending machine | SQL vs NoSQL, indexing |
| 6 | 18–24 Jan | Microservices and resilience | Stack: 20, 155, 150, 739, 496, 735, 84 | LRU cache | Caching |
| 7 | 25–31 Jan | Kafka | Binary search: 704, 33, 153, 34, 74, 875, 1011 | Splitwise | Load balancing, scaling |
| 8 | 1–7 Feb | Redis | Linked list: 206, 21, 141, 142, 19, 2, 138 | Rate limiter | Queues and async processing |
| 9 | 8–14 Feb | SQL practice: joins, window functions | Trees: 226, 104, 543, 110, 100, 572, 102 | Movie ticket booking | Replication, consistency, CAP |
| 10 | 15–21 Feb | Testing: JUnit, Mockito, Testcontainers | Trees and BST: 199, 103, 98, 230, 235, 236, 105 | Elevator | Partitioning, consistent hashing |
| 11 | 22–28 Feb | Docker, CI/CD, observability | Graphs: 200, 133, 994, 207, 210, 417, 684 | Notification service | Reliability patterns; **Checkpoint A** |
 
### Phase 3: Project 1 and core designs
 
| Week | Dates | Project 1 | DSA | HLD design (Saturday) |
|---|---|---|---|---|
| 12 | 1–7 Mar | API, schema, outbox, Kafka producer and consumer | Heaps: 215, 347 (heap), 973, 23, 295 | URL shortener |
| 13 | 8–14 Mar | Retry with backoff, DLQ, idempotency | Intervals: 56, 57, 252, 253, 435 | Rate limiter |
| 14 | 15–21 Mar | Redis rate limiting, metrics, structured logs | Greedy: 55, 45, 134, 763, 621 | Notification system |
| 15 | 22–28 Mar | Load test, tuning, Docker, deploy | Backtracking: 78, 46, 39, 22, 17, 79 | Job scheduler |
| 16 | 29 Mar – 4 Apr | README, diagram, story practice | Re-solve your 12 weakest problems | Document storage and search; **Checkpoint B** |
 
### Phase 4: GenAI fundamentals and Project 2
 
| Week | Dates | GenAI topic | DSA | Project 2 | Other |
|---|---|---|---|---|---|
| 17 | 5–11 Apr | LLM basics, tokens, prompting, structured output | DP: 70, 198, 213, 322 | Ingestion, parsing, chunking | — |
| 18 | 12–18 Apr | Embeddings, vector search | DP: 518, 300, 1143, 62 | Retrieval, hybrid search, metadata filters | — |
| 19 | 19–25 Apr | Reranking, query transformation, evaluation | DP: 139, 416, 152, 91 | Reranker and evaluation set | Start practice interviews, two a week |
| 20 | 26 Apr – 2 May | Access control, PII, prompt injection | Design: 208, 380, 981, 341, re-solve 146 | Access control, cost and latency metrics, deploy, README | — |
 
### Phase 5: agents, mocks, applications
 
| Week | Dates | GenAI topic | DSA | Design | Job search |
|---|---|---|---|---|---|
| 21 | 3–9 May | Workflows vs agents, tool calling, ReAct | Four timed mediums | News feed | Start applying: 10 applications and 5 referral requests a week |
| 22 | 10–16 May | MCP: build a server over Project 1 with human approval | Four timed mediums | Chat system | Continue |
| 23 | 17–23 May | Agent evaluation, tracing, guardrails | Four timed mediums | Enterprise RAG platform | One DSA mock and one HLD mock |
| 24 | 24–30 May | Eight behavioural stories; resume v2 | Company-tagged mediums | Two timed 90-minute machine-coding rounds | **Checkpoint C** |
 
### Phase 6: interview loops (31 May – 29 Aug)
 
Every week:
 
- **Weekdays:** one timed company-tagged medium a day. Rotate the second slot: HLD twice, LLD once, Java/Spring question bank once, GenAI or project story once.
- **Weekend:** one full mock interview. Write up every real interview within 24 hours in the error log.
- **Hard problems to add over the phase:** 76, 42, 23, 297, 124, 127, 72, 25, 460.
 
Sequence the companies so that early loops are practice:
 
| Weeks | Dates | Tier |
|---|---|---|
| 25–28 | 31 May – 27 Jun | Practice tier: mid-size product and services-plus companies |
| 29–33 | 28 Jun – 1 Aug | Target tier: bank and retail GCCs, Oracle, Flipkart |
| 31–37 | 12 Jul – 29 Aug | Stretch tier: Amazon, Microsoft, Salesforce, PayPal |
 
**Checkpoint D** falls at the end of July.
 
## 6. Checkpoints
 
Do not move to the next phase on calendar date alone. Move when the gate is met.
 
| Gate | Date | You pass when |
|---|---|---|
| A | 28 Feb | About 70 problems solved, each one twice. You solve 6 of 10 unseen mediums (arrays, strings, trees) in 30 minutes. You can answer 80% of the Java/Spring bank aloud. Eight LLD designs are coded. |
| B | 4 Apr | Project 1 is deployed with load-test numbers in the README. You can present five HLD designs in 35 minutes each. |
| C | 30 May | Project 2 is deployed with evaluation numbers. Three mocks done. Eight behavioural stories written. Resume v2 sent to 20 companies. |
| D | 31 Jul | One offer in the likely band, or three final rounds reached. |
 
If you miss gate D, the failure point tells you what to fix:
 
- **No calls:** the resume and referrals are the problem, not preparation.
- **Rejected in round 1:** DSA speed.
- **Rejected in later rounds:** design depth or how you explain your work.
 
## 7. If you fall behind
 
Slip the dates; do not skip a gate. Cut in this order:
 
1. Frontend deep-dive.
2. DP beyond the first eight problems and all backtracking (rare in GCC rounds).
3. Project 2 deployment polish.
4. The MCP layer.
 
Never cut the daily DSA slot, LLD, or the Project 1 story.
 
## 8. How to study each topic
 
1. Read the "Know" list and learn anything unfamiliar from one source.
2. Write your own answer to each question in two or three lines.
3. Say the answer aloud in under two minutes.
4. Write a ten-line code demo for anything you could not explain.
5. Mark each question green, amber or red. Revisit amber and red on days 3, 7 and 21.
 
Questions with a short cue after the dash list what a good answer must include. Questions without a cue are for you to research; that research is part of the study.
 
## 9. Files
 
- [01-java-backend.md](./01-java-backend.md): Java, Spring, JPA, SQL, microservices, Kafka, Redis, security, API gateway, frontend.
- [02-dsa.md](./02-dsa.md): patterns, problem list, self-check questions.
- [03-lld.md](./03-lld.md): SOLID, design patterns, machine-coding problems.
- [04-system-design.md](./04-system-design.md): building blocks and design problems.
- [05-genai.md](./05-genai.md): LLM basics, RAG, agents, MCP, evaluation, security.
- [06-projects.md](./06-projects.md): the two projects and the questions they will draw.
- [07-interviews-and-job-search.md](./07-interviews-and-job-search.md): behavioural stories, resume, referrals, notice period, negotiation.