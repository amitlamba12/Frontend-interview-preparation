# System Design: Interview-Ready Q&A

> A reusable study and revision guide covering foundational concepts, APIs, databases, distributed systems, reliability, and video streaming.

| Document field | Value |
| --- | --- |
| Version | 1.0 |
| Last formatted | October 8, 2026 |
| Coverage | 76 questions across 10 topic areas |
| Intended use | Interview preparation, quick revision, and future note-taking |
| Source | User-provided lecture-derived Q&A notes |
| Review status | Formatting and completeness checked; no new independent technical fact-check performed |

## How to Use This Guide

1. **First pass:** Read the answer and analogy for each question.
2. **Practice pass:** Hide the answer and explain the concept aloud in your own words.
3. **Interview pass:** State the requirement, your design choice, its trade-off, and failure behavior.
4. **Maintenance pass:** Add personal examples, verified references, and corrections using the templates at the end.

### Accuracy and Attribution Note

The supplied notes state that lecture oversimplifications were corrected, particularly around CAP, database choices, message delivery, HTTP semantics, and streaming. Those qualifications are preserved here. Product names are illustrations, not verified descriptions of company architectures.

Domain-only source mentions from the supplied text are retained as **source pointers**, not complete citations. Confirm the exact document and relevant section before relying on them as references. Example performance targets and capacity estimates are practice assumptions, not real product specifications.

## Table of Contents

- [Foundations and Requirements](#foundations-and-requirements) — Q1–Q10
- [Clients, Servers, DNS, and APIs](#clients-servers-dns-and-apis) — Q11–Q19
- [REST and HTTP Design](#rest-and-http-design) — Q20–Q27
- [Databases and Data Modeling](#databases-and-data-modeling) — Q28–Q37
- [Caching](#caching) — Q38–Q43
- [Scaling and Load Balancing](#scaling-and-load-balancing) — Q44–Q48
- [Replication, Partitioning, and CAP](#replication-partitioning-and-cap) — Q49–Q58
- [Messaging and Background Work](#messaging-and-background-work) — Q59–Q64
- [Failures and Observability](#failures-and-observability) — Q65–Q69
- [Video Streaming and Interview Principles](#video-streaming-and-interview-principles) — Q70–Q76
- [Interview Revision Checklist](#interview-revision-checklist)
- [Study Progress Tracker](#study-progress-tracker)
- [Future Notes Template](#future-notes-template)
- [Reference Verification Register](#reference-verification-register)
- [Change Log](#change-log)

---

## Foundations and Requirements

### Q1. What is a system?

**Answer:** A system is a group of components working together toward a common goal.

**Analogy:** A bank has cashiers, counters, account records, and customers. Together, they provide banking services.

**Example:**

**Components:** client, server, database.

**Common goal:** let users place and track orders.

---

### Q2. What is system design?

**Answer:** System design is deciding which components an application needs, how they communicate, and how they meet its requirements.

**Analogy:** Designing a bank means planning counters, queues, account records, and how customers move between them.

**Interview takeaway:** Explain not only what you choose, but also why you choose it.

---

### Q3. Why do we need system design if the code already works?

**Answer:** Working code is only the starting point. The application must also handle growth, failures, and real-world constraints.

**Analogy:** One cashier may serve ten customers comfortably but struggle with a crowd of thousands.

**Examples:**

- Handle more simultaneous users.
- Keep response times acceptable.
- Recover when a server fails.
- Control infrastructure cost.

---

### Q4. What are the main components discussed in the lecture?

**Answer:** The lecture discusses clients, application servers, databases, caches, load balancers, message queues, and monitoring.

**Analogy:** Think of a bank:

| Software component | Bank analogy |
| --- | --- |
| Client/request | Customer/request for service |
| Application code | Cashier’s working procedure |
| Server | Cash counter and its resources |
| Database | Account records |
| Load balancer | Person directing customers |
| Message queue | List of work waiting to be handled |
| Monitoring | Supervisor checking operations |

---

### Q5. What is the difference between functional and nonfunctional requirements?

**Answer:** Functional requirements describe what the system does. Nonfunctional requirements describe how well it must do it.

**Analogy:**

**Functional:** a bank allows withdrawals.

**Nonfunctional:** withdrawals should complete quickly and safely.

**Examples:**

**Functional:** search products, add to cart, place orders.

**Nonfunctional:** latency, availability, scalability, security.

---

### Q6. How should you express nonfunctional requirements?

**Answer:** Make them measurable instead of using vague words such as “fast” or “reliable.”

**Analogy:** “Serve customers quickly” is vague. “Serve 95% of customers within five minutes” is measurable.

**Practice examples—not real product specifications:**

- Support 10,000 requests per second.
- Keep p95 latency below 200 milliseconds.
- Target 99.9% monthly availability.

---

### Q7. What is the difference between an SLO and an SLA?

**Answer:** An SLO is a service-quality target. An SLA is an agreement that may specify consequences if promised service levels are missed.

**Analogy:** A delivery company targets next-day delivery internally, but its customer agreement defines any compensation for delays.

**Remember:** Missing an SLA does not automatically imply a lawsuit; consequences depend on the agreement.

---

### Q8. What is a data-intensive application?

**Answer:** It is an application whose main challenges involve storing, retrieving, or moving large amounts of data.

**Analogy:** A library’s challenge is organizing and finding books, not performing difficult calculations.

**Examples from the lecture:**

- Messaging
- Content feeds
- Log processing

**Important:** Data-intensive does not mean “no computation.”

---

### Q9. What is a compute-intensive application?

**Answer:** It is an application whose main challenge is performing expensive calculations.

**Analogy:** A flight simulator must continuously calculate how an aircraft behaves.

**Examples:**

- Video rendering
- Image processing
- Machine-learning training
- Scientific simulation

**Important:** Compute-intensive applications can also use large datasets.

---

### Q10. Can an application be both data-intensive and compute-intensive?

**Answer:** Yes. Different features can have different bottlenecks.

**Analogy:** A restaurant must both manage ingredients and cook meals. Improving one does not automatically improve the other.

**Example:** In a video platform:

Serving videos involves storage and network delivery.

Encoding videos involves heavy computation.

**Interview takeaway:** Identify the bottleneck before adding hardware or services.

---

## Clients, Servers, DNS, and APIs

### Q11. How do the client, server, and database work together?

**Answer:** The client sends a request, the server applies application rules, and the database stores or retrieves information.

**Analogy:** A customer requests a withdrawal, a cashier checks the rules, and account records provide the balance.

```text
Client → Application Server → Database
Client ← Application Server ← Database
```

---

### Q12. Why do we need an application layer between users and the database?

**Answer:** It provides a controlled interface and applies validation, permissions, and business rules.

**Analogy:** Bank customers speak to a cashier rather than editing the account ledger themselves.

**Benefits:**

- Hide database details.
- Validate requests.
- Enforce access rules.
- Centralize application logic.

---

### Q13. What is DNS?

**Answer:** DNS—the Domain Name System—helps translate a domain name into information such as an IP address.

**Analogy:** It is like looking up someone’s name in a phone directory to find their number.

**Example:** A browser resolves example.com before connecting to the destination.

---

### Q14. How does a DNS lookup work?

**Answer:** If the needed answer is not cached, a recursive resolver can follow the DNS hierarchy to find it.

**Analogy:** Ask a directory service, which asks increasingly specific directories.

```text
Client → Recursive resolver
                  ↓
                 Root
                  ↓
             TLD (e.g., .com)
                  ↓
         Authoritative server
```

**Example:** The authoritative server supplies the relevant record for the requested name.

---

### Q15. Why is DNS caching useful?

**Answer:** It lets systems reuse recent answers instead of repeating the full lookup.

**Analogy:** After looking up a phone number, you save it in your contacts.

**Possible cache locations:**

- Browser
- Operating system
- Recursive resolver

**Trade-off:** Cached information may remain old until its permitted lifetime expires.

---

### Q16. What is an API?

**Answer:** An API is a defined interface through which software requests data or actions from other software.

**Analogy:** A restaurant menu tells you what you can order without requiring access to the kitchen.

**Examples:**

- A mobile app requests user details from its backend.
- An application requests mapping functionality from another service.

---

### Q17. What is an API endpoint?

**Answer:** For an HTTP API, an endpoint is commonly described by a method and a path.

**Analogy:** The path identifies the service counter; the method says what you want done.

```http
GET /users/42
POST /users
```

These represent different operations.

---

### Q18. What API approaches does the lecture discuss?

**Answer:** It discusses REST, SOAP, GraphQL, gRPC, and WebSockets. They are not all the same category of technology.

**Analogy:** You can communicate through a menu, a structured form, a detailed query, or an ongoing conversation.

| Approach | Simple description |
| --- | --- |
| REST | Resource-oriented architectural style |
| SOAP | Structured messaging protocol using XML |
| GraphQL | Query language and execution model |
| gRPC | Remote procedure-call framework |
| WebSocket | Persistent, two-way communication protocol |

---

### Q19. When are WebSockets useful?

**Answer:** When the client and server need an ongoing connection and either side may send messages.

**Analogy:** A phone call stays open, unlike exchanging separate letters.

**Examples:**

- Chat
- Live updates
- Multiplayer interactions

**Interview takeaway:** The server can push updates without waiting for repeated polling requests.

---

## REST and HTTP Design

### Q20. What is REST?

**Answer:** REST is an architectural style for designing networked applications around resources and standard interactions.

**Analogy:** A library identifies each book consistently and provides standard ways to retrieve or manage it.

**Example:** /users/42 identifies a user resource.

**Remember:** REST is not a data format, and JSON is not mandatory.

---

### Q21. What is JSON?

**Answer:** JSON is a text format for representing structured data.

**Analogy:** It is a labeled information form.

```json
{
  "name": "Sam",
  "age": 25,
  "active": true,
  "skills": [
    "Java",
    "SQL"
  ]
}
```

**Value types:** strings, numbers, booleans, objects, arrays, and null.

---

### Q22. What do the main HTTP methods mean?

**Answer:** They express the intended operation on a resource.

| Method | Typical purpose | Example |
| --- | --- | --- |
| GET | Retrieve information | GET /users/42 |
| POST | Submit data or create a resource | POST /users |
| PUT | Create or replace resource state | PUT /users/42 |
| PATCH | Apply partial changes | PATCH /users/42 |
| DELETE | Remove the resource association | DELETE /users/42 |

**Analogy:** Read a form, submit a form, replace it, edit part of it, or remove it. The exact persistence behavior belongs to the API contract. *(Source pointer: rfc-editor.org)*

---

### Q23. What is the difference between PUT and PATCH?

**Answer:** PUT requests replacement of the target resource’s state; PATCH applies a set of changes.

**Analogy:**

**PUT:** submit a replacement profile form.

**PATCH:** change only the phone number.

**Important correction:** A missing field in PUT does not universally become null; validation and representation rules depend on the API. *(Source pointer: rfc-editor.org)*

---

### Q24. When should you use path parameters, query parameters, and a request body?

**Answer:** Use the path to identify a resource, query parameters to modify selection, and the body to submit structured data.

**Analogy:**

**Path:** which department?

**Query:** which items in that department?

**Body:** the form you are submitting.

```http
GET /users/42
GET /products?color=blue&sort=price
POST /users
```

**Security reminder:** A request body is not automatically secret. HTTPS and careful logging are still necessary.

---

### Q25. When should you use nested resource paths?

**Answer:** When the relationship makes the API easier to understand.

**Analogy:** “Books belonging to this library” is a clear parent–child relationship.

```http
GET /posts/7/comments
```

**A filtered collection can also be a valid design:**

```http
GET /comments?post_id=7
```

**Remember:** Nesting is a design choice, not a universal requirement.

---

### Q26. Which HTTP status codes should you remember?

**Answer:** Know the common codes and use them consistently.

| Code | Meaning |
| --- | --- |
| 200 | Request succeeded |
| 201 | Resource created |
| 204 | Success with no response content |
| 301 | Permanent redirect |
| 302 | Temporary redirect |
| 400 | Bad request |
| 401 | Missing or invalid authentication credentials |
| 403 | Request understood but refused |
| 404 | Resource not found |
| 500 | Unexpected server error |

**Analogy:** Status codes are standardized outcome labels.

**Interview trap:** Despite its name, 401 Unauthorized concerns authentication credentials; 403 commonly indicates insufficient permission. *(Source pointer: rfc-editor.org)*

---

### Q27. Why might you wrap a response array inside an object?

**Answer:** It gives you room to add metadata without changing the top-level response structure.

**Analogy:** Put a list inside an envelope that can also carry a page number and summary.

```json
{
  "users": [],
  "next_cursor": "abc",
  "total": 120
}
```

**Remember:** This is a useful convention, not a REST requirement.

---

## Databases and Data Modeling

### Q28. What is a relational database?

**Answer:** It organizes data into tables and supports relationships between records.

**Analogy:** A school has separate registers for students, courses, and enrollments.

**Terms:**

**Table:** a collection of records.

**Row:** one record.

**Column:** one attribute.

---

### Q29. What do common database constraints do?

**Answer:** They enforce rules that keep stored data valid.

**Analogy:** They are rules that every submitted form must satisfy.

| Constraint | Purpose |
| --- | --- |
| PRIMARY KEY | Uniquely identify a row; cannot be null |
| UNIQUE | Prevent duplicate values, subject to database null rules |
| NOT NULL | Require a non-null value |
| FOREIGN KEY | Enforce a reference to an allowed related record |
| CHECK | Validate a condition |
| DEFAULT | Supply a value when one is omitted |

**Example:** A nonnegative quantity check prevents invalid inventory values.

**Remember:** A default value does not itself prohibit null.

---

### Q30. What are one-to-one, one-to-many, and many-to-many relationships?

**Answer:** They describe how many records can be associated across entities.

**Analogy and examples:**

**One-to-one:** a user and one profile record.

**One-to-many:** an author and many posts.

**Many-to-many:** students and courses.

**Important correction:** These are relationship cardinalities, not types of SQL joins.

---

### Q31. What is a junction table?

**Answer:** It represents a many-to-many relationship by storing pairs of related identifiers.

**Analogy:** An enrollment register connects students with courses.

```text
enrollments
├── student_id
└── course_id
```

**Example:** One student appears in several rows because they take several courses.

---

### Q32. What is an index?

**Answer:** An index is an additional data structure that helps locate records efficiently.

**Analogy:** A book’s index helps you find a topic without reading every page.

**Trade-offs:**

- Can speed up relevant reads.
- Uses storage.
- Adds work when indexed data changes.

**Interview takeaway:** Design indexes around actual queries.

---

### Q33. What is NoSQL?

**Answer:** NoSQL is an umbrella term for database approaches outside the traditional relational model.

**Analogy:** Not every storage problem needs a spreadsheet; some need a dictionary, document folder, or relationship map.

**Main models discussed:**

- Key-value
- Document
- Graph
- Wide-column

**Correction:** Analytical columnar storage and wide-column NoSQL databases are different concepts.

---

### Q34. When should you choose SQL versus NoSQL?

**Answer:** Choose based on data relationships, queries, transactions, consistency requirements, and operational needs.

**Analogy:** Choose the right filing system for how people use the records.

**Typical considerations:**

**Relational database:** joins, constraints, transactional workflows.

**Document database:** flexible record structures and document-oriented access.

**Key-value database:** lookup by a known key.

**Graph database:** relationship traversal.

**Avoid:** “NoSQL is always faster,” “SQL cannot scale,” or “NoSQL cannot provide transactions.”

---

### Q35. How do document and key-value databases differ?

**Answer:** A key-value database retrieves values by key. A document database also understands document structure and may query or index fields.

**Analogy:**

**Key-value:** a locker identified by its number.

**Document:** a searchable folder with labeled fields.

**Examples:**

**Key-value:** session lookup.

**Document:** a profile with nested preferences.

---

### Q36. What is a graph database?

**Answer:** It represents entities as nodes and relationships as edges.

**Analogy:** A detective’s board connects people, places, and events.

**Examples:**

**Nodes:** student, course.

**Edge:** “enrolled in.”

In property-graph models, relationships can carry details such as enrollment date.

**Remember:** A graph database is not GraphQL.

---

### Q37. What is columnar storage useful for?

**Answer:** It stores values by column, which can make large analytical scans efficient.

**Analogy:** To calculate average marks, collect the marks column rather than carrying every student’s entire form.

**Example:** Scan sales amounts across millions of records.

**Remember:** Columnar storage is not inherently NoSQL; relational analytical systems can use it.

---

## Caching

### Q38. What is a cache?

**Answer:** A cache stores reusable data closer to where it is needed, reducing repeated work.

**Analogy:** Keep frequently used documents on your desk instead of retrieving them from the archive every time.

**Benefits:**

- Lower latency.
- Less database or computation load.

**Trade-offs:**

- Stale data.
- Limited capacity.
- Extra invalidation logic.

---

### Q39. What are a cache hit, cache miss, and TTL?

**Answer:**

**Hit:** requested data is found in the cache.

**Miss:** it is not found.

**TTL:** how long an entry remains eligible for use before expiration.

**Analogy:** A saved phone number is useful until you need to look it up again or refresh it.

**Example:** Cache product details for a configured period.

---

### Q40. Why not put the entire database in the cache?

**Answer:** Keeping everything cached may be expensive, unnecessary, and difficult to keep correct.

**Analogy:** Moving the entire warehouse into the shop defeats the purpose of keeping only useful stock nearby.

**Important correction:** Caches are not faster merely because they contain fewer records. Memory access, direct lookups, proximity, and avoiding repeated computation all matter.

---

### Q41. How do the main cache strategies differ?

**Answer:** They differ in who loads missing data and when writes reach the database.

| Strategy | Simple explanation |
| --- | --- |
| Cache-aside | Application loads a miss from the database and populates the cache |
| Read-through | Cache layer loads missing data from the backing store |
| Write-through | Write completes through the cache layer and backing store |
| Write-around | Write bypasses the cache; cached copies need invalidation or updating |
| Write-back | Cache accepts the write; backing-store persistence happens later |

**Analogy:** Decide whether you update the desk copy, the archive copy, or both—and who fetches missing paperwork.

**Interview trap:** Write-around is not a combination of read-through and write-through.

---

### Q42. What is the main risk of write-back caching?

**Answer:** Accepted changes may be lost if the cache fails before they are durably persisted.

**Analogy:** You promise a customer their change is recorded, but it exists only on a temporary note.

**Consider:**

- Durability requirements.
- Recovery and retries.
- Failure before database persistence.

**Remember:** Speed is not the only trade-off; durability matters too.

---

### Q43. What are cache eviction policies?

**Answer:** They decide which entries to remove when capacity is needed.

**Analogy:** Choose which documents to remove from a crowded desk.

| Policy | Remove |
| --- | --- |
| LRU | Least recently used |
| LFU | Least frequently used |
| MRU | Most recently used |
| FIFO | Earliest inserted |
| LIFO | Most recently inserted |

**Remember:** MRU/LIFO are specialized choices. TTL expiration and capacity eviction are different mechanisms.

---

## Scaling and Load Balancing

### Q44. What is the difference between optimization, vertical scaling, and horizontal scaling?

**Answer:**

**Optimization:** make existing work more efficient.

**Vertical scaling:** give one machine more resources.

**Horizontal scaling:** add more machines.

**Bank analogy:**

- Train the cashier.
- Give the counter better equipment.
- Open more counters.

**Interview takeaway:** These solve different problems and can be combined.

---

### Q45. What does a load balancer do?

**Answer:** It distributes incoming traffic across available backends according to a routing policy.

**Analogy:** A bank attendant sends customers to suitable working counters.

**Responsibilities discussed:**

- Select a backend.
- Use health information to avoid unhealthy backends.

**Remember:** Good balancing does not always mean equal request counts.

---

### Q46. What load-balancing algorithms should you know?

**Answer:** Know the decision each algorithm makes and its limitations.

| Algorithm | Selection rule |
| --- | --- |
| Round robin | Rotate through backends |
| Weighted round robin | Allocate traffic according to configured weights |
| Least connections | Prefer fewer active connections |
| Least response time | Prefer better observed response-time behavior |
| IP hash | Map source IP to a backend |
| Geographic routing | Prefer an appropriate region |

**Analogy:** Rotate between counters, favor bigger counters, or choose the shorter queue.

**Trade-off:** Equal connections do not necessarily mean equal workload.

---

### Q47. What is a sticky session?

**Answer:** It tries to route a client’s requests to the same backend.

**Analogy:** A customer returns to the same cashier because that cashier has their paperwork.

**Benefits:** Can simplify server-local state.

**Risks:**

- Uneven load.
- Failover difficulties.

**Alternative:** Keep required session state in shared storage, or use self-contained credentials where appropriate.

---

### Q48. How do active and passive health checks differ?

**Answer:**

**Active:** send dedicated probes.

**Passive:** observe real traffic outcomes.

**Analogy:** A supervisor either checks a cashier directly or watches how customer requests are handled.

**Key settings:**

- Check interval.
- Timeout.
- Failure threshold.
- Recovery threshold.

**Remember:** Thresholds help avoid repeatedly switching a backend between healthy and unhealthy.

---

## Replication, Partitioning, and CAP

### Q49. What is replication, and how is it different from partitioning?

**Answer:** Replication makes copies of data. Partitioning divides a dataset into subsets.

**Analogy:**

**Replication:** copies of the same book.

**Partitioning:** different volumes of an encyclopedia.

**Uses:**

**Replication:** availability, recovery, potentially more read capacity.

**Partitioning:** distribute storage and workload.

**They can be combined:** Each partition can have replicas.

---

### Q50. What replication models does the lecture discuss?

**Answer:** Single-leader, multi-leader, and leaderless replication.

| Model | Simple explanation |
| --- | --- |
| Single-leader | One leader accepts writes and propagates them |
| Multi-leader | Multiple leaders accept writes and exchange updates |
| Leaderless | Operations involve multiple replicas without one permanent write leader |

**Analogy:** One head office, several regional head offices, or several cooperating offices.

**Trade-off:** More places accepting writes can increase conflict-handling complexity.

---

### Q51. How do synchronous and asynchronous replication differ?

**Answer:**

**Synchronous:** wait for required replica acknowledgements before confirming.

**Asynchronous:** confirm without waiting for those replicas to catch up.

**Analogy:** Wait until the required branches record a change, or notify them after confirming locally.

**Trade-offs:**

**Synchronous:** stronger durability guarantees for acknowledged writes, but more waiting and dependency on replicas.

**Asynchronous:** faster acknowledgement, but replica lag and possible loss during failover.

**Correction:** Synchronous replication need not wait for every replica, and it is not inherently impractical.

---

### Q52. How do you add a replica or replace a failed leader?

**Answer:** Initialize replicas from a consistent snapshot and replay subsequent changes. For leader replacement, safely promote an eligible replica and redirect traffic.

**Analogy:** Give a new branch the current ledger, then apply transactions recorded during the copy.

**Key concerns:**

- Catch-up position.
- Avoiding acknowledged-data loss.
- Preventing two active leaders from accepting conflicting writes.

**Remember:** The latest wall-clock timestamp alone is not a safe leader-election rule.

---

### Q53. How are conflicting writes resolved?

**Answer:** Use a conflict policy appropriate to the application.

**Analogy:** Two editors rename the same document differently; someone must decide the final name.

**Lecture examples:**

- Last-write-wins.
- Deterministic replica priority.
- Application or user resolution.

**Trade-off:** Last-write-wins can discard valid updates, and clocks may disagree.

---

### Q54. What is a quorum?

**Answer:** A quorum is the number of replica responses required for an operation to succeed.

**Analogy:** A committee proceeds after enough members respond.

**For a fixed replica set:**

```text
R + W > N
```

**where:**

**N:** number of replicas.

**R:** required read responses.

**W:** required write acknowledgements.

**Example:** N=3, R=2, W=2 creates read/write overlap.

**Important:** Overlap alone does not guarantee strong consistency. Version handling, concurrency, failures, and the replication protocol also matter.

---

### Q55. What are range partitioning, hash partitioning, and hotspots?

**Answer:**

**Range partitioning:** group keys by ranges.

**Hash partitioning:** use a hash of the key to assign a partition.

**Hotspot:** a partition or key receives disproportionately high load.

**Analogy:** File customers alphabetically, distribute them by a computed bucket, or discover one counter is serving a huge crowd.

**Trade-offs:**

**Range:** convenient range queries; uneven traffic is possible.

**Hash:** spreads many keys; range queries become harder.

A single popular key can still be hot.

---

### Q56. How do local and global secondary indexes differ?

**Answer:**

**Local indexes:** each partition indexes its own records.

**Global index:** an index across partitions helps locate relevant data.

**Analogy:** Search every branch’s catalog, or use a shared catalog that points to the right branches.

**Trade-offs:**

**Local:** simpler local updates; queries may contact many partitions.

**Global:** targeted reads; more coordination to maintain the index.

---

### Q57. What does CAP actually say?

**Answer:** During a network partition, a distributed system cannot guarantee both linearizable consistency and availability for every operation.

**Analogy:** Two bank branches lose communication. They cannot both independently accept every conflicting operation while guaranteeing one shared, immediately consistent view.

**Important corrections:**

- A network partition is a communication failure—not database sharding.
- “Always pick any two of three” is an oversimplification.
- The consistency/availability conflict is specifically about partitioned conditions. *(Source pointer: cs.princeton.edu)*

---

### Q58. How do CP and AP behavior differ?

**Answer:**

**CP behavior:** reject or delay some operations when necessary to preserve consistency.

**AP behavior:** continue responding on reachable nodes, potentially accepting divergent data.

**Analogy:** During a communication outage, a bank may pause certain updates, while a content service may continue showing an older feed.

**Interview takeaway:** Discuss the operation and failure scenario—not “this whole company is CP/AP.” *(Source pointer: cs.princeton.edu)*

---

## Messaging and Background Work

### Q59. What is the difference between synchronous and asynchronous processing?

**Answer:** Synchronous processing makes the caller wait for the result. Asynchronous processing separates submission from completion.

**Analogy:**

**Synchronous:** wait at the counter for your document.

**Asynchronous:** leave the request and collect the result later.

**Examples:**

- Wait for an inventory reservation result before confirming an order.
- Send the confirmation email in the background.

**Remember:** Asynchronous does not mean unimportant or unreliable.

---

### Q60. What is a message queue?

**Answer:** It buffers messages between producers and consumers so they can work at different speeds.

**Analogy:** A restaurant keeps order tickets between the cashier and kitchen.

```text
Producer → Queue → Consumer
```

**Benefits discussed:**

- Decouple services.
- Absorb bursts.
- Enable background work.
- Support failure recovery when configured appropriately.

---

### Q61. How do a work queue and publish–subscribe differ?

**Answer:**

**Work queue:** consumers share the work; each job is normally assigned to one consumer.

**Publish–subscribe:** independent subscriptions can each receive a copy of an event.

**Analogy:**

**Work queue:** one chef takes a ticket.

**Pub/sub:** the kitchen, billing desk, and delivery desk each receive the order announcement.

**Remember:** “Producer/consumer” and “publisher/subscriber” terminology does not make the delivery models identical.

---

### Q62. Do message queues guarantee ordering and prevent duplicates?

**Answer:** Not automatically. Guarantees depend on the product, configuration, concurrency, and failure behavior.

**Analogy:** Tickets may be collected in order but completed out of order by different chefs.

**Design considerations:**

- Ordering may be per queue or partition.
- Redelivery can produce duplicates.
- Consumers should handle duplicate processing safely.
- Priority is not the only way to impose ordering. *(Source pointer: rabbitmq.com)*

---

### Q63. What are acknowledgements, poison messages, and dead-letter queues?

**Answer:**

**Acknowledgement:** signals that a delivery has been handled according to the protocol.

**Poison message:** repeatedly fails processing.

**Dead-letter queue:** isolates messages that meet configured failure or rejection conditions.

**Analogy:** A worker confirms completed tickets; malformed tickets go to a separate tray for investigation.

**Remember:** Producer acceptance and consumer processing are different milestones. Acknowledgements do not automatically eliminate duplicate side effects. *(Source pointer: rabbitmq.com)*

---

### Q64. When should you use—or avoid—a message queue?

**Answer:** Use one when buffering and decoupling justify the added complexity. Be cautious when the caller needs an immediate result.

**Analogy:** A ticket queue helps a busy kitchen, but may be unnecessary for a tiny stall with one simple operation.

**Good uses:**

- Emails.
- Report generation.
- Analytics events.
- Background media processing.

**Corrections:**

- Queues are not interchangeable with HTTP load balancers.
- They can support acknowledgements and request–reply patterns.
- Real-time systems may use messaging; suitability depends on latency requirements. *(Source pointer: rabbitmq.com)*

---

## Failures and Observability

### Q65. What kinds of failures should a system designer consider?

**Answer:** Consider infrastructure, software, and operational failures.

**Analogy:** A bank can suffer a power outage, a broken procedure, or an accidental record change.

**Examples:**

**Infrastructure:** disk failure, network outage.

**Software:** bug, memory leak, incorrect configuration.

**Operational:** accidental deletion or bad deployment.

**Remember:** Redundant machines can still fail together if they share the same faulty code or dependency.

---

### Q66. What is fault tolerance?

**Answer:** It is the ability to continue acceptable operation despite some failures.

**Analogy:** If one bank counter closes, another can still serve customers.

**Examples:**

- Redundant instances.
- Replicas and failover.
- Bounded retries.
- Graceful degradation.

**Interview takeaway:** Specify which failures the design tolerates.

---

### Q67. What is the difference between monitoring and observability?

**Answer:** Monitoring checks known indicators. Observability helps explain internal behavior using the system’s outputs.

**Analogy:**

**Monitoring:** a warning light says the car has a problem.

**Observability:** diagnostic information helps explain why.

**Common signals:**

**Metrics:** numerical trends.

**Logs:** recorded events.

**Traces:** a request’s path across services.

---

### Q68. What are latency, throughput, and latency percentiles?

**Answer:**

**Latency:** time taken by an operation.

**Throughput:** operations processed per unit of time.

p95 latency: roughly 95% of measured operations complete within that duration.

**Analogy:** Waiting time, customers served per hour, and the wait experienced by almost all customers.

**Example:** p95 = 200 ms means about 95% finish within 200 ms.

**Remember:** An average is not wrong, but it can hide slow-tail experiences.

---

### Q69. What should you monitor?

**Answer:** Monitor both application behavior and resource constraints.

**Analogy:** Check customer service quality as well as the condition of counters and equipment.

**Application:**

- Request rate.
- Error rate.
- Latency percentiles.
- Queue backlog.

**Infrastructure:**

- CPU utilization.
- Memory usage.
- Disk capacity and I/O.
- Network behavior.

**Correction:** RAM usage and persistent database storage capacity are different measurements.

---

## Video Streaming and Interview Principles

### Q70. Why stream a video instead of downloading the whole file first?

**Answer:** Streaming lets playback begin before the entire file is downloaded.

**Analogy:** Read a book page by page instead of waiting for every page to arrive.

**Benefits:**

- Faster playback start.
- Less unnecessary downloading if the viewer stops.
- Easier quality adaptation.

---

### Q71. What is adaptive bitrate streaming?

**Answer:** It lets the player choose among encoded video versions as network and playback conditions change.

**Analogy:** Choose a wider or narrower pipe depending on how much water can flow.

**Example:** The player switches to a lower-bitrate version when available bandwidth drops.

HTTP Live Streaming supports this style of media delivery using playlists and media segments. *(Source pointer: developer.apple.com)*

---

### Q72. How do resolution, frame rate, and bitrate differ?

**Answer:**

**Resolution:** dimensions of each frame.

**Frame rate:** frames displayed per second.

**Bitrate:** encoded data used per second.

**Analogy:** Picture size, pictures shown per second, and the amount of information used to describe them.

**Important:** Resolution and frame rate do not uniquely determine file size. Codec, content, and encoding settings matter.

---

### Q73. What is a simple architecture for video streaming?

**Answer:** Separate media processing from playback delivery.

**Analogy:** Prepare several versions of a film, store them, and distribute them through local outlets.

```text
Upload → Source Storage → Processing Queue → Encoding Workers
                                                    ↓
                                          Encoded Media Storage
                                                    ↓
                                                   CDN
                                                    ↓
                                                  Player
```

**Interview distinctions:**

**Database:** metadata and access information.

**Object storage:** source and encoded media.

**CDN:** distributed delivery and caching.

**Workers:** expensive media processing.

**Correction:** HTTP-segment streaming such as HLS should not be described as the same mechanism as RTMP or RTSP. *(Source pointer: developer.apple.com)*

---

### Q74. How should you estimate streaming capacity?

**Answer:** Separate stored media size from delivery bandwidth.

**Analogy:** The number of books in a warehouse differs from how many delivery vans you need.

```text
Delivery bandwidth ≈ Concurrent viewers × Average delivered bitrate
```

**Practice example:**

- 100,000 concurrent viewers.

**Average delivered bitrate:** 3 Mbps.

**Approximate payload bandwidth:** 300 Gbps.

**Remember:** A player normally downloads its selected rendition—not every quality version of each segment.

---

### Q75. What is the most important architectural principle in the lecture?

**Answer:** Add a component only when it solves a clearly identified problem.

**Analogy:** Do not hire more cashiers when the real bottleneck is a broken cash-counting machine.

For every decision, explain:

What requirement does it satisfy?

What alternatives exist?

What trade-off does it introduce?

What happens when it fails?

Is its cost justified?

---

### Q76. How should you approach a system-design interview?

**Answer:** Clarify requirements, start simple, trace the main flows, and deepen the design where the constraints demand it.

**Analogy:** Plan the bank’s services and expected crowd before choosing counters and equipment.

**Memorize this sequence:**

- Requirements → Estimates → APIs and data → Architecture → Bottlenecks → Failures → Trade-offs

**Strong interview phrasing:**

- “I’m choosing this component because it addresses this requirement. The trade-off is this cost or complexity. If it fails, the system behaves this way.”

---

## Interview Revision Checklist

Use this checklist when explaining a design; it is a practice aid, not a mandatory architecture.

- [ ] Clarify the users, core use cases, and scope.
- [ ] Separate functional requirements from measurable nonfunctional targets.
- [ ] State assumptions and estimate load, storage, and bandwidth where relevant.
- [ ] Define the main APIs and data model.
- [ ] Sketch the simplest architecture that satisfies the requirements.
- [ ] Trace a read flow and a write flow.
- [ ] Identify bottlenecks before adding components.
- [ ] Explain consistency, durability, and failure trade-offs.
- [ ] Cover authentication, authorization, and operational visibility.
- [ ] Summarize alternatives, costs, and remaining limitations.

**Practice sequence:** Requirements → Estimates → APIs and data → Architecture → Bottlenecks → Failures → Trade-offs.

**Reusable interview phrasing:**

> “I’m choosing this component because it addresses this requirement. The trade-off is this cost or complexity. If it fails, the system behaves this way.”

## Study Progress Tracker

Update this table after each revision session. A topic is ready when you can explain it without reading and answer follow-up questions.

| Topic | Questions | Read | Practiced aloud | Ready | Next review |
| --- | --- | --- | --- | --- | --- |
| Foundations and Requirements | Q1–Q10 | ☐ | ☐ | ☐ | — |
| Clients, Servers, DNS, and APIs | Q11–Q19 | ☐ | ☐ | ☐ | — |
| REST and HTTP Design | Q20–Q27 | ☐ | ☐ | ☐ | — |
| Databases and Data Modeling | Q28–Q37 | ☐ | ☐ | ☐ | — |
| Caching | Q38–Q43 | ☐ | ☐ | ☐ | — |
| Scaling and Load Balancing | Q44–Q48 | ☐ | ☐ | ☐ | — |
| Replication, Partitioning, and CAP | Q49–Q58 | ☐ | ☐ | ☐ | — |
| Messaging and Background Work | Q59–Q64 | ☐ | ☐ | ☐ | — |
| Failures and Observability | Q65–Q69 | ☐ | ☐ | ☐ | — |
| Video Streaming and Interview Principles | Q70–Q76 | ☐ | ☐ | ☐ | — |

## Future Notes Template

Copy this template to add a question. Continue numbering from **Q77** and update the table of contents if you add a topic area.

```markdown
### Q77. [Question]

**Answer:** [A concise, accurate explanation.]

**Analogy:** [An intuitive comparison, with any limitations noted.]

**Example:** [A practical scenario or a clearly labeled assumption.]

**Trade-offs:**

- [Benefit and associated cost.]
- [Alternative and when it is preferable.]

**Failure considerations:** [What can fail and how the system responds.]

**Interview takeaway:** [The key point to explain aloud.]

**Reference:** [Exact document title, publisher, URL, and relevant section.]

**Last verified:** [YYYY-MM-DD]

**Personal notes:** [Your explanation, questions, or mistakes to revisit.]
```

### Maintenance Checklist

- Preserve qualifications such as “typically,” “may,” and “depends on the protocol.”
- Label capacity figures as assumptions unless verified against a source.
- Distinguish analogies from exact technical behavior.
- Verify product-specific guarantees against official documentation.
- Record the exact source and review date for substantive corrections.
- Add a change-log entry when changing an answer, not just its formatting.

## Reference Verification Register

The following domain pointers appeared in the supplied notes. No exact source pages were provided or independently verified during formatting.

| Source pointer | Associated questions | Next action |
| --- | --- | --- |
| `rfc-editor.org` | Q22, Q23, Q26 | Identify the relevant HTTP semantics and PATCH documents and sections. |
| `cs.princeton.edu` | Q57, Q58 | Identify the CAP source and confirm the assumptions and definitions. |
| `rabbitmq.com` | Q62, Q63, Q64 | Locate the relevant ordering, acknowledgement, and messaging documentation. |
| `developer.apple.com` | Q71, Q73 | Locate the relevant HTTP Live Streaming documentation. |

## Change Log

| Version | Date | Changes | Verification |
| --- | --- | --- | --- |
| 1.0 | 2026-10-08 | Converted supplied notes into a structured Markdown guide; added navigation, tables, fenced examples, revision aids, and maintenance templates. | All 76 original questions retained; independent technical fact-check not performed. |