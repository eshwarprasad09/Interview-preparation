# **System Design: Design an API Rate Limiter Per User**

Let's design a **distributed API rate limiter** that controls how many API requests an individual user can make within a specified time window.

This is a common system design interview question for companies like Google, Uber, Amazon, and Microsoft.

We'll cover the design in the following order:

1. Functional and non-functional requirements
2. API routes
3. Database schema
4. Capacity and traffic estimations
5. High-level architecture
6. Rate-limiting algorithm and request flow
7. Scalability and failure handling

## **1. Requirements**

### **1.1 Functional requirements**

The system should support:

| Requirement            | Description                                               |
| ---------------------- | --------------------------------------------------------- |
| Per-user rate limiting | Limit requests based on user ID                           |
| Configurable limits    | Different users can have different limits                 |
| Time windows           | Support limits per second, minute, or hour                |
| Request validation     | Allow or reject incoming requests                         |
| Rate-limit headers     | Return remaining quota and reset time                     |
| Multiple API routes    | Configure limits independently per endpoint               |
| Plan-based limits      | Free, Pro, and Enterprise users can have different limits |

**Example:**

Suppose we have the following configuration:

| User   | API             | Limit            |
| ------ | --------------- | ---------------- |
| User A | `/api/orders`   | 100 requests/min |
| User A | `/api/products` | 50 requests/min  |
| User B | `/api/orders`   | 500 requests/min |

If User A sends 101 requests to `/api/orders` within one minute, the 101st request should be rejected.

### **1.2 Non-functional requirements**

- **Low latency:** Rate limiting should add minimal latency to API requests.
- **High availability:** The rate limiter should continue working even if individual instances fail.
- **Scalability:** Support millions of users and high request throughput.
- **Consistency:** Requests across different API servers should share the same rate-limit state.
- **Fault tolerance:** Handle Redis or database failures gracefully.
- **Concurrency:** Prevent multiple simultaneous requests from exceeding the configured limit.

### **1.3 Assumptions**

For our initial design:

- Each user is authenticated.
- Every request contains a user ID.
- We use a limit of 100 requests per minute as an example.
- Rate limits are applied per user and API route.
- The rate limiter is shared across all API servers.

## **2. API Routes**

We need two categories of APIs.

### **A. Client-facing API**

These are the actual business APIs that users call.

| Method | Endpoint        | Purpose         |
| ------ | --------------- | --------------- |
| GET    | `/api/orders`   | Fetch orders    |
| POST   | `/api/orders`   | Create an order |
| GET    | `/api/products` | Fetch products  |

The rate limiter executes before the business logic.

Example request:

```
GET /api/orders
Authorization: Bearer <token>
```

Example successful response:

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 99
X-RateLimit-Reset: 1765558800
```

When the limit is exceeded:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

### **B. Admin-facing API**

These APIs allow administrators to configure rate limits.

| Method | Endpoint                  | Purpose                    |
| ------ | ------------------------- | -------------------------- |
| POST   | `/admin/rate-limits`      | Create a rate-limit policy |
| GET    | `/admin/rate-limits/{id}` | Get a policy               |
| PUT    | `/admin/rate-limits/{id}` | Update a policy            |
| DELETE | `/admin/rate-limits/{id}` | Delete a policy            |

Example configuration:

```
{
  "user_id": "user_123",
  "api_route": "/api/orders",
  "limit": 100,
  "window_seconds": 60,
  "algorithm": "TOKEN_BUCKET"
}
```

## **3. Database Schema**

We need to store two types of information:

1. Rate-limit configurations (permanent data).
2. Request counters (temporary, frequently updated data).

**Important design decision:** We should not store every API request in a relational database. That would create unnecessary database load. Instead:

- PostgreSQL: Store rate-limit configurations.
- Redis: Store request counters and temporary rate-limit state.

### **3.1 PostgreSQL schema**

**Table 1: users**

Stores user information and subscription plans.

| Column     | Type      | Description             |
| ---------- | --------- | ----------------------- |
| user_id    | UUID      | Primary key             |
| name       | VARCHAR   | User name               |
| plan       | VARCHAR   | FREE / PRO / ENTERPRISE |
| created_at | TIMESTAMP | Account creation time   |

**Table 2: api_routes**

Stores API route information.

| Column        | Type    | Description     |
| ------------- | ------- | --------------- |
| route_id      | UUID    | Primary key     |
| route_pattern | VARCHAR | `/api/orders`   |
| http_method   | VARCHAR | GET / POST      |
| description   | VARCHAR | API description |

**Table 3: rate_limit_policies**

Stores rate-limit configurations.

| Column         | Type    | Description                              |
| -------------- | ------- | ---------------------------------------- |
| policy_id      | UUID    | Primary key                              |
| user_id        | UUID    | Nullable; null means plan/default policy |
| plan           | VARCHAR | FREE / PRO / ENTERPRISE                  |
| route_id       | UUID    | API route                                |
| max_requests   | INT     | Maximum allowed requests                 |
| window_seconds | INT     | Time window                              |
| algorithm      | VARCHAR | TOKEN_BUCKET / SLIDING_WINDOW            |
| is_active      | BOOLEAN | Whether policy is active                 |

Example records:

| User ID  | Plan | Route         | Max requests | Window |
| -------- | ---- | ------------- | ------------ | ------ |
| NULL     | FREE | `/api/orders` | 100          | 60 sec |
| NULL     | PRO  | `/api/orders` | 500          | 60 sec |
| user_123 | NULL | `/api/orders` | 200          | 60 sec |

Here, `user_123` has a custom policy that overrides the default policy for the Pro plan.

### **3.2 Redis schema**

Redis stores the real-time rate-limit state.

For example:

```
Key:
rate_limit:user_123:GET:/api/orders

Value:
{
    "tokens": 45,
    "last_refill_time": 1765558800
}

TTL:
120 seconds
```

This is an example of a Token Bucket implementation.

Why Redis?

- In-memory operations are extremely fast.
- Supports atomic operations.
- Supports expiration using TTL.
- Can be distributed across multiple application servers.

**Interview point:** PostgreSQL stores the configuration; Redis stores the live counters.

## **4. Capacity and Traffic Estimations**

In system design interviews, always establish assumptions before estimating infrastructure.

Let's assume:

| Parameter                         | Assumption |
| --------------------------------- | ---------- |
| Total registered users            | 10 million |
| Daily active users                | 1 million  |
| Average requests per user per day | 100        |
| Peak traffic multiplier           | 5x         |
| Average rate-limit state size     | 100 bytes  |

### **4.1 Requests per day**

\\[ 1M \times 100 = 100M \\]

Total requests per day:

**100 million requests/day**

### **4.2 Average QPS**

\\[ QPS = \frac{100M}{86400} \\]

\\[ QPS \approx 1157 \\]

Average requests per second: approximately 1,157.

### **4.3 Peak QPS**

Assuming peak traffic is 5 times average traffic:

\\[ Peak\ QPS = 1157 \times 5 \\]

\\[ Peak\ QPS \approx 5785 \\]

We should design for approximately **6,000 requests per second** initially.

### **4.4 Redis memory estimation**

Assume:

- 1 million active users.
- 5 active API routes per user.
- 100 bytes per rate-limit entry.

Number of Redis keys:

\\[ 1M \times 5 = 5M \\]

Memory:

\\[ 5M \times 100 = 500MB \\]

However, 100 bytes is only the logical payload estimate. Actual Redis memory usage is higher because of keys, data structures, object overhead, and allocator overhead.

We should benchmark actual memory consumption and provision additional capacity.

### **4.5 Network and database considerations**

At 6,000 requests/second:

- Every incoming request potentially requires one Redis operation.
- Redis must handle approximately 6,000 rate-limit checks/second.
- PostgreSQL should not be queried for every API request.
- Rate-limit configurations should be cached in application memory or a distributed configuration cache.

**Estimation summary**

| Metric                | Estimate    |
| --------------------- | ----------- |
| Registered users      | 10 million  |
| Daily active users    | 1 million   |
| Requests/day          | 100 million |
| Average QPS           | 1,157       |
| Peak QPS              | \~6,000     |
| Active Redis keys     | 5 million   |
| Logical Redis payload | \~500 MB    |

## **5. High-Level Design**

### **5.1 Architecture**

**Clients**

Mobile apps / Web apps / External consumers

**Load Balancer**

Distributes incoming requests

**API Gateway**

Authentication · Route identification · Rate-limit enforcement

**Redis Cluster**

Live counters / Token buckets

**Configuration Cache**

Rate-limit policies

**API Services**

Order Service · Product Service · Payment Service

**Business Databases**

PostgreSQL — persistent policy configuration

### **5.2 Components explained**

**1. Load Balancer**

- Receives incoming traffic.
- Distributes requests across API Gateway instances.
- Prevents one gateway instance from handling all traffic.

**2. API Gateway**

This is where rate limiting happens.

Responsibilities:

- Authenticate users.
- Extract user ID from the verified authentication context.
- Identify the API route and HTTP method.
- Fetch the user's rate-limit policy.
- Check the user's current request count using Redis.
- Allow or reject the request.

**3. Redis Cluster**

Stores temporary rate-limit state.

For example:

```
rate_limit:user_123:GET:/api/orders
```

All API Gateway instances access shared Redis state.

This is important because imagine:

- Request 1 goes to Gateway A.
- Request 2 goes to Gateway B.
- Request 3 goes to Gateway C.

All three gateways must see the same rate-limit state.

Otherwise, users could bypass limits simply because requests reach different servers.

**4. Configuration Cache**

Stores policies fetched from PostgreSQL.

For example:

```
FREE:
  /api/orders:
    limit: 100
    window: 60

PRO:
  /api/orders:
    limit: 500
    window: 60
```

This avoids querying PostgreSQL on every incoming request.

**5. PostgreSQL**

Stores durable policy configurations.

When an administrator changes a policy:

1. Update PostgreSQL.
2. Publish a configuration-change event.
3. Invalidate or refresh gateway caches.
4. New requests use the updated policy.

## **6. Rate-Limiting Algorithm**

We have several possible algorithms:

| Algorithm              | How it works                                       | Characteristics                    |
| ---------------------- | -------------------------------------------------- | ---------------------------------- |
| Fixed Window           | Counts requests in fixed time intervals            | Simple, but allows boundary bursts |
| Sliding Window Log     | Stores timestamps of requests                      | Accurate, but memory intensive     |
| Sliding Window Counter | Estimates requests using adjacent windows          | Good balance                       |
| Token Bucket           | Tokens refill over time; each request consumes one | Supports controlled bursts         |
| Leaky Bucket           | Processes requests at a controlled rate            | Smooths traffic                    |

**My choice: Token Bucket.**

Why?

- Supports controlled bursts.
- Efficient memory usage.
- Easy to implement atomically in Redis.
- Suitable for high-throughput APIs.

### **6.1 Token Bucket example**

Assume:

- Bucket capacity = 100 tokens.
- Refill rate = 100 tokens per 60 seconds.
- Every incoming request consumes 1 token.

**Token Bucket illustration**

Bucket capacity

**100 tokens**

70 available

30 consumed

1. Request arrives → consume 1 token.
2. If tokens are available → allow request.
3. If no tokens are available → reject request.
4. Tokens refill continuously over time, up to 100.

For example:

- Initially, 100 tokens are available.
- User makes 100 requests quickly.
- All 100 requests are allowed.
- The 101st request is rejected.
- As time passes, tokens become available again.

### **6.2 Redis atomic execution**

We should use a Redis Lua script to perform the following operations atomically:

1. Read the current token count.
2. Calculate how many tokens should be refilled based on elapsed time.
3. Check whether at least one token is available.
4. Consume one token if available.
5. Save the updated token count and timestamp.
6. Set an appropriate TTL.

Why Lua?

Without atomic execution, two concurrent requests could both read the same token count and both consume a token incorrectly.

Redis executes the Lua script atomically, preventing this race condition.

## **7. End-to-End Request Flow**

Let's understand what happens when a user sends an API request.

1. **Client sends request**
   ```
   GET /api/orders
   Authorization: Bearer token
   ```
2. **API Gateway authenticates the user**

   Extracts `user_id = user_123` from the verified token.
3. **Identify the rate-limit policy**

   Gateway checks its configuration cache.
   ```
   user_id: user_123
   route: GET /api/orders
   limit: 100
   window: 60 seconds
   ```
4. **Check Redis**

   Gateway executes the Token Bucket Lua script using the corresponding Redis key.
   ```
   rate_limit:user_123:GET:/api/orders
   ```
5. **Evaluate the result**
   - Token available → Allow request.
   - No token available → Reject request.
6. **Forward request to business service**

   If allowed, the request goes to Order Service.
7. **Return response**

   If allowed, return the business response with rate-limit headers.

   Otherwise, return HTTP 429.

## **8. Important Design Considerations**

These are good follow-up discussion points in a system design interview.

### **8.1 What happens if Redis goes down?**

We need to choose a failure strategy.

| Strategy       | Behavior           | Trade-off                      |
| -------------- | ------------------ | ------------------------------ |
| Fail open      | Allow requests     | Availability over protection   |
| Fail closed    | Reject requests    | Protection over availability   |
| Local fallback | Use local counters | Limits may become inconsistent |

My recommendation:

- For ordinary read APIs, consider fail-open with monitoring and protective traffic controls.
- For expensive or sensitive APIs, consider fail-closed or a carefully designed fallback.
- Make this configurable per API.

### **8.2 How do we handle concurrent requests?**

Suppose a user has only one token remaining.

Two requests arrive simultaneously.

Without atomic operations:

```
Request A reads 1 token
Request B reads 1 token

Request A consumes 1
Request B consumes 1

Both requests are allowed.
```

This violates the rate limit.

Solution: Redis Lua script.

The token check and deduction happen as one atomic operation.

### **8.3 How do we support millions of users?**

Use Redis Cluster.

- Distribute rate-limit keys across Redis nodes.
- Use consistent key construction.
- Expire inactive rate-limit keys.
- Monitor memory and request latency.
- Add shards as traffic increases.

One important consideration: a single user's key is processed by one Redis shard. Extremely high traffic from a single user can therefore create a hot key.

### **8.4 How do we update rate limits?**

Suppose an administrator changes a user's limit from 100 to 500 requests/minute.

We can:

1. Update the policy in PostgreSQL.
2. Publish an event through Kafka or another messaging system.
3. Gateway instances receive the event.
4. Invalidate their cached policy.
5. Subsequent requests use the updated configuration.

### **8.5 How do we identify API routes?**

Avoid using raw URLs as Redis keys.

For example:

```
/api/orders/123
/api/orders/456
/api/orders/789
```

These should all map to the same route:

```
/api/orders/{orderId}
```

Otherwise, users could bypass rate limits by changing the resource ID.

## **9. Final Architecture Summary**

| Component           | Technology                  | Responsibility                          |
| ------------------- | --------------------------- | --------------------------------------- |
| Load Balancer       | Nginx / Cloud Load Balancer | Distribute requests                     |
| API Gateway         | Spring Cloud Gateway / Kong | Authentication and rate limiting        |
| Policy Database     | PostgreSQL                  | Store rate-limit configurations         |
| Distributed Cache   | Redis Cluster               | Store token bucket state                |
| Configuration Cache | Redis / Local Cache         | Cache policies                          |
| Messaging           | Kafka                       | Propagate configuration changes         |
| Monitoring          | Prometheus + Grafana        | Monitor QPS, latency, rejected requests |

## **10. Interview Revision Notes**

**Key decisions to remember**

- **Where does rate limiting happen?** API Gateway.
- **How do we identify users?** Verified user ID from authentication.
- **Where do we store configurations?** PostgreSQL.
- **Where do we store counters?** Redis.
- **Which algorithm do we choose?** Token Bucket.
- **How do we prevent race conditions?** Redis Lua script.
- **How do we scale?** Redis Cluster and horizontally scaled gateways.
- **How do we avoid database load?** Cache configurations.
- **What response indicates limit exceeded?** HTTP 429.
- **What if Redis fails?** Fail-open/fail-closed policy depending on endpoint.

### **Questions an interviewer might ask next**

1. Why did you choose Token Bucket over Sliding Window?
2. How would you implement the Redis Lua script?
3. How would you handle a single user generating 100,000 requests per second?
4. How would you implement rate limiting across multiple regions?
5. How would you support different limits for different subscription plans?
6. How would you prevent users from bypassing rate limits by changing API paths?
7. How would you implement global rate limiting across multiple API gateways?

**My recommendation for interview preparation:** Be particularly comfortable explaining Redis, Token Bucket, atomic Lua execution, and distributed concurrency. These are the most important technical decisions in this design.