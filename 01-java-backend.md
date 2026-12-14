# Java and backend: topics and questions
 
Used in Phase 1 (weeks 1–3) and as the weekday backend track through Phase 2. Back to the [master plan](./00-master-plan.md).
 
A cue after a dash lists what a good answer must include.
 
## 1. Core Java and OOP (week 1)
 
**Know:** the four OOP pillars, abstract class vs interface, overloading vs overriding, immutability, the String pool, `equals`/`hashCode` contract, checked vs unchecked exceptions, try-with-resources, generics and type erasure, wildcards, pass-by-value, `static` and `final`, enums, `Comparable` vs `Comparator`.
 
1. Why is `String` immutable, and what does that buy you? — security, cached hash, pool sharing, thread safety.
2. What breaks if you override `equals` but not `hashCode` and use the object as a `HashMap` key? — equal objects land in different buckets; lookups miss; `HashSet` holds duplicates.
3. How do you make a class immutable? — final class, private final fields, no setters, defensive copies in the constructor and getters.
4. Abstract class or interface: when do you choose each?
5. How would you design the exception hierarchy for a REST service?
6. What is type erasure, and name one limitation it causes? — no `new T()`, no `instanceof List<String>`.
7. Explain "producer extends, consumer super" with an example.
8. Is Java pass-by-value or pass-by-reference? Prove it with code.
9. `final`, `finally` and `finalize`: what does each do?
10. Sort a list of employees by salary descending, then name ascending.
11. Shallow copy vs deep copy. Why is `clone()` discouraged?
12. Why can a non-static inner class cause a memory leak?
13. `==` vs `equals` for `String` and for `Integer` values of 127 and 128.
 
## 2. Collections and streams (week 1)
 
**Know:** `ArrayList`, `LinkedList`, `HashMap`, `LinkedHashMap`, `TreeMap`, `HashSet`, `ArrayDeque`, `PriorityQueue`, `ConcurrentHashMap`, `CopyOnWriteArrayList`, iterators, the Stream API and collectors.
 
1. Walk through `map.put(k, v)` in a `HashMap`. — hash is spread, index is `(n-1) & hash`; empty bucket inserts; otherwise compare hash then `equals`; a chain of 8 becomes a tree once the table has 64 buckets; the table doubles when size exceeds capacity × 0.75.
2. Why is the capacity always a power of two?
3. `HashMap` vs `LinkedHashMap` vs `TreeMap`: ordering and complexity.
4. `Hashtable` vs `Collections.synchronizedMap` vs `ConcurrentHashMap`.
5. How does `ConcurrentHashMap` stay thread-safe in Java 8+? Why does it reject null keys and values? — CAS on empty bins, lock on the bin head; null would be ambiguous between "absent" and "mapped to null".
6. `ArrayList` vs `LinkedList`: why does `ArrayList` usually win even for inserts?
7. Fail-fast vs weakly consistent iterators. How do you remove elements while iterating?
8. Build an LRU cache with `LinkedHashMap`. — access order `true`, override `removeEldestEntry`.
9. How does `HashSet` work internally?
10. What is the internal structure of `PriorityQueue`, and the cost of `offer`, `poll` and `peek`?
11. What happens if a key's fields change after insertion?
12. `map` vs `flatMap`. Intermediate vs terminal operations. When do parallel streams hurt?
 
**Stream coding drills** (asked often in GCC rounds). Write each without an IDE:
 
- Frequency of each character in a string.
- Second-highest number in a list.
- Duplicates in a list.
- Highest-paid employee per department.
- Partition numbers into even and odd.
- First non-repeated character.
- Sort a map by value.
 
## 3. Concurrency (week 2)
 
**Know:** thread lifecycle, `synchronized`, `volatile`, atomics, `ReentrantLock`, `ReadWriteLock`, `ExecutorService`, `ThreadPoolExecutor`, `CompletableFuture`, `ThreadLocal`, `CountDownLatch`, `Semaphore`, `BlockingQueue`, the Java Memory Model, virtual threads.
 
1. Process vs thread. List the thread states.
2. `volatile` vs `synchronized` vs `AtomicInteger`: when is `volatile` enough? — visibility only; fine for a flag with one writer; not for `count++`.
3. Show a race condition on `count++` and three ways to fix it.
4. Deadlock: what are the four conditions, how do you detect one, how do you prevent one? — mutual exclusion, hold and wait, no pre-emption, circular wait; thread dump; consistent lock order or `tryLock` with a timeout.
5. `synchronized` vs `ReentrantLock`: what does the lock add?
6. In what order does `ThreadPoolExecutor` use core threads, the queue, extra threads and rejection? — core threads, then the queue, then threads up to the maximum, then the rejection handler.
7. Why can `newFixedThreadPool` and `newCachedThreadPool` be dangerous in production? — unbounded queue; unbounded threads.
8. How do you size a pool for CPU-bound work and for IO-bound work?
9. `thenApply` vs `thenCompose` vs `thenCombine`. Which pool runs async stages by default? How do you handle exceptions?
10. What is `ThreadLocal` for, and why can it leak in a thread pool?
11. `CountDownLatch` vs `CyclicBarrier` vs `Semaphore`.
12. Write producer–consumer with `wait`/`notify`. Why must `wait` sit inside a `while` loop?
13. Why does double-checked locking need `volatile`?
14. What problem do virtual threads solve? When do they not help? Why do you not pool them?
15. Print odd and even numbers alternately from two threads.
 
## 4. JVM and memory (week 2)
 
**Know:** heap, stack, metaspace, generational collection, G1 and ZGC, class loading, JIT, reference types, heap and thread dumps, key flags.
 
1. What lives on the heap, the stack and in metaspace?
2. Why is the heap split into young and old generations?
3. What is G1's basic approach? When would you consider ZGC?
4. A service throws `OutOfMemoryError` in production. What do you do? — heap dump on OOM, open it in a memory analyser, find the dominator, trace the growing collection.
5. Name five common causes of memory leaks in a Java service. — static collections, unbounded caches, unclosed resources, `ThreadLocal` in pools, listeners never removed.
6. A pod runs at high CPU. Walk through the diagnosis.
7. `ClassNotFoundException` vs `NoClassDefFoundError`.
8. `StackOverflowError` vs `OutOfMemoryError`.
9. Why does JIT warm-up matter for latency after a deploy?
10. Strong, soft, weak and phantom references. Where is `WeakHashMap` useful?
11. How do you set heap size in a container?
 
## 5. Modern Java, 8 to 21 (week 2)
 
**Know:** lambdas, functional interfaces, `Optional`, `java.time`, `var`, records, sealed classes, pattern matching, switch expressions, text blocks, virtual threads.
 
1. Good and bad uses of `Optional`.
2. What does a record generate, and what can it not do?
3. What problem do sealed classes solve together with pattern-matching `switch`?
4. `Function`, `Supplier`, `Consumer`, `Predicate`: give a use for each.
5. Which features since Java 8 would you use in a service today, and why?
 
## 6. Spring core and Spring Boot (week 3)
 
**Know:** IoC container, bean lifecycle and scopes, injection styles, `@Configuration`, AOP proxies, auto-configuration, starters, profiles, externalised configuration, Actuator.
 
1. Why prefer constructor injection? — immutability, testability, fails fast on missing or circular dependencies.
2. Describe the bean lifecycle. — instantiate, inject, aware callbacks, post-processors, `@PostConstruct`, proxy creation, ready, `@PreDestroy`.
3. Name the bean scopes. What happens when a prototype bean is injected into a singleton, and how do you fix it?
4. `@Component` vs `@Bean`.
5. Two beans of the same type exist. How does `@Autowired` choose?
6. What happens with a circular dependency under constructor injection? How do you fix it?
7. How does auto-configuration work? — candidates are listed in the auto-configuration imports file; `@ConditionalOnClass`, `@ConditionalOnMissingBean` and `@ConditionalOnProperty` decide; the conditions report shows what matched.
8. What is a starter?
9. `@Value` vs `@ConfigurationProperties`. What is the configuration precedence order?
10. JDK dynamic proxy vs CGLIB. What can Spring AOP not intercept? — private and final methods, calls from within the same object.
11. Which Actuator endpoints matter in production, and how do you secure them?
12. Which three annotations does `@SpringBootApplication` combine?
13. Are singleton beans thread-safe?
 
## 7. Spring MVC and REST (weeks 3–4)
 
**Know:** `DispatcherServlet`, filters and interceptors, message converters, validation, `@RestControllerAdvice`, HTTP semantics, pagination, versioning, HTTP clients.
 
1. Trace a request from the socket to the controller and back. — filter chain, `DispatcherServlet`, handler mapping, interceptors, controller, message converter.
2. Filter vs interceptor vs AOP advice: where do authentication, logging and timing belong?
3. `@RequestParam` vs `@PathVariable` vs `@RequestBody`.
4. How do you standardise error responses across a service?
5. How do you write a custom validator?
6. Which HTTP methods are idempotent? How do you make `POST` idempotent? — client-supplied idempotency key stored with the response.
7. When do you return 201, 202, 204, 400, 401, 403, 404, 409, 422, 429, 502, 503 and 504?
8. Offset vs cursor pagination: trade-offs.
9. How do you version an API without breaking consumers?
10. `RestTemplate` vs `WebClient` vs `RestClient`. Which timeouts must you set?
11. When is WebFlux worth it over MVC?
12. How do you expose an operation that takes five minutes?
13. How do you accept a 2 GB file upload?
 
## 8. Transactions and JPA (week 3)
 
**Know:** `@Transactional`, propagation, isolation, entity states, persistence context, dirty checking, fetch strategies, locking, cascades, batching, connection pooling, migrations.
 
1. What does `@Transactional` do under the hood?
2. Give three reasons `@Transactional` silently does nothing. — self-invocation, non-public method, checked or swallowed exception.
3. `REQUIRED` vs `REQUIRES_NEW` vs `NESTED`. Which would you use for audit logging?
4. Name the isolation levels and the anomaly each one prevents. What are the defaults in PostgreSQL and MySQL?
5. Name the entity states and what moves an entity between them.
6. What is dirty checking? `save` vs `saveAndFlush`.
7. The N+1 problem: reproduce it, detect it, fix it. — SQL logs; join fetch, `@EntityGraph`, batch size, or a DTO projection.
8. What are the default fetch types? What causes `LazyInitializationException`? Why turn open-in-view off?
9. Optimistic vs pessimistic locking. How does `@Version` work, and what do you do on a conflict?
10. First-level vs second-level cache.
11. What is the owning side of a relationship? What does `orphanRemoval` do?
12. Insert 100,000 rows efficiently. — JDBC batching, flush and clear periodically; identity key generation disables batching.
13. What goes wrong when you paginate a join-fetched collection?
14. How do you size a connection pool? What does exhaustion look like?
15. How do you change a schema with zero downtime? — expand, migrate, contract.
 
## 9. SQL and databases (week 9)
 
**Know:** joins, grouping, window functions, CTEs, index types, query plans, ACID, MVCC, locking, normalisation, replication, partitioning.
 
Write these queries by hand:
 
- Nth-highest salary.
- Top three earners per department.
- Employees who earn more than their manager.
- Departments with no employees.
- Delete duplicate rows, keeping one.
- Running total by date.
- Customers who ordered in every month of a year.
 
Questions:
 
1. `WHERE` vs `HAVING`. `UNION` vs `UNION ALL`.
2. How does a B-tree index work?
3. What is the leftmost-prefix rule for a composite index? What is a covering index?
4. Give three reasons the optimiser ignores an index. — function on the column, low selectivity, leading wildcard.
5. How do you read a query plan? Sequential scan vs index scan.
6. What does each letter of ACID mean in practice?
7. How does MVCC let readers avoid blocking writers?
8. How does a database deadlock arise, and how should the application respond?
9. When do you denormalise?
10. Walk through diagnosing a slow query.
11. Partitioning vs sharding. What problem does replication lag cause for a user who just wrote data?
12. Choose a datastore for payments, chat messages and a product catalogue, and justify each.
 
## 10. Microservices and resilience (week 6)
 
**Know:** service boundaries, sync and async communication, timeouts, retries, circuit breaker, bulkhead, saga, outbox, idempotency, discovery, tracing, deployment strategies.
 
1. When should you not use microservices?
2. REST vs gRPC vs messaging: when each?
3. Which errors are safe to retry? Why add backoff and jitter? What is a retry storm?
4. Describe the circuit breaker states. — closed, open, half-open.
5. Two-phase commit vs saga. Choreography vs orchestration. What is a compensating action?
6. What is the dual-write problem, and how does the transactional outbox solve it?
7. Design an idempotent message consumer.
8. Client-side vs server-side load balancing.
9. What belongs in the API gateway, and what belongs in the service?
10. How do you trace one request across six services?
11. Rolling vs blue-green vs canary. What makes a change backward-compatible?
12. Why is a shared database an anti-pattern?
13. Give an example of eventual consistency and how the UI should handle it.
 
## 11. Kafka and messaging (week 7)
 
**Know:** topics, partitions, offsets, consumer groups, rebalancing, delivery semantics, producer acknowledgements, idempotent producer, lag, dead-letter topics, log compaction.
 
1. How does Kafka guarantee ordering, and where does the guarantee stop? — per partition only.
2. How is a partition chosen for a message?
3. What happens when a consumer joins or leaves a group?
4. At-most-once, at-least-once and exactly-once: how do you get each?
5. What do `acks=all` and minimum in-sync replicas protect against?
6. When should a consumer commit its offset?
7. Consumer lag keeps growing. What do you check?
8. How do you handle a poison message?
9. How do you retry without blocking the partition?
10. Kafka vs RabbitMQ vs SQS: when each?
11. How many partitions should a topic have, and what does adding partitions break?
12. What is log compaction used for?
 
## 12. Redis and caching (week 8)
 
**Know:** data structures, TTL, eviction policies, cache-aside, write-through, write-behind, stampede, persistence, distributed locks.
 
1. Cache-aside vs write-through vs write-behind.
2. How do you invalidate a cache entry on update, and what race can occur?
3. What is a cache stampede, and how do you prevent one?
4. How do you stop repeated lookups for keys that do not exist?
5. Which eviction policy would you pick for a session store and for a product cache?
6. Implement a rate limiter in Redis: fixed window, sliding window, token bucket.
7. What are the risks of a Redis-based distributed lock?
8. RDB vs AOF persistence.
9. What should you not cache?
10. Local cache vs distributed cache.
 
## 13. Security (week 5)
 
**Know:** authentication vs authorisation, JWT, OAuth2 flows, Spring Security filter chain, CORS, CSRF, password hashing, common web vulnerabilities, secrets, mutual TLS.
 
1. What are the three parts of a JWT? How do you revoke one?
2. Access token vs refresh token.
3. Authorisation code with PKCE vs client credentials: when each?
4. How does the Spring Security filter chain process a request?
5. What is CORS, and what does the preflight request do?
6. When is CSRF protection needed, and when can it be turned off?
7. How do you store passwords?
8. How do you prevent SQL injection and XSS?
9. Where do secrets live, and how do you rotate them?
10. How do two services authenticate each other?
11. Method-level vs URL-level authorisation.
 
## 14. Testing, observability and delivery (weeks 10–11)
 
**Know:** unit and integration tests, Mockito, test slices, Testcontainers, logs, metrics, traces, percentiles, Docker, Kubernetes basics, CI/CD.
 
1. Mock vs spy. When is mocking the wrong choice?
2. `@SpringBootTest` vs `@WebMvcTest` vs `@DataJpaTest`.
3. Why test against a real database in a container?
4. Logs vs metrics vs traces: what question does each answer?
5. Why report p95 and p99 and not the average?
6. Which four signals would you alert on for an API?
7. Image vs container. What does a multi-stage build save?
8. Pod, deployment, service. Readiness probe vs liveness probe.
9. What stages belong in a delivery pipeline, and where are the approval gates?
10. How do you roll back a bad release?
 
## 15. API gateway: your edge
 
You run API gateway releases for a financial-services client. Most candidates at your level have not. Prepare this section thoroughly, and describe it without client names or details.
 
**Know:** proxy and target endpoints, policies, quota and spike arrest, API products and consumer apps, key-value maps, environments, routing, release pipelines.
 
1. What belongs in the gateway and what belongs in the service?
2. Quota vs spike arrest. — quota is a business limit per consumer over a long period; spike arrest smooths bursts to protect the backend.
3. How do you release a proxy change with zero downtime, and how do you roll it back?
4. How do you move traffic from one backend to another during a migration? How do you verify it and fall back?
5. How is a consumer authenticated end to end?
6. How do you keep environment values and secrets out of the deployed bundle?
7. What do you monitor at the gateway?
8. Describe one production release you ran: the plan, the checks, the backout, what went wrong.
 
## 16. Production scenarios
 
Interviewers at the SDE-2 level ask these to test ownership. Answer each as: what I check first, what I suspect, how I confirm, how I fix, how I prevent a repeat.
 
1. p99 latency rose from 200 ms to 2 s after a release.
2. The service is OOM-killed every few hours.
3. Duplicate orders appear occasionally.
4. Kafka consumer lag grows without bound.
5. Database CPU sits at 100%.
6. The gateway returns intermittent 502 and 504 responses.
7. The request thread pool is exhausted.
8. One tenant's traffic slows everyone else.
9. A deployment succeeds but half the pods fail readiness.
10. A downstream service you depend on becomes slow, not down.
 
## 17. Frontend (keep warm, one hour a week)
 
Target backend-heavy roles, but full-stack rounds still ask the basics. Use whichever framework you work in.
 
1. What is a closure? Give a practical use.
2. Explain the event loop, microtasks and macrotasks.
3. Promises vs `async`/`await`. How do you run calls in parallel?
4. Debounce vs throttle.
5. How does the framework decide what to re-render?
6. What are the rules for effects and their dependencies?
7. When do memoisation hooks help, and when do they hurt?
8. Local state vs global store vs server-state cache.
9. Where do you store an access token in the browser, and why?
10. How do you find and fix a slow page?