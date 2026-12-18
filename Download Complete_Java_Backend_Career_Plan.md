# Aavesh Attar | Complete Java Backend Career Transformation Plan

**Private working document — 18 December 2026**

## 1. Objective and constraints
Java Backend / SDE II / Senior Software Engineer, progressing toward cloud-native distributed systems and applied AI. Current CTC ₹15.48 LPA; target ₹25–30 LPA; stretch ₹30–35+ LPA, not guaranteed. Pune first, Bengaluru and Hyderabad alternatives. Four years of experience: Infinite Computer Solutions (Nov 2022–Jan 2026), Accenture (29 Jan 2026–present). Healthcare development and financial-services API migration experience. Mechanical engineering degree and CDAC PG-DAC. Self-assessed average technical knowledge. Full 90-day non-buyable notice. Available 18–20 hours/week; plan for 16 productive hours. No fixed switching deadline. Never use confidential client data or code in personal projects.

## 2. File audit and decisions
| Source | Keep / change |
|---|---|
| new career.txt | Primary profile, compensation, notice and availability; keep private. |
| Resume.pdf | Historical experience; correct employer dates, 3+ years, certification status and unsupported metrics. |
| 00-master-plan.md | Retain phased structure; replace 12-hour assumption, ₹30–40 LPA target and week-21 application start. |
| 01-java-backend.md | Preserve Java/Spring/SQL/messaging/security question bank; add networking and practical debugging. |
| 02-dsa.md | Preserve pattern bank and error log; prioritize independent unseen problems over 190-problem quota. |
| 03-lld.md | Preserve SOLID, patterns and 90-minute machine coding; test concurrency and invalid inputs. |
| 04-system-design.md | Preserve 45-minute framework; add payment correctness, reliability and security. |
| 05-genai.md | Preserve RAG, agents, MCP, evaluation; defer advanced AI until backend readiness. |
| 06-projects.md | Retain two projects, incremental delivery, measurable tests; unify notification/event-processing scope. |
| 07-interviews-and-job-search.md | Retain STAR, referrals, negotiation; start outreach earlier and confirm notice per requisition. |
| 08-java-backend-career-switch-plan.md | Retain early SQL/testing, practical gates, early networking; replace 14-hour budget and expand research. |

## 3. Market research and targets
The previous market review was incomplete: 16 postings used for an initial skill analysis, uneven city/company coverage and no reliable 120-job dataset. Do not treat its frequency counts as representative. Sample target: GCC 35, big tech 25, Indian product/fintech 25, funded startups 20, premium MNC 15; Pune 48, Bengaluru 42, Hyderabad 30. Adjust quotas to genuine available roles. Review every four weeks. Search Naukri, LinkedIn, Indeed, Instahyre, Cutshort, Wellfound and employer portals; use Levels.fyi, AmbitionBox and Glassdoor for pay, LeetCode Discuss, GFG, Reddit and Blind for reported interview experiences. Prefer direct employer postings. Deduplicate by requisition ID or employer/title/city/description. Exclude roles outside 3–6 years from core frequency calculations; mark unknown experience separately. Separate explicit required, preferred, merely mentioned and interview-only skills. Record date, URL, role, city, mode, experience, requirements, pay, notice evidence and status. Never infer notice acceptance from employer size or interview duration.

### Employer watchlist (not verified live openings)
- GCC: Mastercard, JPMorgan Chase, Citi, Barclays, Deutsche Bank, UBS, Visa, Wells Fargo, Goldman Sachs, Fidelity, Walmart Global Tech, Target, BNY, Optum, Northern Trust.
- Global product/big tech: Amazon, Microsoft, Google, Oracle, Salesforce, Adobe, Atlassian, ServiceNow, Intuit, SAP, Uber, PayPal, Nutanix, Rubrik, Broadcom.
- Indian product/fintech: PhonePe, Flipkart, Razorpay, Swiggy, Zeta, CRED, Groww, Meesho, Paytm, Navi, Zepto, Dream11, Zerodha, Juspay, BrowserStack.
- Startups/scale-ups and SaaS: Tekion, Whatfix, Chargebee, Darwinbox, HighRadius, Postman, Icertis, Freshworks, Druva, Mindtickle. Verify current funding and company category separately.
- Engineering consultancies: EPAM, Thoughtworks, Publicis Sapient, Globant, Nagarro, Persistent, GlobalLogic, Luxoft, Capco, Synechron.

### Previously observed market evidence (December 2026; recheck status)
- [Mastercard SE II Java Full Stack React](https://mastercard.wd1.myworkdayjobs.com/en-US/CorporateCareers/job/Pune-India/Software-Engineer-II---Java-Full-Stack-React_R-293613): 3–5 years, Java 17/21, Spring, gRPC, SQL/JPA, Kafka, React, testing and AI tools.
- [Mastercard SE II Java Full Stack and AI](https://mastercard.wd1.myworkdayjobs.com/CorporateCareers/job/Pune-India/Software-Engineer-II---Java-Full-stack-and-AI--with-Python-_R-294262): 3–6 years, Java, REST, SQL, cloud, React/Angular and AI exposure.
- [Citi Java Spring Boot](https://jobs.citi.com/job/pune/java-spring-boot-developer/287/104586891856): Pune hybrid, posted Dec 14, 2026, AI-assisted engineering, microservices and modernization.
- [JPMC SE III](https://jpmc.fa.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1001/job/210802486): Bengaluru, Nov 9, 2026; Java, Kafka, idempotency, retries, observability and AI tooling; experience eligibility unconfirmed.
- [Walmart SE III full stack](https://in.linkedin.com/jobs/view/software-engineer-iii-java-full-stack-at-walmart-global-tech-india-4475819316): Bengaluru, 2.5–6 years; Java/Spring/Kafka/React.
- [Amazon SDE listings](https://www.amazon.jobs/en/search?base_query=SDE&loc_query=India&country=IND): SDE II Hyderabad job 10595238, Nov 3, 2026; 3+ years development and 2+ years design. Verify status.
- [JPMC 601 salary](https://www.levels.fyi/companies/jpmorgan-chase/salaries/software-engineer/levels/associate/locations/india): previously reported ₹27.7L total, ₹24.6L base; self-reported aggregate, not guaranteed. [Pune SWE pay](https://www.levels.fyi/t/software-engineer/locations/pune-ind): previously reported ₹20.9L median total across mixed levels. No reliable category-by-city fixed-pay bands established.

## 4. Diagnostic (first week; 365 minutes)
Complete without AI. Score each 0 cannot explain, 1 recognize, 2 assisted, 3 independent, 4 trade-offs and production implications. Java 30m (HashMap, immutable class, mutable key); concurrency 30m (race and fixes); Spring 45m (validated endpoint); JPA 30m (rollback/N+1); SQL 40m (joins/window/index); DSA 45m (Two Sum and unseen medium); LLD 45m (notification scheduler); HLD 45m (webhook service); debugging 30m (slow API); communication 30m (healthcare feature and migration). Total 6h 5m. Record actual scores, not inferred ability. Use diagnostic in place of corresponding week-one study blocks; carry unfinished items into week two rather than exceeding budget.

## 5. Weekly operating system
16 hours: DSA 4h, Java/Spring/database 4h, design 2h, project 3h, assessment/revision 2h, search/networking 1h. Daily default: Mon–Thu 45m DSA + 75m technical; Fri 30m DSA + 60m technical + 30m outreach; Sat 3h build + 1h design; Sun 30m coding review + 60m assessment + 30m outreach. Integrate remaining design/revision into weekday technical slots. Adapt Saturday to designated mocks. Optional 2–4h for spillover or rest. Busy-week fallback: 2h DSA, 2h backend, 2h project, 1h revision, 1h outreach. Do not add extra tasks without removing equivalent time. Every coding problem: clarify, brute force, optimized approach, implement, dry-run, complexity; log misses and reattempt after 3/7/21 days. Use AI only after independent attempt; test and explain suggestions. Every Sunday review actual hours, weak topics and next gate.

## 6. Curriculum depth
I = implement independently; E = explain confidently; A = awareness; D = defer. I: OOP, collections, streams, exceptions, records, concurrency, executors, CompletableFuture, virtual threads, Java 8/17/21, Spring IoC/MVC/REST/validation/JPA/transactions/security/Actuator/batch, JWT/OAuth integration, SQL joins/CTEs/windows/indexes/locking, migrations, PostgreSQL, Kafka, outbox, idempotency, bounded retries, DLQ, Redis, Docker, Git, CI, JUnit/Mockito/Testcontainers, debugging and load testing. E: generics, JMM, JVM/GC, Java 25 changes, DNS/TCP/TLS, Spring AOP/auto-configuration, WebFlux, gRPC/protobuf, MVCC, replication/sharding, CAP, saga, service discovery, CQRS, SLO/SLI, Kubernetes and primary cloud architecture, IAM/EC2/S3/RDS/SQS/SNS, Terraform basics, Azure equivalents. A: Cassandra, consensus internals, advanced cloud services. D: deep multi-cloud, advanced React, training models from scratch, multi-agent orchestration. Applied AI: implement structured outputs, embeddings, RAG, permission filtering, evaluation and prompt-injection tests in phase 5; explain MCP and agents; optional MCP implementation. Keep React fundamentals warm for backend-heavy full stack roles.

## 7. Day-wise plan: first 12 weeks
Each row is a task and a completion test; apply the daily time blocks above. LC = LeetCode problem number; use title if numbering differs. Do not confuse exposure with mastery. All dates relative to actual start; if starting today, use the partial weekend for setup and begin the first full week next Monday.

### Week 1: Core Java and baseline
| Day | Budget | Task | Done when |
|---|---|---|---|
| Mon | 2h | OOP and complexity; LC 1 Two Sum | Explain four OOP principles in code |
| Tue | 2h | String immutability/equality; LC 217 | Demonstrate equals/hashCode |
| Wed | 2h | HashMap internals; LC 242 | Explain collision handling and resizing |
| Thu | 2h | Generics/exceptions; LC 49 | Implement generic repository |
| Fri | 2h | Streams/collectors; LC 387 | Complete five stream drills |
| Sat | 4h | Java diagnostic and collections | Test immutable class and mutable-key bug |
| Sun | 2h | Revision and resume corrections | Record gaps and draft headline |

### Week 2: Concurrency and JVM
| Day | Budget | Task | Done when |
|---|---|---|---|
| Mon | 2h | Threads/synchronization; LC 121 | Reproduce race |
| Tue | 2h | Atomics/volatile; LC 238 | Explain visibility vs atomicity |
| Wed | 2h | ExecutorService; LC 53 | Implement bounded pool |
| Thu | 2h | CompletableFuture; LC 560 | Combine async operations |
| Fri | 2h | JVM/GC; LC 128 | Explain heap, stack and leaks |
| Sat | 4h | Thread dumps, deadlocks, virtual threads | Diagnose simulated deadlock |
| Sun | 2h | Java mock and revision | Explain ten concepts without notes |

### Week 3: Spring Boot and REST
| Day | Budget | Task | Done when |
|---|---|---|---|
| Mon | 2h | IoC/injection; LC 125 | Explain constructor injection |
| Tue | 2h | Beans/scopes; LC 167 | Demonstrate lifecycle |
| Wed | 2h | Auto-configuration; LC 11 | Explain conditional configuration |
| Thu | 2h | REST validation; LC 15 | Implement validated endpoint |
| Fri | 2h | Errors/contracts; LC 80 | Standard error responses |
| Sat | 4h | Project REST API and PostgreSQL | Create and retrieve event |
| Sun | 2h | Spring mock and outreach | Demo API independently |

### Week 4: SQL and JPA
| Day | Budget | Task | Done when |
|---|---|---|---|
| Mon | 2h | SQL joins; LC 3 | Five join queries |
| Tue | 2h | CTEs/windows; LC 424 | Top-N-per-group query |
| Wed | 2h | Indexes/plans; LC 567 | Compare execution plans |
| Thu | 2h | JPA lifecycle; LC 76 | Demonstrate persistence |
| Fri | 2h | Transactions/isolation/N+1 | Reproduce and fix issue |
| Sat | 4h | Transactional API and integration tests | Verify rollback and duplicate handling |
| Sun | 2h | SQL/Java assessment | Decide application readiness |

### Week 5: Security and testing
| Day | Budget | Task | Done when |
|---|---|---|---|
| Mon | 2h | Authn/authz; LC 20 | Explain security boundary |
| Tue | 2h | JWT/OAuth2; LC 155 | Validate token |
| Wed | 2h | Spring Security; LC 150 | Secure endpoint |
| Thu | 2h | JUnit/Mockito; LC 739 | Write unit tests |
| Fri | 2h | Testcontainers; LC 496 | Test PostgreSQL |
| Sat | 4h | Secure project and automate tests | Unauthorized requests fail |
| Sun | 2h | Security revision/applications | Apply if gate passes |

### Week 6: Microservices and resilience
| Day | Budget | Task | Done when |
|---|---|---|---|
| Mon | 2h | Service boundaries; LC 704 | Explain when not to split |
| Tue | 2h | REST vs messaging; LC 33 | Compare patterns |
| Wed | 2h | Retries/timeouts; LC 153 | Bound retries |
| Thu | 2h | Circuit breaker/bulkhead; LC 34 | Demonstrate graceful failure |
| Fri | 2h | Tracing; LC 875 | Trace correlation IDs |
| Sat | 4h | Parking lot LLD and failure scenarios | Runnable code and tests |
| Sun | 2h | Backend mock/market review | Record weaknesses |

### Week 7: Kafka
| Day | Budget | Task | Done when |
|---|---|---|---|
| Mon | 2h | Topics/partitions; LC 206 | Explain ordering |
| Tue | 2h | Producer/acks; LC 21 | Publish message |
| Wed | 2h | Consumer/offsets; LC 141 | Consume and commit |
| Thu | 2h | Groups/rebalancing; LC 142 | Explain assignment |
| Fri | 2h | Idempotency/DLQ; LC 19 | Test duplicate messages |
| Sat | 4h | Kafka and transactional outbox | Demo database-to-consumer delivery |
| Sun | 2h | Kafka mock/revision | Explain recovery |

### Week 8: Redis and design
| Day | Budget | Task | Done when |
|---|---|---|---|
| Mon | 2h | Cache-aside; LC 226 | Implement cached endpoint |
| Tue | 2h | TTL/eviction; LC 104 | Explain invalidation |
| Wed | 2h | Rate limiting; LC 543 | Implement basic limiter |
| Thu | 2h | Distributed locks; LC 110 | Explain failure modes |
| Fri | 2h | Estimation; LC 102 | Calculate RPS/storage |
| Sat | 4h | Rate limiter HLD and LRU LLD | Present both designs |
| Sun | 2h | Eight-week assessment | Review applications |

### Week 9: LLD and machine coding
| Day | Budget | Task | Done when |
|---|---|---|---|
| Mon | 2h | SOLID; LC 199 | Refactor coupled code |
| Tue | 2h | Strategy/factory; LC 103 | Implement interchangeable behavior |
| Wed | 2h | Observer/state; LC 98 | Model workflow |
| Thu | 2h | Builder/adapter/proxy; LC 230 | Implement relevant patterns |
| Fri | 2h | Thread-safe design; LC 236 | Protect shared state |
| Sat | 4h | 90-minute notification machine coding | Runnable solution |
| Sun | 2h | Documentation/revision | Explain choices |

### Week 10: Reliability and delivery
| Day | Budget | Task | Done when |
|---|---|---|---|
| Mon | 2h | Dockerfiles; LC 200 | Build image |
| Tue | 2h | Compose; LC 133 | Run dependencies |
| Wed | 2h | Kubernetes; LC 994 | Explain discovery |
| Thu | 2h | CI/CD; LC 207 | Automate tests |
| Fri | 2h | Health checks/rollback; LC 210 | Demo readiness |
| Sat | 4h | GitHub Actions/deployment/load testing | Reproducible build |
| Sun | 2h | Troubleshooting mock | Explain failure/recovery |

### Week 11: HLD and distributed systems
| Day | Budget | Task | Done when |
|---|---|---|---|
| Mon | 2h | CAP; LC 215 | Explain consistency |
| Tue | 2h | Replication; LC 347 | Explain lag |
| Wed | 2h | Sharding; LC 973 | Choose partition key |
| Thu | 2h | Load balancing; LC 23 | Compare scaling |
| Fri | 2h | SLOs/performance; LC 295 | Define reliability targets |
| Sat | 4h | Payment processing HLD | Requirements/API/data/design |
| Sun | 2h | Timed mock/company research | Identify gaps |

### Week 12: Readiness and portfolio
| Day | Budget | Task | Done when |
|---|---|---|---|
| Mon | 2h | Intervals; LC 56/57 | Timed problems |
| Tue | 2h | Java/Spring question bank review | Explain weak topics |
| Wed | 2h | SQL/transaction assessment | Unseen scenarios |
| Thu | 2h | Ticket booking LLD | Model locks and contention |
| Fri | 2h | Resume/STAR stories | Four credible achievements |
| Sat | 4h | Full mock: DSA/backend/project/HLD | Assess Gate C |
| Sun | 2h | Market refresh and adjustment | Select next applications |

## 8. Weeks 13–32 (16h/week)
| Week | Focus | Deliverable |
|---|---|---|
| 13 | Kafka failure scenarios and concurrency | Duplicate-safe event processing |
| 14 | AWS deployment and monitoring | Running service and architecture document |
| 15 | Performance testing | Measured latency and throughput |
| 16 | Portfolio review and GCC mocks | Project 1 recruiter-ready |
| 17 | LLM basics and Spring AI | Structured model API |
| 18 | Ingestion and embeddings | Searchable documents |
| 19 | RAG and hybrid search | Cited answers |
| 20 | AI security, evaluation and cost | Measured Project 2 prototype |
| 21 | Advanced graphs | Timed unseen graph exercises |
| 22 | Dynamic programming | Core DP patterns |
| 23 | Advanced machine coding | Scheduler and booking simulations |
| 24 | Distributed design | Payment and notification designs |
| 25 | Employer-specific DSA | Target-company mock |
| 26 | Java/Spring deep dives | Technical question revision |
| 27 | Code review/debugging | Blind review assessment |
| 28 | Product-company design | Full design mock |
| 29 | Interview feedback | Targeted revision |
| 30 | Behavioral and managerial interviews | Eight credible STAR stories |
| 31 | Negotiation and active interviews | Offer comparison tracker |
| 32 | Final readiness review | Revised application strategy |

## 9. Readiness gates and applications
- Week 1: networking, resume corrections and diagnostic; ask recruiters about 90-day eligibility.
- Gate A (week 4): updated resume, explain transaction and SQL plan, one unseen timed coding exercise with tests, two ownership stories. Begin closely matched applications when ready.
- Gate B (week 8): backend mock, runnable project module, Java/Spring/SQL depth and timed DSA. Broaden GCC/MNC applications.
- Gate C (weeks 12–16): tested project, Kafka and failure handling, 90-minute machine coding and 45-minute HLD. Pursue product roles.
- Gate D (weeks 20–24): solve two of three unseen mediums within 35m each, complete design mock, explain work without notes. Schedule stretch loops if ready.
- Gate E (weeks 28–32): interview conversion and negotiation; do not postpone suitable offers just to finish syllabus. If gate fails, revise weakest competency and retest.
- Weekly target when ready: 5–8 matched applications, 2–3 personalized referrals, two recruiter conversations; adjust based on conversion. Track company, role, job ID, source, date, city, level, skills, notice, fixed/TC, stage and next action.
- Full 90-day notice begins after resignation, not when preparation begins. Verify written offer and joining date; no assumption of buyout or early release.

## 10. Portfolio projects
### Project 1: Reliable payment event processing platform
Synthetic events only, not actual payment processing. Java 21, Spring Boot, PostgreSQL, Kafka, Redis, Spring Security, Docker Compose, Testcontainers, OpenTelemetry/Micrometer, Prometheus/Grafana, GitHub Actions. Incremental: POST and GET events, validation, authorization, unique idempotency key, transactional outbox, publisher/consumer, duplicate-safe processing, bounded retry and DLQ, correlation IDs, metrics, load testing and runbook. Test concurrent duplicate requests, consumer crash before offset commit, broker outage, database failure, cache failure. Measure events/sec, p50/p95/p99 latency, lag, duplicate effects and observed loss under specific test conditions; do not claim guaranteed exactly-once. README: problem, architecture, one-command run, API docs, ADRs, tests, results, limitations. Deploy to affordable environment if feasible; local reproducible demo acceptable until then. Budget 45–60h spread across phases; trim optional scope before exceeding budget.

### Project 2: Secure knowledge assistant
Java/Spring AI or LangChain4j, PostgreSQL/pgvector, model API, Docker and Spring Security. Upload, extraction, metadata/chunking, embedding, vector and keyword search, rank fusion, citations, permission filtering inside retrieval query, abstention, prompt-injection tests, evaluation dataset (~50 questions), latency/token/cost logs, fallback. Compare vector-only vs hybrid vs reranking on recall@5/MRR and answer faithfulness. Test cross-user access. Optional MCP: read status/list DLQ and explicitly approved replay tool; audit writes and ensure idempotency. Budget 25–40h, defer polish and agents if interviews take priority. Both projects must be original with synthetic data; no employer resources or secrets. Prepare 2/5/10-minute demos and 30-minute technical deep dives.

## 11. Interview preparation and question banks
Reported experiences (not guaranteed repeats): [JPMC interview synthesis](https://parlel.com/guides/jpmorgan-interview-experience): substring without repeats, circular-array problem, Spring Boot PR review, rate limiter, parking lot, conflict/ownership. [Flipkart SDE II report Feb 18 2026](https://leetcode.com/discuss/post/7591327/): distributed scheduler machine coding, graph/DP assessment, airline ticket design, concurrency and priority-queue follow-ups. [JPMC candidate reports](https://interviewexperiences.in/company/jp-morgan-chase/sde-2). More company-specific reports needed; do not invent questions.

### Practice bank (original practice, not attributed to employers)
- Java: HashMap internals; mutable keys; equals/hashCode; generics/PECS; streams; ConcurrentHashMap; volatile vs atomic; deadlocks; thread pool saturation; CompletableFuture; GC and memory leaks; virtual threads.
- Spring: dependency injection, lifecycle, scopes, auto-config, AOP self-invocation, MVC request path, error advice, transaction propagation/isolation, rollback, JPA N+1, locking, connection pool and migrations.
- SQL: nth salary, top three per department, duplicates, latest event per account, joins, windows, execution plans, composite indexes, MVCC, deadlocks.
- APIs: idempotency, pagination, versioning, OAuth/OIDC/JWT, mTLS, quota versus spike arrest, routing, cutover and rollback, 502/504 diagnosis.
- Kafka/Redis: partitions, offsets, rebalancing, delivery guarantees, lag, DLQ, retry storms, cache-aside, stampede, TTL and distributed locks.
- Production: p99 spike, OOM, duplicate events, slow database, exhausted pools, failed readiness, slow downstream, tenant isolation; answer what to check, hypothesis, evidence, mitigation and prevention.
- LLD: parking lot, vending machine, LRU, Splitwise, rate limiter, booking, elevator, notifications, job scheduler, pub-sub. 90m protocol: 10 requirements, 10 entities/interfaces, 45 implementation, 15 tests, 10 cleanup. SOLID, Strategy, Factory, Builder, Observer, State, Adapter, Decorator, Proxy, Command, Template Method, Chain of Responsibility, Singleton.
- HLD: URL shortener, rate limiter, webhook/event platform, notification service, scheduler, document storage, feed, chat, payment ledger and gateway. 45m: 5 requirements, 5 estimates, 5 API/data, 10 architecture, 15 deep dive, 5 failure/monitoring.
- AI: tokens/context, structured outputs, tool calling, embeddings, chunking, hybrid search, reranking, citation/abstention, permission filters, evaluation, cost, latency, injection, human approval and MCP.
- DSA expansion after core weeks: greedy LC 55/45/134/763/621; backtracking 78/46/39/22/17/79; DP 70/198/213/322/518/300/1143/62/139/416/152/91; graphs 417/684/127/743; design 146/208/380/981. Aim for pattern mastery (~150 selected problems as a flexible target), not counts. Re-solve misses on days 3/7/21.

### Learning resources
- [Dev.java](https://dev.java/learn/)
- [Spring Boot](https://docs.spring.io/spring-boot/reference/) and [Spring transactions](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [Kafka design](https://kafka.apache.org/42/design/design/)
- [Testcontainers PostgreSQL](https://java.testcontainers.org/modules/databases/postgres/)
- [OpenTelemetry](https://opentelemetry.io/docs/concepts/signals/)
- [Spring AI](https://docs.spring.io/spring-ai/reference/)
- [Amazon SDE II prep](https://www.amazon.jobs/content/en/how-we-hire/sde-ii-interview-prep)
- [Microsoft technical interviews](https://careers.microsoft.com/v2/global/en/hiring-tips/technical-interviewing.html)
- [Atlassian engineering interviews](https://www.atlassian.com/company/careers/resources/interviewing/engineering)
- [Flipkart interview resources](https://www.flipkartcareers.com/interview-resource)

## 12. Recruiter-ready branding
Headline: Java Backend Engineer | 4 Years | Spring Boot, Microservices, REST APIs, SQL | Apigee, Cloud Migration & API Reliability.

LinkedIn About: Java software engineer with approximately four years of experience across healthcare and financial services, specializing in backend development, enterprise APIs and application integration. My experience includes Java, Spring Boot, REST APIs, microservices, JPA/Hibernate, relational databases and batch workflows. In my current role I contribute to API gateway management, cloud migration, release validation, testing and monitoring. I am strengthening my expertise in distributed systems, cloud-native engineering, event-driven architecture and AI-assisted development. My goal is to build secure, scalable services and take increasing ownership of software design, development and production operations.

Naukri headline: Java Backend Developer | 4 Years | Spring Boot | Microservices | REST API | SQL | Apigee | AWS/Azure | Docker | Jenkins.

### ATS resume draft (verify every claim before publishing)
**Aavesh Rauf Attar — Java Backend Engineer** | Pune | [personal contact links]

Summary: Java software engineer with approximately four years of experience developing and supporting enterprise applications across healthcare and financial services. Experienced in Spring Boot, REST, JPA/Hibernate, SQL, API gateway configuration, cloud migration and production-release validation.

Skills: Java, SQL, JavaScript; Spring Boot/MVC, microservices, REST, JPA/Hibernate; Oracle/MySQL; Apigee; AWS/Azure exposure, Docker, Kubernetes, Jenkins, Git/Bitbucket; Postman/Splunk; JUnit/Mockito only if verified; GitHub Copilot/MCP exposure.

**Accenture | Custom Software Engineering Sr Analyst | Jan 2026–present | Pune**
- Contributed to enterprise API proxy and target-configuration migration from AWS to Azure using Apigee.
- Supported production API releases, routing changes and post-deployment consumer validation.
- Analyzed pre/post-release behavior with Splunk and Postman collections.
- Worked with Jenkins deployment workflows, release documentation, testing evidence and cross-functional coordination.
- Used approved AI-assisted development workflows for engineering tasks (verify scope).

**Infinite Computer Solutions | Software Engineer | Nov 2022–Jan 2026 | Bengaluru**
- Developed and maintained Spring Boot modules, REST APIs and backend functionality for enterprise healthcare applications.
- Worked with JPA/Hibernate, Oracle SQL and PL/SQL batch workflows.
- Contributed to enhancements, defect resolution and database performance improvements.
- Supported full-stack functionality with React and Java services.
- Promoted from Associate Software Engineer in July 2025.

Education: CDAC PG-DAC 2022; Bachelor of Mechanical Engineering, SPPU 2020. Add certifications only when verified, projects only when runnable. Replace placeholders with shareable facts; distinguish personal contribution from team results. No unsupported percentages or client names.

### Communication templates
Introduction: I am a Java software engineer with around four years of experience across healthcare and financial services. My earlier work involved Spring Boot services, REST APIs and database/batch workflows. At Accenture I contribute to API migration and production validation. I am now targeting a backend role with greater hands-on development and service ownership.

Why switch: My current experience has given me valuable exposure to API management and production migration. I want my next role to focus more deeply on Java backend development, distributed systems and end-to-end ownership. Keep the answer truthful and avoid criticizing the employer.

Referral: Hi [name], I am a Java backend developer with around four years of experience in Spring Boot, enterprise APIs and production migration. I am interested in [role/job ID] at [company]. Would you be comfortable referring me? I can share my resume and relevant project links.

Notice script: My contractual notice period is 90 days and buyout is not available. Is this requisition open to that joining timeline? If so, could you share the role level, work arrangement and fixed and total compensation bands?

STAR bank: healthcare feature, SQL/batch issue, migration cutover, production issue, failed release or setback, trade-off, disagreement, learning/mentoring. State situation/task, personal actions, verified result, lesson. Prepare 90-second introduction and 2-minute stories. Ask interviewer about coding allocation, service ownership, on-call, team roadmap and first 90 days.

## 13. Compensation and offer strategy
Current ₹15.48L; ₹25L = 61.5% hike, ₹28L = 80.9%, ₹30L = 93.8%, ₹35L = 126.1%. Targets only. Compare annual fixed cash, realistic bonus, annualized vested equity, joining bonus and clawbacks, employer contributions, relocation and work arrangement. Example: A ₹26L fixed + ₹2L bonus = ₹28L recurring. B ₹21L fixed + ₹3L bonus + ₹4L equity + ₹2L joining = ₹30L first year, ₹28L recurring. A has ₹5L more fixed. Equity/bonus not guaranteed. Ask level and range early; negotiate a written offer using evidence, never fictitious competing offers. Do not resign without satisfactory written terms and joining date; honor employment obligations, disclose notice truthfully and keep interviewing only where compatible with commitments.

## 14. Contingencies and long-term growth
No screens: check recency, eligibility, ATS wording, referrals, notice. DSA rejection: timed unseen practice and error log. Backend rejection: implement failed concept. Design rejection: clarify requirements, estimate, explain failures/trade-offs. Project rejection: simplify and strengthen ownership explanation. Notice rejection: target confirmed flexible requisitions. Busy week: 8h fallback. AI scope creep: remove MCP/agents and polish. No offer after six months: review application funnel and role targeting. Reassess market every four weeks and learning direction quarterly.

Long term: next role backend SDE II; 1–3 years deepen service ownership; 3–5 years distributed systems/platform specialization; 5–10 years potential staff/principal/architect trajectory, not guaranteed. Durable skills: business problem formulation, data modeling, correctness, security, debugging, architecture, reliability, communication and verifying AI-generated work.

## 15. Start checklist and tracker templates
- [ ] Run diagnostic independently and record results.
- [ ] Correct resume, certification and employer dates; verify whether private files were ever published in GitHub history.
- [ ] Create employer tracker and start recruiter conversations.
- [ ] Initialize original Spring Boot/PostgreSQL project with automated tests.
- [ ] Begin week 1 and review every Sunday.

Daily log: Date | Planned task | Minutes planned/actual | Outcome | Evidence link | Gap | Revisit 3/7/21 days.
Job log: Company | Requisition | URL | Posting date | City | Experience | Required | Preferred | Notice confirmation | Fixed/TC | Stage | Next step.
Interview log: Company | Level | Round | Date | Question | Follow-up | What failed | Correction | Retest date.
Monthly review: completed hours, unseen coding results, project test evidence, recruiter response, screen-to-interview and interview-to-offer conversion, market changes and next priorities.

**Evidence limitation:** This document consolidates the previous roadmap and critique; it is not a completed 120-job study or a newly verified live vacancy list. Use the research protocol before drawing market-wide conclusions. Salary and readiness dates remain provisional.
