# **Costco Senior Backend Engineer – Complete Interview Preparation Plan**

Target: Costco International eCommerce | Hyderabad | Java Backend Software Engineer | 4–6 years experience requirement

The objective is to prepare you to perform at a senior backend engineering level, not just answer theoretical Java questions.

Costco's job description gives us a fairly clear picture of what the interviewers are looking for:

1. Strong Java fundamentals and multithreading.
2. Ability to build production-grade Spring Boot microservices.
3. Understanding of distributed systems and high-scale applications.
4. Hands-on experience with Redis and Kafka.
5. System design skills, especially eCommerce systems.
6. Cloud-native architecture, preferably GCP.
7. API security, testing, debugging, and performance optimization.
8. Ability to explain technical decisions and lead engineering work.

I recommend a **6-week preparation plan**, with approximately 3 hours of preparation per day. We can compress it if your interview is sooner.

## **1. Overall preparation roadmap**

# **6-week roadmap**

1. **Week 1 – Core Java and concurrency**

   Very high priority
    - Collections internals
    - HashMap and ConcurrentHashMap
    - Multithreading and synchronization
    - ExecutorService and CompletableFuture
    - JVM, garbage collection, Java 8+ features
2. **Week 2 – Spring Boot and REST APIs**
    - Spring IoC and dependency injection
    - Bean lifecycle
    - REST API development
    - Spring Security, OAuth2 and JWT
    - Transactions and exception handling
    - JUnit, Mockito and integration testing
3. **Week 3 – Redis, Kafka and distributed systems**
    - Redis data structures and caching
    - Cache invalidation and distributed locking
    - Kafka architecture and consumer groups
    - Delivery guarantees and idempotency
    - Microservice communication and resilience
4. **Week 4 – System design**
    - Rate limiter
    - eCommerce product catalog
    - Shopping cart
    - Order management
    - Inventory management
    - Payment integration
5. **Week 5 – GCP and performance engineering**
    - Cloud Run, GKE, Pub/Sub
    - Cloud SQL and Spanner
    - Load balancing and autoscaling
    - CI/CD and deployment strategies
    - Observability, profiling and load testing
6. **Week 6 – DSA and interview simulation**
    - Arrays, strings, trees and graphs
    - Sliding window and binary search
    - Dynamic programming
    - Timed coding rounds
    - System design mock interviews
    - Project deep dives and behavioral questions

**Important:** DSA should not be postponed entirely until Week 6. Practice it every day from Week 1.

## **2. Daily study schedule**

| Activity                            | Time        |
| ----------------------------------- | ----------- |
| Java / Spring / distributed systems | 60 min      |
| DSA problem solving                 | 45 min      |
| System design                       | 45 min      |
| Revision and interview questions    | 30 min      |
| **Total**                           | **3 hours** |

For each topic, follow this sequence:

1. Understand the concept.
2. Understand the internal implementation.
3. Write code yourself.
4. Understand real-world production use cases.
5. Practice interview questions.
6. Explain the answer without looking at notes.

# **3. Core Java – Interview preparation**

Highest priority

Costco specifically needs engineers who can develop and debug high-performance Java microservices.

You should be comfortable explaining not only how Java works but also what happens internally.

## **Topics to master**

| Topic                  | Important concepts                       |
| ---------------------- | ---------------------------------------- |
| Collections            | HashMap, HashSet, ArrayList, LinkedList  |
| Concurrency            | Threads, locks, synchronization          |
| Concurrent collections | ConcurrentHashMap, BlockingQueue         |
| Java 8+                | Streams, Optional, functional interfaces |
| Executors              | ThreadPoolExecutor, CompletableFuture    |
| JVM                    | Heap, stack, GC, memory leaks            |
| Exception handling     | Checked and unchecked exceptions         |
| OOP                    | SOLID, abstraction, polymorphism         |
| Modern Java            | Records, sealed classes, virtual threads |

## **Interview questions and detailed answers**

### **Q1. How does HashMap work internally?**

**Answer:**

HashMap stores key-value pairs using an internal array called a bucket array.

When we execute:

```
Map<String, Integer> map = new HashMap<>();

map.put("apple", 100);
```

The following happens:

1. Java calculates the hash code of the key.
2. It applies a hash-spreading operation.
3. It calculates the bucket index using the hash and array capacity.
4. It checks whether that bucket is empty.
5. If empty, it stores the entry.
6. If occupied, it checks whether the existing key is equal.
7. If the key exists, it updates the value.
8. Otherwise, it handles the collision using a linked structure or tree bin.

**Important concepts:**

- Default initial capacity: 16.
- Default load factor: 0.75.
- Resize happens when the threshold is exceeded.
- Collisions are handled using linked lists and, under suitable conditions, red-black trees.
- Average lookup complexity: O(1).
- Worst-case lookup can be O(log n) for tree bins, subject to the implementation's conditions.

### **Q2. How does ConcurrentHashMap handle concurrent access?**

This is particularly important because you have already been exploring ConcurrentHashMap and concurrent updates.

Suppose two threads access the same key.

```
ConcurrentHashMap<String, Integer> map =
        new ConcurrentHashMap<>();

map.put("apple", 100);
```

Thread 1 wants to update apple to 300.

Thread 2 wants to update apple to 200.

The important distinction is between atomic operations and multiple separate operations.

**Scenario A: Separate get and put**

```
// Thread 1
int value1 = map.get("apple");
map.put("apple", value1 + 200);

// Thread 2
int value2 = map.get("apple");
map.put("apple", value2 + 100);
```

Both threads can read 100 before either writes.

Possible final value: 200 or 300, depending on the write order.

An update can be lost.

**Scenario B: Atomic update using compute**

```
// Atomically updates the value for the specified key.
map.compute("apple", (key, oldValue) -> {

    // Read the current value and add 100.
    return oldValue + 100;

});
```

Concurrent updates to the same key are coordinated by ConcurrentHashMap.

If two threads both add 100, starting from 100, the final value will be 300.

**Interview takeaway:**

ConcurrentHashMap makes individual operations thread-safe. It does not automatically make a sequence of multiple independent operations atomic.

### **Q3. What is the difference between synchronized and ReentrantLock?**

| synchronized                                                | ReentrantLock                  |
| ----------------------------------------------------------- | ------------------------------ |
| Language-level monitor                                      | Explicit lock API              |
| Automatic release after block                               | Must unlock in finally         |
| No timed acquisition                                        | Supports tryLock with timeout  |
| No interruptible acquisition through ordinary monitor entry | Supports interruptible locking |
| Supports reentrancy                                         | Supports reentrancy            |
| Simpler to use                                              | More control                   |

Example:

```
private final ReentrantLock lock = new ReentrantLock();

public void update() {

    // Acquire the lock before modifying shared data.
    lock.lock();

    try {

        // Only one thread holding this lock can execute here.
        System.out.println("Updating shared resource");

    } finally {

        // Always release the lock, even if an exception occurs.
        lock.unlock();
    }
}
```

### **Q4. What happens when two threads increment the same variable?**

```
count++;
```

This is not an atomic operation.

Conceptually, it involves:

1. Reading the current value.
2. Adding one.
3. Writing the updated value.

Two threads can read the same value and overwrite each other's updates.

Solutions include:

- synchronized
- AtomicInteger
- ReentrantLock
- LongAdder for suitable high-contention counting workloads

Example:

```
AtomicInteger count = new AtomicInteger(0);

// Atomically increment the value.
count.incrementAndGet();
```

### **Q5. Explain ExecutorService and CompletableFuture.**

**ExecutorService** manages a pool of threads and executes submitted tasks.

**CompletableFuture** supports asynchronous computation and combining dependent tasks.

Example:

```
CompletableFuture<String> userFuture =
        CompletableFuture.supplyAsync(() -> {

            // Fetch user information asynchronously.
            return "User details";

        });

CompletableFuture<String> orderFuture =
        CompletableFuture.supplyAsync(() -> {

            // Fetch order information asynchronously.
            return "Order details";

        });

// Wait for both tasks and combine their results.
CompletableFuture<String> result =
        userFuture.thenCombine(orderFuture,
                (user, order) -> user + " : " + order);

// Retrieve the combined result.
System.out.println(result.join());
```

**Follow-up questions to prepare:**

- What happens when one future fails?
- Difference between thenApply and thenCompose?
- Difference between thenCombine and allOf?
- How do you handle exceptions?
- Why should we use a custom thread pool instead of the common pool?
- How do you avoid thread starvation?

## **Core Java practice questions**

1. Explain HashMap resizing.
2. Why is String immutable?
3. Difference between == and equals().
4. How does ConcurrentHashMap work internally in Java 8?
5. Explain fail-fast and fail-safe iterators.
6. Difference between volatile and synchronized.
7. What is the Java Memory Model?
8. Explain happens-before relationships.
9. How does garbage collection work?
10. What causes memory leaks in Java?
11. Explain deadlock and how to prevent it.
12. Difference between Callable and Runnable.
13. What is ThreadLocal?
14. Explain ForkJoinPool.
15. How do virtual threads differ from platform threads?

# **4. Spring Boot and REST API development**

Highest priority

Costco explicitly mentions building microservices from the ground up, API security, performance, testing and integration.

## **Topics to master**

1. Spring IoC and Dependency Injection
2. Bean lifecycle and bean scopes
3. Spring Boot auto-configuration
4. REST controllers and HTTP methods
5. Filters, interceptors and AOP
6. Spring Security
7. OAuth2, JWT and OpenID Connect
8. Spring Data JPA and Hibernate
9. Transaction management
10. Exception handling
11. Unit and integration testing
12. API versioning and documentation

## **Interview questions and detailed answers**

### **Q1. What happens internally when a Spring Boot application starts?**

**Answer:**

When you execute:

```
SpringApplication.run(MyApplication.class, args);
```

The following happens at a high level:

1. SpringApplication is initialized.
2. Application environment and configuration are prepared.
3. Application context is created.
4. Component scanning discovers beans.
5. Auto-configuration evaluates available classes and dependencies.
6. Beans are instantiated and dependencies injected.
7. Embedded web server starts.
8. Application becomes ready to handle requests.

**Follow-up:** What is the difference between @Component, @Service and @Repository?

All three register Spring-managed beans.

- @Component: General-purpose bean.
- @Service: Represents business logic.
- @Repository: Represents persistence logic and supports persistence exception translation.

### **Q2. Explain Spring Bean lifecycle.**

A simplified lifecycle:

```mermaid
flowchart TD
    A["Spring Container Starts"]
    B["Bean Instantiated"]
    C["Dependencies Injected"]
    D["Aware Callbacks"]
    E["BeanPostProcessor Before Initialization"]
    F["Initialization Callbacks"]
    G["BeanPostProcessor After Initialization"]
    H["Bean Ready for Use"]
    I["Container Shutdown"]
    J["Destruction Callbacks"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
```

Important lifecycle methods:

- @PostConstruct: Initialization logic.
- @PreDestroy: Cleanup logic.
- InitializingBean: afterPropertiesSet().
- DisposableBean: destroy().

### **Q3. What happens when a request reaches a Spring Boot REST API?**

This is a very common interview question.

Example:

```
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductService productService;

    // Constructor injection provides the service dependency.
    public ProductController(ProductService productService) {
        this.productService = productService;
    }

    @GetMapping("/{id}")
    public Product getProduct(@PathVariable Long id) {

        // Delegate business logic to the service layer.
        return productService.getProduct(id);
    }
}
```

Request flow:

```mermaid
flowchart TD
    A["Client sends HTTP request"]
    B["Load Balancer / API Gateway"]
    C["Servlet Filter Chain"]
    D["DispatcherServlet"]
    E["HandlerMapping"]
    F["Controller"]
    G["Service"]
    H["Repository"]
    I[("Database")]
    J["HTTP Response"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I

    I --> H
    H --> G
    G --> F
    F --> D
    D --> C
    C --> J
```

Be prepared to explain where authentication, authorization, validation, logging and exception handling occur.

### **Q4. Explain @Transactional.**

@Transactional manages database transactions.

For example:

```
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final InventoryRepository inventoryRepository;

    public OrderService(
            OrderRepository orderRepository,
            InventoryRepository inventoryRepository) {
        this.orderRepository = orderRepository;
        this.inventoryRepository = inventoryRepository;
    }

    @Transactional
    public void placeOrder(Order order) {

        // Save the order within the current transaction.
        orderRepository.save(order);

        // Update inventory within the same transaction.
        inventoryRepository.reduceStock(
                order.getProductId(),
                order.getQuantity()
        );

        // If a qualifying exception occurs, the transaction rolls back.
    }
}
```

Important interview details:

- Spring typically implements transaction management using proxies.
- Default rollback occurs for unchecked exceptions and Errors.
- Checked exceptions do not trigger rollback by default.
- Self-invocation can bypass proxy-based transaction interception.
- Transactions should generally be short-lived.
- A database transaction cannot automatically make an external HTTP call or Kafka publish part of the same atomic transaction.

**Follow-up questions:**

- What is propagation REQUIRED versus REQUIRES_NEW?
- What is isolation level?
- What is dirty read?
- What is non-repeatable read?
- What is phantom read?
- How do you handle a transaction spanning multiple microservices?

### **Q5. Explain JWT authentication.**

JWT stands for JSON Web Token.

A typical JWT contains:

```
Header.Payload.Signature
```

Example authentication flow:

```mermaid
sequenceDiagram
    actor User
    participant Client
    participant Auth as Authentication Service
    participant API as Resource API

    User->>Client: Login credentials
    Client->>Auth: Validate credentials
    Auth-->>Client: Access token (JWT)

    Client->>API: API request + Bearer token
    API->>API: Validate signature and claims

    alt Token is valid
        API-->>Client: Protected resource
        Client-->>User: Display response
    else Token is invalid or expired
        API-->>Client: 401 Unauthorized
        Client-->>User: Request login again
    end
```

Important concepts:

- Authentication establishes who the user is.
- Authorization determines what the user can access.
- JWT signature verification prevents undetected token modification.
- Validate issuer, audience, expiry and allowed algorithms.
- Access tokens should have appropriate lifetimes.
- Refresh tokens need secure storage and rotation/revocation strategies.

**Costco-specific preparation: CIAM**

CIAM means Customer Identity and Access Management.

Prepare:

- Customer registration and login.
- Social login.
- OAuth2 authorization code flow with PKCE.
- OpenID Connect.
- MFA.
- Token refresh and revocation.
- Identity provider integration.
- Account recovery.
- Rate limiting and protection against credential stuffing.

Know the differences between Okta, Auth0, Microsoft Entra External ID, AWS Cognito and Firebase Authentication at an architectural level.

### **Q6. How do you write unit tests in Spring Boot?**

Example using JUnit 5 and Mockito:

```
@ExtendWith(MockitoExtension.class)
class ProductServiceTest {

    @Mock
    private ProductRepository productRepository;

    @InjectMocks
    private ProductService productService;

    @Test
    void shouldReturnProduct() {

        // Create expected product data.
        Product product = new Product(1L, "Laptop");

        // Mock the repository response.
        when(productRepository.findById(1L))
                .thenReturn(Optional.of(product));

        // Execute the actual service method.
        Product result = productService.getProduct(1L);

        // Verify the returned product.
        assertEquals("Laptop", result.getName());

        // Verify repository interaction.
        verify(productRepository).findById(1L);
    }
}
```

Know the differences:

| Testing type     | What it tests                                     |
| ---------------- | ------------------------------------------------- |
| Unit test        | Individual class or method                        |
| Integration test | Multiple components together                      |
| @WebMvcTest      | MVC/controller slice                              |
| @SpringBootTest  | Full Spring application context                   |
| Rest Assured     | HTTP API behavior                                 |
| Testcontainers   | Integration with real infrastructure dependencies |

## **Spring Boot interview questions to practice**

1. @Controller vs @RestController.
2. @Bean vs @Component.
3. @Autowired vs constructor injection.
4. How does Spring Boot auto-configuration work?
5. How does Spring Security filter chain work?
6. How do you secure REST APIs?
7. What happens if a database connection is unavailable?
8. How do you prevent duplicate API requests?
9. How do you implement global exception handling?
10. How do you improve API response time?
11. How do you handle database connection pool exhaustion?
12. How do you implement pagination?
13. How do you manage API backward compatibility?
14. How do you test external service integrations?
15. How do you implement API rate limiting?

# **5. Redis – Distributed caching**

Highest priority

Redis is explicitly required in the Costco job description.

You should understand Redis from both a developer's and system designer's perspective.

## **Topics to master**

- Redis architecture.
- Strings, Hashes, Lists, Sets and Sorted Sets.
- TTL and expiration.
- Cache-aside pattern.
- Write-through and write-behind.
- Cache invalidation.
- Eviction policies.
- Cache stampede.
- Distributed locking.
- Redis persistence.
- Redis replication and Sentinel.
- Redis Cluster.
- Distributed counters and rate limiting.

## **Interview questions and detailed answers**

### **Q1. Why do we use Redis?**

Redis is an in-memory data store.

A traditional database may require disk-based data access, while Redis serves many operations from memory.

Example:

An eCommerce application has 10 million users.

Every time a user opens a product page, we need product information.

Without caching:

```
User → API → Database → Response
```

With Redis:

```
User → API → Redis → Response
                  ↓
             Cache miss
                  ↓
               Database
```

Benefits:

- Reduced database load.
- Lower response latency.
- Improved throughput.
- Distributed caching across application instances.

### **Q2. Explain cache-aside pattern.**

This is one of the most important Redis interview questions.

Suppose we need product 101.

```
public Product getProduct(Long productId) {

    // Create a unique cache key for this product.
    String key = "product:" + productId;

    // First check whether the product exists in Redis.
    Product cachedProduct = redisTemplate.opsForValue()
            .get(key);

    // Return immediately when cache contains the product.
    if (cachedProduct != null) {
        return cachedProduct;
    }

    // Fetch the product from the database on cache miss.
    Product product = productRepository.findById(productId)
            .orElseThrow();

    // Store the product in Redis with a 10-minute TTL.
    redisTemplate.opsForValue()
            .set(key, product, Duration.ofMinutes(10));

    // Return the database result.
    return product;
}
```

**Follow-up: What happens when product information changes?**

You must invalidate or update the corresponding cache entry.

For example:

```
// Update the database first.
productRepository.save(updatedProduct);

// Invalidate the cached product so the next read reloads it.
redisTemplate.delete("product:" + updatedProduct.getId());
```

For production systems, database updates and cache invalidation can fail independently. Consider transactional outbox events, retries and versioning where consistency is important.

### **Q3. What is cache stampede?**

Imagine a popular product has a cached entry.

Thousands of users request it simultaneously.

The cache entry expires.

All those requests experience a cache miss and query the database simultaneously.

This can overload the database.

Solutions:

- Distributed locking or request coalescing.
- Randomized TTL.
- Background refresh.
- Stale-while-revalidate.
- Prewarming popular keys.

### **Q4. Explain Redis distributed locking.**

Suppose two application instances want to process the same order.

A distributed lock can help coordinate access.

Conceptually:

```
SET order:123:lock unique-token NX PX 30000
```

- NX: Only set if the key does not exist.
- PX: Set an expiration in milliseconds.
- Unique token: Identifies the lock owner.

The lock should be released only if the stored token matches the owner's token. Use an atomic compare-and-delete operation.

**Important follow-ups:**

- What happens if the application crashes?
- What happens if the lock expires while the process is still running?
- How do you prevent a stale lock owner from modifying data?
- What is a fencing token?

A Redis lock alone is not a universal guarantee of correctness for critical inventory or payment operations. The underlying database should enforce essential invariants.

### **Q5. How would you implement an API rate limiter using Redis?**

This is an especially relevant topic because we have already discussed designing an API rate limiter and Redis-based implementation.

Consider a rule:

A user can make 100 requests per minute.

One approach is a sliding-window counter.

Redis maintains request timestamps or bucketed counters, depending on the algorithm.

Common approaches:

| Algorithm              | Characteristics                   |
| ---------------------- | --------------------------------- |
| Fixed window           | Simple, can allow boundary bursts |
| Sliding log            | Accurate, higher memory cost      |
| Sliding window counter | Approximation with lower overhead |
| Token bucket           | Allows controlled bursts          |
| Leaky bucket           | Smooths outgoing request rate     |

Be prepared to implement a token bucket using Redis atomic operations or Lua scripting.

## **Redis practical exercises**

1. Start Redis using Docker.
2. Connect using RedisInsight.
3. Store and retrieve product information.
4. Implement cache-aside in Spring Boot.
5. Implement TTL.
6. Simulate cache expiration.
7. Implement rate limiting.
8. Test concurrent requests.
9. Observe Redis memory usage.
10. Test cache invalidation.

# **6. Kafka – Event-driven microservices**

Highest priority

Costco mentions Kafka and GCP Pub/Sub. Both are important to understand.

## **Topics to master**

- Kafka architecture.
- Brokers and topics.
- Partitions.
- Producers and consumers.
- Consumer groups.
- Offset management.
- Replication.
- Message ordering.
- Delivery guarantees.
- Retry and dead-letter topics.
- Idempotent producers.
- Outbox pattern.
- Event-driven architecture.

## **Interview questions and detailed answers**

### **Q1. Why do we use Kafka?**

Kafka is a distributed event streaming platform.

Suppose a customer places an order.

The order service needs to communicate with:

- Inventory service.
- Payment service.
- Notification service.
- Analytics service.

Without asynchronous communication:

```
Order Service
   |
   |---- Inventory Service
   |
   |---- Payment Service
   |
   |---- Notification Service
   |
   |---- Analytics Service
```

The order service may have to wait for multiple downstream services.

With Kafka:

```mermaid
flowchart TD
    A["Order Service"] --> B[("Kafka")]

    B --> C["Inventory Consumer"]
    B --> D["Payment Consumer"]
    B --> E["Notification Consumer"]
    B --> F["Analytics Consumer"]
```

Advantages:

- Loose coupling.
- Asynchronous communication.
- Independent scaling.
- Event replay.
- Improved resilience to temporary downstream failures.

### **Q2. What is a Kafka partition?**

A partition is an ordered sequence of messages within a topic.

Example:

```
Topic: orders

Partition 0:
Order 101 → Order 104 → Order 107

Partition 1:
Order 102 → Order 105 → Order 108

Partition 2:
Order 103 → Order 106 → Order 109
```

Important points:

- Ordering is guaranteed within a partition, not across the entire topic.
- More partitions allow greater parallelism.
- Messages with the same key are generally routed to the same partition using the partitioning strategy.
- A consumer group can process different partitions concurrently.

For an order system, using customerId or orderId as the key may be appropriate depending on which ordering guarantee the business requires.

### **Q3. What is a consumer group?**

A consumer group allows multiple consumers to share the work of consuming a topic.

Example:

```
Topic: orders
Partitions: 3

Consumer Group: inventory-group

Consumer 1 → Partition 0
Consumer 2 → Partition 1
Consumer 3 → Partition 2
```

If we add a fourth consumer, it cannot receive an additional partition while all three partitions are already assigned, unless the assignment changes.

One partition is assigned to at most one consumer in a given consumer group at a time.

### **Q4. Explain at-most-once, at-least-once and exactly-once delivery.**

| Delivery      | Meaning                                                       | Risk                                      |
| ------------- | ------------------------------------------------------------- | ----------------------------------------- |
| At-most-once  | Process zero or one time                                      | Messages can be lost                      |
| At-least-once | Process one or more times                                     | Duplicates possible                       |
| Exactly-once  | Exactly-once processing semantics within supported boundaries | Requires careful configuration and design |

**Important interview scenario:**

A consumer receives an OrderCreated event and successfully updates the database.

However, it crashes before committing the Kafka offset.

When it restarts, the same event may be delivered again.

How do you prevent duplicate processing?

Use idempotency.

Example:

```
@Transactional
public void processOrder(OrderCreatedEvent event) {

    // Check whether this event was already processed.
    if (processedEventRepository.existsById(event.getEventId())) {
        return;
    }

    // Apply the business operation.
    inventoryService.reserve(event.getOrderId());

    // Record the event as processed.
    processedEventRepository.save(
            new ProcessedEvent(event.getEventId())
    );
}
```

The event processing record and business update must commit in the same database transaction. Also enforce uniqueness on eventId.

### **Q5. What is the Outbox Pattern?**

One of the most important distributed systems questions.

Problem:

You need to update a database and publish a Kafka event.

What if the database update succeeds but Kafka publishing fails?

Your database and event stream become inconsistent.

Solution: Transactional Outbox.

```mermaid
flowchart TD
    A["Order API"] --> B["Database Transaction"]

    B --> C["Save Order"]
    B --> D["Save Outbox Event"]

    C --> E[("Database")]
    D --> E

    E --> F["Outbox Publisher / CDC"]

    F --> G[("Kafka")]

    G --> H["Consumers"]
```

The order and outbox event are written in one database transaction.

A separate publisher or CDC process publishes the event to Kafka.

Consumers should still be idempotent because events can be delivered more than once.

### **Q6. What happens if a Kafka consumer fails?**

Possible solutions:

- Retry transient failures.
- Exponential backoff.
- Dead-letter topic for messages that cannot be processed.
- Idempotent consumers.
- Monitoring consumer lag.
- Controlled offset commits.

Understand the difference between retrying a message in place and moving it to a retry topic. In-place retries can block progress on a partition.

## **Kafka practical exercises**

Build a mini eCommerce event-driven system:

1. Order Service publishes OrderCreated.
2. Inventory Service consumes OrderCreated.
3. Payment Service consumes OrderCreated.
4. Notification Service consumes OrderPaid.
5. Implement retry.
6. Implement a dead-letter topic.
7. Implement idempotency.
8. Implement the transactional outbox pattern.

# **7. Microservices and distributed systems**

Highest priority

This is where Costco can differentiate a developer who knows Spring Boot from someone who can design reliable production systems.

## **Topics to master**

| Concept              | What you must understand            |
| -------------------- | ----------------------------------- |
| API Gateway          | Routing, authentication, throttling |
| Service discovery    | Finding service instances           |
| Circuit breaker      | Preventing cascading failures       |
| Retry                | Handling transient failures         |
| Timeout              | Preventing indefinite waits         |
| Bulkhead             | Isolating resource failures         |
| Saga                 | Distributed transactions            |
| Eventual consistency | Asynchronous data consistency       |
| Idempotency          | Safe duplicate request handling     |
| Distributed locking  | Coordinating concurrent operations  |
| CQRS                 | Separating read and write models    |
| Service mesh         | Service-to-service communication    |

## **Interview questions**

### **Q1. What happens when one microservice is down?**

Suppose:

```
Order Service → Payment Service
```

The Payment Service becomes unavailable.

If the Order Service continuously sends requests without timeouts or limits, its threads and connections can become exhausted.

Eventually, the Order Service may also fail.

This is called cascading failure.

Solutions:

1. Configure connection and response timeouts.
2. Use circuit breakers.
3. Apply bounded retries.
4. Use bulkheads.
5. Monitor service health.
6. Use asynchronous processing where appropriate.

### **Q2. Explain the Circuit Breaker pattern.**

It has three major states.

```mermaid
stateDiagram-v2
    [*] --> Closed

    Closed --> Open: Failure threshold reached

    Open --> HalfOpen: Wait duration expires

    HalfOpen --> Closed: Requests succeed

    HalfOpen --> Open: Requests fail
```

- Closed: Requests are allowed.
- Open: Requests are rejected or handled through fallback.
- Half-open: A limited number of test requests are allowed.

Example: If the Payment Service repeatedly fails, the Order Service temporarily stops calling it.

### **Q3. What is the Saga pattern?**

Suppose placing an order requires:

1. Create order.
2. Reserve inventory.
3. Process payment.
4. Confirm order.

These operations span multiple services and databases.

A traditional single database transaction cannot cover them all.

Saga uses a sequence of local transactions and compensating actions.

Example:

| Step | Action            | Compensation                     |
| ---- | ----------------- | -------------------------------- |
| 1    | Create order      | Cancel order                     |
| 2    | Reserve inventory | Release inventory                |
| 3    | Process payment   | Refund payment                   |
| 4    | Confirm order     | Reversal workflow, if applicable |

Two implementation approaches:

- Choreography: Services react to events.
- Orchestration: A central coordinator controls the workflow.

**Interview follow-up:** What if payment succeeds but the order service crashes?

You need durable workflow state, idempotency, retries, reconciliation and compensation. A refund or cancellation should not be assumed to happen automatically.

### **Q4. How do you handle duplicate API requests?**

Consider this scenario:

A customer clicks Place Order twice because the first request takes too long.

Both requests reach the Order Service.

Without protection, two orders might be created.

Solution: Idempotency key.

```
POST /api/orders
Idempotency-Key: customer-123-request-456
```

The server stores the key alongside the request outcome.

If the same request is repeated:

- Return the original response.
- Do not create another order.
- Reject reuse of the same key with a different request payload.

Use a durable database constraint or another atomic storage mechanism to prevent concurrent duplicates.

# **8. System Design – eCommerce architecture**

Very high priority

This is arguably the most important system design area for Costco because its business is international eCommerce.

You should be able to design systems that handle:

- Millions of members.
- Large product catalogs.
- High traffic during promotions.
- Concurrent inventory reservations.
- Payments.
- Global distribution.
- High availability.

## **Design 1: Design an eCommerce Order Management System**

This is the system I recommend mastering first.

### **Step 1: Functional requirements**

- Customer can browse products.
- Customer can add items to cart.
- Customer can place orders.
- System validates inventory.
- System processes payments.
- Customer can track order status.
- Customer receives notifications.

### **Step 2: Non-functional requirements**

- High availability.
- Horizontal scalability.
- Low latency.
- Data consistency.
- Fault tolerance.
- Security.
- Idempotency.
- Observability.

### **Step 3: High-level architecture**

[Designing an E-commerce Platform in 45 Minutes: A Complete System Design Interview Guide](https://images.openai.com/static-rsc-4/NPRJxSE_cIsiPiefcQV2TWyRq8cxqtmpeG1dmZWV-6V1xiSb3-53LKhHdrrd5YmL4Yfp6jgoOo5BKut_3K5fuOq9wEiV7Xmb_jlCSRHE39JefwOvSeYenT0trBczo2VyJUWvtdpvddWW0k-Zp2PjbfaD5t3lWMy5g_SofmAMLUs?purpose=inline)

[designgurus.substack.com](https://designgurus.substack.com/p/designing-an-e-commerce-platform?utm_source=chatgpt.com)

A possible architecture:

```mermaid
flowchart TD
    Client["Web / Mobile Application"]

    Gateway["API Gateway"]
    Auth["Authentication / CIAM"]

    Product["Product Service"]
    Cart["Cart Service"]
    Order["Order Service"]
    Inventory["Inventory Service"]
    Payment["Payment Service"]

    Kafka[("Kafka")]

    Notification["Notification Service"]
    Analytics["Analytics Service"]

    Redis[("Redis Cache")]

    ProductDB[("Product DB")]
    CartDB[("Cart DB")]
    OrderDB[("Order DB")]
    InventoryDB[("Inventory DB")]
    PaymentDB[("Payment DB")]

    Client --> Gateway
    Gateway --> Auth

    Gateway --> Product
    Gateway --> Cart
    Gateway --> Order

    Product --> Redis
    Product --> ProductDB

    Cart --> Redis
    Cart --> CartDB

    Order --> OrderDB
    Order --> Inventory
    Order --> Payment

    Inventory --> InventoryDB
    Payment --> PaymentDB

    Order --> Kafka
    Inventory --> Kafka
    Payment --> Kafka

    Kafka --> Notification
    Kafka --> Analytics
```

### **Step 4: Explain the order placement flow**

Let's say a customer purchases two laptops.

1. Customer submits an order.
2. API Gateway authenticates the request.
3. Order Service validates the request and idempotency key.
4. Order Service creates a pending order.
5. Inventory Service attempts to reserve the requested quantity.
6. Payment Service processes payment.
7. Order becomes confirmed after successful payment and required inventory reservation.
8. Kafka publishes the relevant business events.
9. Notification Service sends order confirmation.

What if payment fails?

- Release reserved inventory.
- Mark order as failed or cancelled.
- Notify the customer.

What if inventory reservation fails?

- Do not proceed with payment.
- Mark order appropriately.
- Inform the customer.

For real-world implementations, the workflow must also handle timeouts where payment outcome is unknown. Reconciliation and payment idempotency become essential.

### **Step 5: Database design**

**Orders table**

| Column       | Type      |
| ------------ | --------- |
| order_id     | UUID      |
| customer_id  | UUID      |
| status       | VARCHAR   |
| total_amount | DECIMAL   |
| created_at   | TIMESTAMP |

**Order Items table**

| Column        | Type    |
| ------------- | ------- |
| order_item_id | UUID    |
| order_id      | UUID    |
| product_id    | UUID    |
| quantity      | INTEGER |
| price         | DECIMAL |

**Inventory table**

| Column             | Type    |
| ------------------ | ------- |
| product_id         | UUID    |
| available_quantity | INTEGER |
| reserved_quantity  | INTEGER |
| warehouse_id       | UUID    |

### **Step 6: Handle concurrent inventory updates**

Suppose a product has only 5 units left.

Two customers simultaneously try to purchase 4 units each.

If both read available quantity as 5, both could attempt to purchase.

A database-level atomic conditional update can prevent overselling:

```
UPDATE inventory
SET available_quantity = available_quantity - 4
WHERE product_id = 101
  AND available_quantity >= 4;
```

Then check the affected row count.

- 1 row updated: reservation succeeded.
- 0 rows updated: insufficient inventory.

This is safer than simply reading the stock and updating it later.

### **Step 7: Discuss scalability**

- Redis for frequently accessed product information.
- CDN for product images and static assets.
- Kafka for asynchronous communication.
- Database indexing for efficient queries.
- Horizontal scaling for stateless services.
- Read replicas for suitable read-heavy workloads.
- Partitioning and sharding when justified by scale.
- Autoscaling based on load and resource metrics.

## **Design 2: Other systems you must prepare**

[A Guide to Rate Limiting Strategies - ByteByteGo Newsletter](https://images.openai.com/static-rsc-4/WCGA0NWhd6MWLrRrJ8c3syOeMmb14FW37Tnm4vXgN_xkjdke75Wiir3zb2AX-d_RrBGEGoXNxuxaxqPm1oV-eSC0Fj1LF0oUZKPYUv5nfPwlVirLNMWXcKnTie4WB2s_WPYqItnMZWQvw2ruY5vPTeFV1L6TEmi30FOkRSCL71k?purpose=inline)

**API Rate Limiter**

Learn token bucket, sliding window, Redis atomicity, distributed counters, throttling and burst handling.

[Amazon-Style E-Commerce System Design: Cart, Orders, Payments, Scalability | by DevLogic - Engineering Thinking | Medium](https://images.openai.com/static-rsc-4/uFZPFaJOVZw9-IFnEUZukt0DIPls_5U5PjfcOSm1yO884jnWic7BnmofjyczdSk88ekHCulhZA0X3kX6tzQNPOZ0rXURZowC8hgfNu5RDReGiDweg2UgFyJrSHaOIC4dyKMNFbtVyc4LDzWZpMIAxGOUA51q0sXSfg3nl572OEM?purpose=inline)

**Shopping Cart**

Learn Redis vs database, cart expiration, concurrent updates, guest carts and user cart merging.

[How Searching a Product on Flipkart / Amazon Actually Works | by Pranshu Vashishth | Medium](https://images.openai.com/static-rsc-4/BHaj49Pe5vO48eJKDl37wAIZPGRpz4wFyxyg52pWCuMmos0HlXuw6qDi-LrPEHXbqd-8bV9Vl0gJaVEw3yzx1JGfKfzMHGPw5uRSce2NQekBgugR7Z2Z-jmvwfwfKVn5XgOyRBm1ekaCZMg4xj0zW1xWH8N5Vbd4KBhyogHwlK8?purpose=inline)

**Product Catalog**

Learn search, indexing, Redis, CDN, pagination, filtering and product updates.

[Inventory Management Software Development: Full 2026 Guide](https://images.openai.com/static-rsc-4/dyrGddvnrQsv6qbbwEPFrcpW-qcGm4Skleb_Osne_DjHBrAUWJYOE7IsLQq6YIhihTTkm-RaTBJEWWeodI_I5xXp5lORTc_HeIVlUdBBnxyiJ8miwduYDYeFQI9MWVatws7XAzHpbJASaMyEJyP8kJWowKu1vGRkcvC6cD79KbY?purpose=inline)

**Inventory Management**

Learn concurrency, reservations, distributed transactions, stock consistency and warehouse allocation.

[Design a real-time transaction processing system for Google Pay. | by Neha Budhiraja | Medium](https://images.openai.com/static-rsc-4/s15GM8OZFhxdjfV5Fiy6Y6-qLFPEveqzzGTWib6I6aaO6aJET6MnoAXZyI5u69zridX95MxspFJQM4x8OTT-1SoPHXtHD1RXI7Gxb4HPljYzIH_uNYTH9NQMJ4R73KAhWyH_LRHsCEIvyBXvWsARIhaMZwc4KXrfBo384zuE0Mk?purpose=inline)

**Payment System**

Learn idempotency, payment state machines, callbacks, retries, reconciliation and refunds.

## **System design questions to practice**

1. Design Amazon/Costco product catalog.
2. Design a shopping cart.
3. Design an order processing system.
4. Design an inventory reservation system.
5. Design an API rate limiter.
6. Design a payment processing system.
7. Design a notification system.
8. Design an authentication service.
9. Design a distributed caching system.
10. Design an event-driven order processing platform.

For each design, be prepared to explain requirements, APIs, data models, architecture, scaling, bottlenecks, failure scenarios and trade-offs.

# **9. DSA – Coding interview preparation**

High priority

Even though this is a backend engineering position, you should prepare DSA because coding rounds often evaluate problem-solving independently of your backend experience.

I recommend mastering patterns rather than memorizing individual solutions.

## **DSA topic roadmap**

| Pattern             | Important problems                             |
| ------------------- | ---------------------------------------------- |
| Arrays              | Two Sum, Product Except Self                   |
| Strings             | Longest Substring Without Repeating Characters |
| HashMap             | Group Anagrams, Top K Frequent                 |
| Two Pointers        | 3Sum, Container With Most Water                |
| Sliding Window      | Minimum Window Substring                       |
| Binary Search       | Search in Rotated Sorted Array                 |
| Stack               | Valid Parentheses, Daily Temperatures          |
| Linked List         | Reverse List, Detect Cycle                     |
| Trees               | Level Order Traversal, Lowest Common Ancestor  |
| Heap                | Kth Largest Element, Top K Frequent            |
| Graphs              | Number of Islands, Course Schedule             |
| Intervals           | Merge Intervals, Meeting Rooms                 |
| Dynamic Programming | Coin Change, House Robber                      |
| Backtracking        | Subsets, Permutations                          |

## **30 problems I would prioritize**

LeetCode problem names – solve in Java.

**DSA progress tracker**

# **0/30**

**1. Arrays and Hashing**

Two Sum

Group Anagrams

Product of Array Except Self

Top K Frequent Elements

Longest Consecutive Sequence

**2. Two Pointers and Sliding Window**

Valid Palindrome

3Sum

Container With Most Water

Longest Substring Without Repeating Characters

Minimum Window Substring

**3. Binary Search and Stack**

Binary Search

Search in Rotated Sorted Array

Valid Parentheses

Daily Temperatures

Largest Rectangle in Histogram

**4. Linked Lists and Trees**

Reverse Linked List

Linked List Cycle

Merge Two Sorted Lists

Binary Tree Level Order Traversal

Lowest Common Ancestor of a Binary Tree

**5. Heap, Graph and Intervals**

Kth Largest Element in an Array

Merge Intervals

Number of Islands

Course Schedule

Rotting Oranges

**6. Dynamic Programming and Backtracking**

Climbing Stairs

House Robber

Coin Change

Subsets

Combination Sum

Reset progress

## **How to solve DSA questions in the interview**

For every problem, follow this structure:

1. Clarify the input and constraints.
2. Explain the brute-force solution.
3. Identify the optimized approach.
4. Explain why the approach works.
5. Write clean Java code.
6. Explain time and space complexity.
7. Test edge cases.

### **Example: Two Sum**

**Question:** Given an integer array and a target, return the indices of two numbers that add up to the target.

Input:

```
nums = [2, 7, 11, 15]
target = 9
```

Output:

```
[0, 1]
```

**Approach: HashMap**

Instead of checking every pair, store previously visited numbers and their indices.

```
public int[] twoSum(int[] nums, int target) {

    // Store each number and its index.
    Map<Integer, Integer> map = new HashMap<>();

    // Traverse the input array once.
    for (int i = 0; i < nums.length; i++) {

        // Calculate the number needed to reach the target.
        int complement = target - nums[i];

        // Check whether the required number was seen earlier.
        if (map.containsKey(complement)) {

            // Return the previous index and current index.
            return new int[]{
                map.get(complement),
                i
            };
        }

        // Store the current number and its index.
        map.put(nums[i], i);
    }

    // Return an empty result if no pair exists.
    return new int[]{};
}
```

**Complexity:**

- Time: O(n), because we traverse the array once.
- Space: O(n), because we store elements in the HashMap.

**Follow-up questions:**

- What if duplicate numbers exist?
- What if multiple valid pairs exist?
- Can you solve it without extra space if the array is sorted?
- What changes if the input is extremely large?

# **10. GCP – Google Cloud Platform**

High priority

The job description explicitly prefers GCP and asks for 4–6 years of public cloud application experience.

You should understand how to deploy and operate a Spring Boot microservice in GCP, not just know the names of cloud services.

## **GCP services to learn**

| GCP service          | Purpose                         | Interview relevance         |
| -------------------- | ------------------------------- | --------------------------- |
| Compute Engine       | Virtual machines                | Infrastructure              |
| GKE                  | Managed Kubernetes              | Container orchestration     |
| Cloud Run            | Serverless containers           | Deploy Spring Boot services |
| Cloud Pub/Sub        | Messaging                       | Event-driven architecture   |
| Cloud SQL            | Managed relational DB           | MySQL/PostgreSQL            |
| Spanner              | Distributed relational database | Global-scale transactions   |
| Firestore            | NoSQL database                  | Document storage            |
| Memorystore          | Managed Redis                   | Distributed caching         |
| Cloud Storage        | Object storage                  | Images and files            |
| Cloud Load Balancing | Traffic distribution            | High availability           |
| Cloud Monitoring     | Metrics and dashboards          | Observability               |
| Cloud Logging        | Centralized logs                | Debugging                   |
| Secret Manager       | Secure secrets                  | Credential management       |
| Artifact Registry    | Container image storage         | CI/CD                       |

## **Interview questions and answers**

### **Q1. How would you deploy a Spring Boot application in GCP?**

One possible architecture:

```mermaid
flowchart TD
    A["Developer pushes code to GitHub"]
    B["GitHub Actions / Jenkins"]
    C["Build Maven application"]
    D["Run JUnit tests"]
    E["Build Docker image"]
    F["Push image to Artifact Registry"]
    G["Deploy to Cloud Run or GKE"]

    H["Load Balancer"]
    I["Spring Boot Service"]
    J[("Cloud SQL / Spanner")]
    K[("Memorystore")]
    L[("Pub/Sub")]
    M["Cloud Logging and Monitoring"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G

    G --> H
    H --> I

    I --> J
    I --> K
    I --> L
    I --> M
```

Explain the deployment pipeline:

1. Developer pushes code to GitHub.
2. CI pipeline compiles the application.
3. Unit and integration tests execute.
4. Docker image is built.
5. Image is pushed to Artifact Registry.
6. New application version is deployed.
7. Health checks validate the deployment.
8. Monitoring checks application health and performance.

### **Q2. What is the difference between Cloud Run and GKE?**

| Cloud Run                                               | GKE                                  |
| ------------------------------------------------------- | ------------------------------------ |
| Managed serverless containers                           | Managed Kubernetes                   |
| Less infrastructure management                          | More infrastructure control          |
| Automatically scales based on configuration and traffic | Kubernetes-based autoscaling         |
| Good for stateless APIs and event-driven workloads      | Good for complex container platforms |
| Less operational overhead                               | More operational flexibility         |

Interview answer:

For a stateless Spring Boot REST API, Cloud Run can be a good choice because it reduces infrastructure management.

For complex microservice environments requiring Kubernetes orchestration, custom networking and advanced deployment controls, GKE may be more appropriate.

### **Q3. What is the difference between Cloud SQL and Spanner?**

**Cloud SQL:**

- Managed relational database.
- Supports familiar SQL engines.
- Suitable for conventional relational workloads.
- Scaling and availability depend on the selected configuration.

**Cloud Spanner:**

- Distributed relational database.
- Supports strong consistency and horizontal scaling.
- Designed for large-scale transactional workloads.
- Provides SQL capabilities and distributed transactions.

A good interview answer should explain that the choice depends on scale, consistency, transaction requirements, operational complexity and cost.

### **Q4. How does Pub/Sub work?**

Pub/Sub is GCP's managed messaging service.

Basic architecture:

```
Publisher
   |
   v
Pub/Sub Topic
   |
   v
Subscription
   |
   v
Subscriber
```

Example:

An Order Service publishes OrderCreated.

Inventory, Notification and Analytics services can independently subscribe to the relevant topic.

Prepare:

- Topics and subscriptions.
- Push vs pull delivery.
- Acknowledgements.
- Redelivery.
- Dead-letter topics.
- Ordering keys.
- Retry policies.
- Duplicate delivery and idempotent consumers.
- Message retention.

### **Q5. How would you choose between Kafka and GCP Pub/Sub?**

| Kafka                                       | GCP Pub/Sub                                    |
| ------------------------------------------- | ---------------------------------------------- |
| Distributed event streaming platform        | Managed messaging service                      |
| Explicit partition and offset model         | Managed subscription and acknowledgement model |
| Strong control over retention and replay    | Managed retention and replay capabilities      |
| More operational control and responsibility | Less infrastructure management                 |
| Consumer groups and partition assignment    | Subscription-based consumption                 |

Don't claim one is universally better. Discuss the operational model, ordering requirements, throughput, retention, ecosystem, cloud integration and cost.

# **11. Performance engineering and observability**

Very high priority

This section is directly mentioned in Costco's job description.

You should be able to answer:

**"Our production API is taking 5 seconds to respond. How would you debug it?"**

A strong answer:

I would not immediately increase the number of application instances. First, I would identify where the latency is occurring.

### **Step 1: Check metrics**

- Request rate.
- Error rate.
- P95 and P99 latency.
- CPU and memory usage.
- Thread pool utilization.
- Database connection pool utilization.

### **Step 2: Check distributed traces**

Use OpenTelemetry and an APM platform to trace a request across microservices.

Example:

```
API Gateway             50 ms
    |
Order Service          100 ms
    |
Inventory Service     350 ms
    |
Database Query        4000 ms
```

The database is the bottleneck.

### **Step 3: Investigate the database**

- Check slow query logs.
- Examine execution plans.
- Check indexes.
- Check lock contention.
- Check connection pool exhaustion.
- Identify N+1 queries.

### **Step 4: Optimize**

Depending on the findings:

- Add appropriate indexes.
- Optimize SQL queries.
- Introduce Redis caching.
- Reduce unnecessary service calls.
- Execute independent operations concurrently.
- Tune connection pools.
- Scale the relevant component if resource saturation is confirmed.

### **Step 5: Validate**

Run load tests before and after optimization.

Measure:

- Throughput.
- Average latency.
- P95 latency.
- P99 latency.
- Error percentage.
- Resource consumption.

## **Performance interview questions**

1. What is the difference between throughput and latency?
2. What is P95 and P99 latency?
3. How do you identify a memory leak?
4. What causes high CPU usage in Java?
5. How do you detect thread starvation?
6. What is connection pool exhaustion?
7. How does database indexing improve performance?
8. What is an N+1 query problem?
9. What is horizontal scaling?
10. What is capacity planning?
11. How do you conduct load testing?
12. What is distributed tracing?
13. How do you optimize JVM garbage collection?
14. What is CDN caching?
15. What is the difference between L1, L2 and distributed caching?

# **12. CI/CD, Docker and Kubernetes**

The job description explicitly mentions GitHub and Jenkins.

## **Topics to prepare**

**Docker**

- Images vs containers.
- Dockerfile.
- Multi-stage builds.
- Container networking.
- Volumes.
- Environment variables.
- Container health checks.

**Kubernetes**

- Pod.
- Deployment.
- Service.
- ConfigMap.
- Secret.
- Ingress.
- Liveness and readiness probes.
- Horizontal Pod Autoscaler.
- Rolling updates.

**CI/CD**

- Build pipeline.
- Unit and integration testing.
- Static code analysis.
- Docker image creation.
- Deployment automation.
- Rollback strategies.

## **Interview question: How do you deploy a new version without downtime?**

A rolling deployment is one possible solution.

1. Existing application instances continue serving traffic.
2. New instances are started.
3. Readiness probes verify that new instances can serve traffic.
4. Traffic is gradually routed to healthy new instances.
5. Old instances are terminated after draining active requests.

Other strategies include blue-green deployment and canary deployment.

Know when each is appropriate.

# **13. Behavioral and leadership interview preparation**

The Costco position asks for at least two years of leading development across multiple geographical locations and time zones.

This means you should prepare leadership examples, not only technical answers.

Use the STAR framework:

- Situation: What was happening?
- Task: What were you responsible for?
- Action: What did you do?
- Result: What measurable improvement happened?

Prepare these questions:

1. Tell me about yourself.
2. Describe a complex microservice you built.
3. Tell me about a production issue you resolved.
4. Describe a performance optimization you implemented.
5. How did you handle disagreements during code reviews?
6. How do you mentor junior engineers?
7. Tell me about a time you missed a deadline.
8. How do you handle multiple competing priorities?
9. Describe a technical decision you made that involved trade-offs.
10. How have you collaborated with engineers in different time zones?
11. How do you ensure code quality?
12. Why do you want to join Costco?

For your answers, emphasize ownership, technical decision-making, measurable outcomes and collaboration.

# **14. Costco-specific mock interview questions**

These are the questions I would use to simulate the technical depth expected from this job description. They are preparation questions, not claims about Costco's actual interview question bank.

**Round 1 – Java and coding**

Technical fundamentals

1. Explain ConcurrentHashMap internals.
2. How do you prevent race conditions?
3. Implement an LRU cache.
4. Explain CompletableFuture.
5. Find the longest substring without repeating characters.
6. How do you diagnose a Java memory leak?

**Round 2 – Spring Boot and microservices**

Backend engineering

1. Design a secure REST API.
2. Explain Spring Security authentication flow.
3. Explain @Transactional internals.
4. How do you handle duplicate API requests?
5. How do you prevent cascading failures?
6. How do you handle communication failures between services?

**Round 3 – Redis and Kafka**

Distributed systems

1. Design distributed API rate limiting.
2. Explain cache stampede.
3. How do you prevent cache inconsistency?
4. Explain Kafka consumer rebalancing.
5. How do you handle duplicate Kafka events?
6. Explain transactional outbox.

**Round 4 – System design**

Architecture

1. Design an eCommerce platform.
2. Design an inventory reservation system.
3. Design a shopping cart.
4. Design a payment processing system.
5. Handle millions of concurrent users.
6. Design a globally distributed product catalog.

**Round 5 – GCP and production engineering**

Cloud and operations

1. Deploy Spring Boot to GCP.
2. Cloud Run vs GKE.
3. Cloud SQL vs Spanner.
4. How do you monitor microservices?
5. Debug an API with high P99 latency.
6. Explain zero-downtime deployments.

# **15. Weekly deliverables and hands-on projects**

Reading concepts is not enough for a senior-level interview. You should build small working implementations.

Here is what you should complete by the end of each week.

| Week | Practical deliverable                         |
| ---- | --------------------------------------------- |
| 1    | Java concurrency examples and 10 DSA problems |
| 2    | Spring Boot CRUD API with security and tests  |
| 3    | Redis caching + Kafka event processing        |
| 4    | Complete eCommerce system design document     |
| 5    | Dockerized Spring Boot deployment on GCP      |
| 6    | 3 coding mocks + 3 system design mocks        |

## **Three projects worth building**

Project 1

**Production-style Order Management Microservice**

Technologies: Java, Spring Boot, PostgreSQL, Redis, Kafka.

Features:

- Create and retrieve orders.
- Idempotent order creation.
- Inventory reservation.
- Payment integration (mock payment provider).
- Kafka event publishing.
- Transactional outbox.
- JUnit and integration tests.

**Interview value:** Demonstrates microservices, transactions, Redis, Kafka and reliability.

Project 2

**Distributed API Rate Limiter**

Technologies: Java, Spring Boot, Redis, Docker.

Features:

- Token bucket algorithm.
- Per-user rate limiting.
- Redis atomic operations.
- Concurrent request handling.
- Configurable limits.
- Rate-limit response headers.

**Interview value:** Demonstrates concurrency, Redis, distributed systems and performance.

Project 3

**Event-Driven eCommerce Platform**

Technologies: Java, Spring Boot, Kafka or GCP Pub/Sub, PostgreSQL.

Features:

- Product service.
- Cart service.
- Order service.
- Inventory service.
- Notification service.
- Saga orchestration.
- Retry and dead-letter handling.

**Interview value:** Demonstrates end-to-end architecture and event-driven microservices.

# **16. Final revision checklist**

Use this as your readiness tracker.

**Interview readiness**

# **0%**

0 of 42 topics completed

**Java**

0/6

HashMap internals

ConcurrentHashMap internals

Multithreading and synchronization

ExecutorService and CompletableFuture

JVM and garbage collection

Java Streams and functional programming

**Spring Boot**

0/6

Spring IoC and bean lifecycle

REST API development

Spring Security and JWT

OAuth2 and OpenID Connect

Transactions and isolation levels

JUnit, Mockito and Rest Assured

**Redis**

0/6

Redis data structures

Cache-aside pattern

TTL and eviction policies

Cache stampede

Distributed locking

Rate limiter implementation

**Kafka**

0/6

Topics and partitions

Consumer groups and offsets

Ordering guarantees

Delivery semantics

Retry and dead-letter topics

Idempotency and outbox pattern

**System Design**

0/6

API Gateway and load balancing

Circuit breaker and Saga

Order management system

Inventory reservation

Shopping cart

Payment processing system

**GCP and Performance**

0/6

Cloud Run and GKE

Cloud SQL and Spanner

Pub/Sub and Memorystore

Docker and Kubernetes

Monitoring and distributed tracing

Load testing and capacity planning

**DSA**

0/6

Arrays and Hashing

Sliding Window and Two Pointers

Binary Search and Stack

Linked Lists and Trees

Graphs and Heaps

Dynamic Programming

Reset checklist

# **17. How I suggest we prepare together**

Rather than giving you hundreds of questions and expecting you to memorize answers, I recommend a structured interview-training approach.

For every topic, I will provide:

1. **Concept explanation:** Start from fundamentals.
2. **Internal working:** Understand what happens behind the scenes.
3. **Code implementation:** Java code with comments explaining each important step.
4. **Real-world scenario:** How the concept is used in production.
5. **Interview questions:** Basic, intermediate and advanced.
6. **Follow-up questions:** The deeper questions an interviewer might ask.
7. **Revision notes:** Short bullet points for quick revision.
8. **Mock interview:** You answer first, and I evaluate your answer.

We can also revisit concepts you've already been exploring, such as Redis-based rate limiting and ConcurrentHashMap, and take them to senior-level interview depth.&#x20;

## **Let's establish your preparation timeline**

I need one important detail before we start the actual lessons.

**1. When is your Costco interview?**

Within 1 week

Within 2 weeks

Within 1 month

Within 6 weeks

Not scheduled yet

**2. How many hours can you prepare daily?**

1 hour

2 hours

3 hours

4+ hours

**3. How would you rate your current Java knowledge?**

Beginner – Need to revise fundamentals

Intermediate – Comfortable with Java and Spring Boot

Advanced – Comfortable with internals and production debugging

Create my personalized study schedule

**My recommendation:** Start with Core Java concurrency and collections, then Spring Boot, then distributed systems. These are the foundations for almost every other technical requirement in Costco's job description.