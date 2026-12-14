# Low-level design and machine coding
 
One problem every Saturday in Phase 2, then timed rounds in Phases 5 and 6. Back to the [master plan](./00-master-plan.md).
 
The plan you attached skipped this round. Indian product companies and bank GCCs commonly run it, either as a 45-minute design discussion or a 90-minute machine-coding round where the code must run.
 
## 1. What is assessed
 
- Clear entities with single responsibilities.
- Behaviour that is easy to extend without editing existing classes.
- Working code for the core flows.
- Sensible handling of invalid input and concurrency.
- Whether you can explain a trade-off when asked "why not do it the other way?".
 
## 2. SOLID (week 3)
 
For each principle, prepare a violation from code you have seen and the fix.
 
1. **Single responsibility:** what counts as "one reason to change"?
2. **Open/closed:** add a new payment method without editing the payment service. How?
3. **Liskov substitution:** why does `Square extends Rectangle` break it?
4. **Interface segregation:** when is a fat interface a problem?
5. **Dependency inversion:** how does Spring's injection apply it?
 
Also answer:
 
6. Composition vs inheritance: when is inheritance still right?
7. What are cohesion and coupling, and how do you measure them informally?
8. When is an `enum` better than a class hierarchy?
 
## 3. Design patterns
 
Learn these twelve. For each, know the problem it solves, a sketch of the code, and where it appears in Java or Spring.
 
| Pattern | Problem it solves | Where you have already used it |
|---|---|---|
| Strategy | Swap an algorithm at runtime | `Comparator` |
| Factory | Hide which concrete class is created | `BeanFactory` |
| Builder | Construct objects with many optional fields | `StringBuilder`, Lombok `@Builder` |
| Singleton | One shared instance | Default Spring bean scope |
| Observer | Notify many listeners of an event | Spring application events |
| State | Behaviour changes with internal state | Order or workflow status handling |
| Decorator | Add behaviour by wrapping | `java.io` streams |
| Adapter | Make one interface look like another | Spring MVC handler adapters |
| Chain of responsibility | Pass a request through handlers | Servlet filter chain |
| Command | Represent an action as an object | Job queues, undo |
| Template method | Fixed skeleton with variable steps | `JdbcTemplate` |
| Proxy | Control access to an object | Spring AOP, `@Transactional` |
 
Questions:
 
1. Strategy vs State: the class diagrams look the same. What is the difference?
2. Factory method vs abstract factory.
3. Write a thread-safe singleton three ways. Which is simplest? — an enum, or a static holder class.
4. Decorator vs Proxy.
5. When does a pattern make code worse?
6. How would you add a new discount rule without touching the checkout class?
 
## 4. The 90-minute machine-coding protocol
 
| Minutes | Do |
|---|---|
| 0–10 | Read the requirements twice. List the core flows. Ask what is out of scope. |
| 10–20 | Name the entities and services. Write interfaces and method signatures only. |
| 20–65 | Implement the core flows end to end with in-memory storage. |
| 65–80 | Add a `main` method or tests that drive every flow. Handle invalid input. |
| 80–90 | Clean names, remove dead code, prepare to explain the extension points. |
 
Rules:
 
- Running code for three flows beats elegant code for one.
- Use in-memory maps behind a repository interface; say that a database would sit behind the same interface.
- No frameworks unless asked.
- Say every trade-off aloud.
 
## 5. Problems
 
For each: build it once untimed, then again in 90 minutes two weeks later.
 
### Parking lot (week 4)
 
- **Requirements:** multiple floors, slot types by vehicle size, park, unpark, fee by duration.
- **Patterns:** Strategy for slot allocation and for pricing; Factory for vehicles.
- **Follow-ups:** How do two gates avoid assigning the same slot? How do you add EV charging slots? How do you find the nearest free slot quickly?
 
### Vending machine (week 5)
 
- **Requirements:** select product, insert money, dispense, return change, cancel.
- **Patterns:** State.
- **Follow-ups:** What happens on insufficient change? How do you add card payment? How do you add a maintenance mode?
 
### LRU cache (week 6)
 
- **Requirements:** `get` and `put` in O(1) with a fixed capacity.
- **Structure:** hash map plus doubly linked list.
- **Follow-ups:** Make it thread-safe. Add a TTL per entry. Make the eviction policy pluggable (LFU, FIFO).
 
### Expense sharing, Splitwise style (week 7)
 
- **Requirements:** users, groups, add an expense split equally, by exact amounts, or by percentage; show balances.
- **Patterns:** Strategy for split types.
- **Follow-ups:** How do you simplify debts to the fewest transactions? How do you avoid rounding errors? How do you support multiple currencies?
 
### Rate limiter (week 8)
 
- **Requirements:** allow N requests per user per window; pluggable algorithm.
- **Algorithms:** fixed window, sliding window log, sliding window counter, token bucket.
- **Follow-ups:** Make it thread-safe. How does it work across ten servers? Which algorithm allows bursts, and which does not?
 
### Movie ticket booking (week 9)
 
- **Requirements:** shows, seats, hold a seat, pay, confirm, release on timeout.
- **Key issue:** two users selecting the same seat.
- **Follow-ups:** Optimistic vs pessimistic locking for seats. How does the hold expire? What happens if payment succeeds after the hold expired?
 
### Elevator (week 10)
 
- **Requirements:** several lifts, hall calls and car calls, a scheduling policy.
- **Patterns:** State for lift movement; Strategy for scheduling.
- **Follow-ups:** How do you minimise wait time? How do you handle a lift going out of service?
 
### Notification service (week 11)
 
- **Requirements:** send by email, SMS and push; templates; user preferences; retries.
- **Patterns:** Strategy or Factory for channels; Observer for events; Chain of responsibility for filters.
- **Follow-ups:** How do you add a new channel without changing existing code? How do you avoid sending the same notification twice?
 
### Extra problems for Phases 5 and 6
 
- In-memory key-value store with TTL and transactions.
- Job scheduler with priorities and recurring jobs.
- In-memory publish–subscribe queue with consumer offsets.
- Cab booking: match rider to nearest driver, pricing.
- Library management.
- Snake and ladder or tic-tac-toe.
- Logging framework with levels and multiple sinks.
- Food delivery order workflow.
 
## 6. Concurrency in LLD
 
Interviewers at the SDE-2 level usually add "now make it thread-safe".
 
1. Which shared state in your design is mutable?
2. What is the smallest critical section that keeps it correct?
3. `synchronized` method vs a lock per key: which scales?
4. Where can `ConcurrentHashMap.compute` replace an explicit lock?
5. How would you test for a race condition?
6. What changes when there are several server instances and not one?
 
## 7. General questions
 
1. How do you decide what becomes a class and what stays a field?
2. Where do you put validation: controller, service or entity?
3. How do you model money?
4. How do you model status transitions so that illegal ones cannot happen?
5. Entity vs value object vs DTO.
6. How do you keep a service class from growing to 2,000 lines?
7. What do you write tests for first in a machine-coding round?