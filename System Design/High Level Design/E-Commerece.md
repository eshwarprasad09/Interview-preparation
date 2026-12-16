# **Saga Pattern – E-commerce Order Checkout System**

For an Amazon Lead Software Engineer interview, I would approach this as a **distributed transaction problem involving Order Service, Inventory Service, Payment Service, and Notification Service.**

The important thing is not just explaining Saga. You should demonstrate that you understand:

1. How to maintain consistency across multiple microservices.
2. How to reserve inventory without overselling.
3. What happens when payment succeeds but order confirmation fails.
4. How to recover from partial failures.
5. How to handle duplicate requests and message delivery.
6. How to guarantee that inventory is eventually released or committed.

Let's design it step by step.

## **1. First, understand the problem**

Your business flow is:

1. **User searches items**

   Product Catalog Service returns products and their displayed availability.
2. **User adds items to cart**

   Cart Service stores product IDs and requested quantities.
3. **User checks out**

   Order Service creates a pending order and asks Inventory Service to reserve quantities.
4. **Payment succeeds**

   Payment Service charges the customer.
5. **Order confirmed**

   Order Service confirms the order and Inventory Service commits the reservation.

One important distinction:

**Searching and adding to cart do not guarantee inventory availability.**

Inventory must be validated again during checkout because another customer might purchase the same item.

## **2. Microservices architecture**

I would split the system into these services:

**API Gateway**

**Product Service**

Product catalog

**Cart Service**

Shopping cart

**Order Service**

Order lifecycle

**Inventory Service**

Stock reservation

**Payment Service**

Payment processing

**Notification Service**

Email / SMS

**Message Broker – Kafka**

Asynchronous events between services

Each service owns its database.

For example:

| Service   | Database responsibility           |
| --------- | --------------------------------- |
| Order     | Orders and order status           |
| Inventory | Available and reserved quantities |
| Payment   | Payment transactions              |
| Cart      | User shopping carts               |

We cannot simply use one database transaction across all these services.

That's where Saga comes in.

## **3. What is the Saga Pattern?**

Saga is a design pattern used to manage distributed transactions across multiple microservices.

Instead of one large database transaction, we break the business transaction into multiple local transactions.

Each local transaction:

- Executes inside its own service.
- Commits independently.
- Publishes an event or triggers the next step.
- Has a compensating transaction to undo its business effect if a later step fails.

For your checkout example:

| Step | Forward transaction  | Compensation                           |
| ---- | -------------------- | -------------------------------------- |
| 1    | Create pending order | Cancel order                           |
| 2    | Reserve inventory    | Release inventory                      |
| 3    | Charge payment       | Refund payment                         |
| 4    | Confirm order        | Cancel order, if business rules permit |

**Important:** Compensation is not a database rollback. It is a new business transaction that reverses the previous operation's effect.

For example, if a payment was successfully charged, we cannot roll back that external payment transaction. We issue a refund.

## **4. Which Saga implementation should we use?**

There are two implementations.

### **A. Choreography-based Saga**

Each service publishes events, and other services listen to those events.

There is no central coordinator.

**Order Service**

OrderCreated

**Inventory Service**

InventoryReserved

**Payment Service**

PaymentSuccessful

**Order Service**

OrderConfirmed

Example:

1. Order Service creates an order and publishes `OrderCreated`.
2. Inventory Service listens and reserves inventory.
3. Inventory Service publishes `InventoryReserved`.
4. Payment Service listens and processes payment.
5. Payment Service publishes `PaymentSuccessful`.
6. Order Service listens and confirms the order.

If payment fails, Payment Service publishes `PaymentFailed`.

Inventory Service listens to that event and releases the reserved quantity. Order Service marks the order as cancelled.

**Problem with choreography:**

As the number of services increases, the flow becomes difficult to understand and debug.

You need to understand which service listens to which event and which compensation is triggered.

### **B. Orchestration-based Saga**

A central component called the **Saga Orchestrator** controls the entire transaction.

It knows:

- Which service to invoke.
- What the next step is.
- What to do when a step fails.
- Which compensation to execute.

**Order Saga Orchestrator**

Controls checkout workflow

**Inventory Service**

Reserve / Commit / Release

**Payment Service**

Authorize / Capture / Refund

**Order Service**

Create / Confirm / Cancel

**Notification Service**

Send confirmation

The orchestrator coordinates the services using commands and events.

**My recommendation for your interview: Orchestration-based Saga.**

Why?

- Checkout is a critical business transaction.
- The workflow has clear sequential dependencies.
- Compensation logic needs to be centrally managed.
- Debugging and monitoring are easier.
- We can persist the Saga's current state and recover after a service crash.

## **5. Design the actual checkout workflow**

Let's take a concrete example.

A user wants to buy:

| Product | Requested quantity |
| ------- | ------------------ |
| iPhone  | 2                  |
| AirPods | 1                  |

Inventory currently has:

| Product | Available | Reserved |
| ------- | --------- | -------- |
| iPhone  | 10        | 0        |
| AirPods | 5         | 0        |

The user clicks Checkout.

### **Step 1: Create a pending order**

Order Service creates:

```
orderId = ORD123
status = PENDING
totalAmount = 150000
```

It also creates a Saga record:

```
sagaId = SAGA123
orderId = ORD123
status = STARTED
currentStep = CREATE_ORDER
```

### **Step 2: Reserve inventory**

Order Saga Orchestrator sends:

```
{
  "sagaId": "SAGA123",
  "orderId": "ORD123",
  "items": [
    {
      "productId": "IPHONE",
      "quantity": 2
    },
    {
      "productId": "AIRPODS",
      "quantity": 1
    }
  ]
}
```

Inventory Service checks availability and reserves quantities.

The inventory operation should be atomic within the Inventory Service database.

For example:

```
UPDATE inventory
SET available_quantity = available_quantity - 2,
    reserved_quantity = reserved_quantity + 2
WHERE product_id = 'IPHONE'
  AND available_quantity >= 2;
```

Check the number of affected rows.

- 1 row updated: Reservation succeeded.
- 0 rows updated: Insufficient inventory.

Do the same for AirPods, within one local database transaction covering all requested items.

Updated inventory:

| Product | Available | Reserved |
| ------- | --------- | -------- |
| iPhone  | 8         | 2        |
| AirPods | 4         | 1        |

Notice something important:

**We have not sold the items yet. We have only reserved them.**

Inventory Service returns `InventoryReserved`.

If inventory is insufficient, it returns `InventoryReservationFailed`.

The Saga then cancels the pending order.

### **Step 3: Process payment**

Once inventory is reserved, the orchestrator calls Payment Service.

Ideally, use two-stage payment processing:

1. Authorize the payment.
2. Capture the payment.

Authorization checks whether the payment can be made and places a hold on the customer's payment method. Capture actually charges the customer.

For example:

```
{
  "sagaId": "SAGA123",
  "orderId": "ORD123",
  "amount": 150000,
  "currency": "INR",
  "idempotencyKey": "SAGA123-PAYMENT"
}
```

Payment Service processes the payment.

If authorization fails:

- Release reserved inventory.
- Cancel the order.
- Mark Saga as failed.

If authorization succeeds, continue.

### **Step 4: Commit inventory**

Now that we have a reservation and payment authorization, Inventory Service commits the reservation.

For example:

| Product | Available | Reserved | Sold |
| ------- | --------- | -------- | ---- |
| iPhone  | 8         | 0        | 2    |
| AirPods | 4         | 0        | 1    |

The inventory is now committed to this order.

### **Step 5: Capture payment**

Payment Service captures the authorized payment.

If capture succeeds, the payment is marked as successful.

If capture fails, the orchestrator must not simply mark the order as confirmed. It must retry or execute the appropriate recovery and compensation logic.

### **Step 6: Confirm order**

Order Service updates:

```
orderId = ORD123
status = CONFIRMED
paymentStatus = PAID
inventoryStatus = COMMITTED
```

The orchestrator marks the Saga as `COMPLETED`.

Finally, publish `OrderConfirmed` to Notification Service.

Successful flow

1. Order created – PENDING
2. Inventory reserved
3. Payment authorized
4. Inventory committed
5. Payment captured
6. Order confirmed
7. Notification sent asynchronously

This ordering is slightly more sophisticated than simply charging first and updating inventory later. It reduces the chance of charging a customer when inventory cannot be committed.

One caveat: once inventory is committed, a payment capture failure requires a recovery strategy. We cannot assume that every compensation will succeed immediately.

## **6. What happens when something fails?**

This is probably the most important part of your Amazon interview.

You should explain the failure scenarios, not just the happy path.

### **Scenario A: Inventory reservation fails**

Suppose:

- iPhone quantity requested = 2.
- Available iPhone quantity = 1.

Inventory Service returns `InventoryReservationFailed`.

Saga action:

| Service   | Action              |
| --------- | ------------------- |
| Inventory | No reservation made |
| Payment   | Not invoked         |
| Order     | Mark CANCELLED      |
| Saga      | Mark FAILED         |

No payment was made.

### **Scenario B: Payment authorization fails**

Suppose inventory reservation succeeds, but the bank declines the payment.

Saga compensation:

1. Release reserved inventory.
2. Mark order as CANCELLED.
3. Mark Saga as FAILED.

Inventory returns to its original state.

### **Scenario C: Payment succeeds, but order confirmation fails**

This is an important distributed systems scenario.

Suppose:

1. Inventory reservation succeeds.
2. Payment authorization succeeds.
3. Inventory commit succeeds.
4. Payment capture succeeds.
5. Order Service database is temporarily unavailable.

What happens?

We should not refund immediately just because Order Service is unavailable.

The Saga remains in a recoverable state.

For example:

```
Saga Status = IN_PROGRESS
Current Step = CONFIRM_ORDER
Payment Status = CAPTURED
Inventory Status = COMMITTED
```

The orchestrator retries order confirmation.

Because the order confirmation operation is idempotent, retrying it will not create another order or cause duplicate side effects.

Once Order Service recovers, the order becomes CONFIRMED.

### **Scenario D: Payment captured, but inventory commit fails**

Suppose:

1. Inventory reserved successfully.
2. Payment authorized successfully.
3. Inventory commit fails because of an unexpected database or service failure.
4. Payment has not yet been captured.

First, retry the inventory commit if the failure is transient.

If inventory commit cannot succeed:

1. Void the payment authorization.
2. Release the inventory reservation.
3. Cancel the order.
4. Mark the Saga as FAILED.

### **Scenario E: Payment capture succeeds, but inventory commit fails**

This can happen if you choose the alternative ordering of capturing payment before committing inventory.

In that case:

1. Retry inventory commit.
2. If permanently unsuccessful, issue a refund.
3. Release any remaining reservation.
4. Cancel the order.

This is why the ordering of operations matters.

**Interview takeaway:** Every forward operation must have a defined failure and recovery strategy.

## **7. How do we implement idempotency?**

This is another very important Amazon interview topic.

Imagine the user clicks Checkout twice because the application is slow.

Orchestration sends two checkout requests.

Without idempotency, we could:

- Create two orders.
- Reserve inventory twice.
- Charge the customer twice.

We need to prevent that.

### **A. API-level idempotency**

When the client calls:

```
POST /checkout
Idempotency-Key: checkout-user123-abc
```

Order Service stores the key in a database.

Example table:

**idempotency_records**

| idempotency_key      | order_id | status    |
| -------------------- | -------- | --------- |
| checkout-user123-abc | ORD123   | COMPLETED |

When the same request comes again:

1. Check whether the idempotency key exists.
2. If it exists, return the previously created order/result.
3. Otherwise, create a new order and persist the key.

Use a unique database constraint on `idempotency_key`.

Also store a request hash. If the same key is reused with different checkout data, reject it rather than returning an unrelated previous result.

### **B. Inventory-level idempotency**

Suppose the orchestrator sends:

```
{
  "sagaId": "SAGA123",
  "operation": "RESERVE_INVENTORY"
}
```

Inventory Service receives the request twice because Kafka delivers messages at least once.

We need to ensure inventory is reserved only once.

Create an inventory reservation table:

**inventory_reservations**

| reservation_id | saga_id | status   |
| -------------- | ------- | -------- |
| RES123         | SAGA123 | RESERVED |

Put a unique constraint on the logical operation, such as:

```
UNIQUE(saga_id, operation_type)
```

When Inventory Service receives a duplicate request:

- Check whether the reservation operation already exists.
- If it exists and succeeded, return its previous result.
- Do not decrement inventory again.

### **C. Payment-level idempotency**

Payment Service should also receive an idempotency key.

```
SAGA123-PAYMENT-CAPTURE
```

If the same capture request arrives multiple times, Payment Service must not charge the customer again.

For external payment gateways, pass the same idempotency key to the payment provider if supported.

Do not generate a new key for every retry.

### **Important interview point**

Idempotency must exist at every service boundary, not only at the API Gateway.

| Service            | Idempotency protection   |
| ------------------ | ------------------------ |
| Order              | Checkout idempotency key |
| Inventory          | Saga ID + operation      |
| Payment            | Payment operation key    |
| Order confirmation | Order ID + transition    |
| Notification       | Event ID                 |

## **8. What if Kafka delivers the same message multiple times?**

Kafka generally provides at-least-once delivery in typical consumer configurations.

For example:

1. Inventory Service processes `ReserveInventory`.
2. It updates the database.
3. It crashes before acknowledging the Kafka message.
4. Kafka delivers the message again.

If we don't handle this, inventory could be deducted twice.

We can implement the **Inbox Pattern**.

Create a table:

```
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMP
);
```

When consuming an event:

```
@Transactional
public void handleReserveInventory(ReserveInventory event) {

    // Check whether this event was already processed.
    if (processedEventRepository.existsById(event.eventId())) {
        return;
    }

    // Reserve inventory using an atomic database operation.
    inventoryRepository.reserve(event.items());

    // Record that the event has been processed.
    processedEventRepository.save(
        new ProcessedEvent(event.eventId())
    );
}
```

The inventory update and processed-event insert must happen in the **same database transaction**.

Otherwise, we can have another failure:

- Inventory is updated.
- Application crashes before recording the event.
- Event is redelivered.
- Inventory is updated again.

With the same transaction, both operations commit or roll back together.

For production, also ensure the event ID and operation-level idempotency constraints protect against logically duplicate commands that have different event IDs.

## **9. What if a service commits its database transaction but fails to publish the Kafka event?**

This is another excellent Lead Engineer-level question.

Consider:

1. Inventory Service successfully reserves stock.
2. Inventory database transaction commits.
3. Application crashes before publishing `InventoryReserved`.
4. Orchestrator never receives the event.

Now inventory is reserved, but the Saga doesn't know it.

We solve this using the **Transactional Outbox Pattern**.

Instead of directly publishing to Kafka, Inventory Service writes two records in one database transaction:

1. Update inventory.
2. Insert an event into the outbox table.

Example:

```
BEGIN;

-- Reserve inventory.
UPDATE inventory
SET available_quantity = available_quantity - 2,
    reserved_quantity = reserved_quantity + 2
WHERE product_id = 'IPHONE'
  AND available_quantity >= 2;

-- Store the event in the same database transaction.
INSERT INTO outbox_events (
    event_id,
    aggregate_id,
    event_type,
    payload,
    status
)
VALUES (
    'EVT123',
    'SAGA123',
    'InventoryReserved',
    '{"orderId":"ORD123"}',
    'PENDING'
);

COMMIT;
```

A separate background publisher or CDC-based process reads the outbox table and publishes events to Kafka.

After successful publication, the event is marked as published.

Even if the publisher crashes after publishing but before marking the event as published, it may publish again. That is why consumers still need idempotency.

**Transactional Outbox**

**Inventory DB**

Inventory update

**Outbox Table**

Event stored

Both changes commit atomically in one local transaction.

**Outbox Publisher / CDC**

**Kafka**

## **10. How do we prevent inventory from being held forever?**

Imagine:

1. Customer checks out.
2. Inventory is reserved.
3. Payment Service becomes unavailable.
4. Saga gets stuck.

If we don't handle this, inventory might remain reserved forever.

We need **reservation expiry (TTL)**.

For example:

```
reservationId = RES123
orderId = ORD123
status = RESERVED
expiresAt = 2026-12-16T20:05:00
```

Suppose the reservation expires after 10 minutes.

A background job periodically checks expired reservations.

```
SELECT *
FROM inventory_reservations
WHERE status = 'RESERVED'
  AND expires_at < CURRENT_TIMESTAMP;
```

For each expired reservation:

1. Check the Saga state.
2. If payment is still pending and the reservation is no longer needed, release inventory.
3. Notify the orchestrator about expiration.
4. Cancel or recover the order according to its current payment state.

**Important:** Expiration must be coordinated with the Saga. A reservation must not be released while payment capture or inventory commitment is concurrently succeeding.

Use conditional state transitions and database transactions to prevent this race.

For example:

```
UPDATE inventory_reservations
SET status = 'EXPIRED'
WHERE reservation_id = 'RES123'
  AND status = 'RESERVED'
  AND expires_at < CURRENT_TIMESTAMP;
```

Only the process that successfully changes the reservation state can release its quantity.

## **11. Complete Saga state machine**

At the Lead Engineer level, I would explicitly maintain Saga states.

**STARTED**

**INVENTORY_RESERVED**

**PAYMENT_AUTHORIZED**

**INVENTORY_COMMITTED**

**PAYMENT_CAPTURED**

COMPLETED

**ORDER_CONFIRMED**

**Failure path**

**COMPENSATING**

Void authorization / release inventory / refund if captured

**FAILED / CANCELLED**

A possible Saga database:

```
CREATE TABLE order_saga (
    saga_id VARCHAR(100) PRIMARY KEY,
    order_id VARCHAR(100) NOT NULL,
    status VARCHAR(50) NOT NULL,
    current_step VARCHAR(100),
    retry_count INT DEFAULT 0,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

Persist every important state transition.

Why?

Imagine the Saga Orchestrator crashes after payment authorization.

When it restarts, it reads the Saga record and resumes from the last successfully completed step instead of starting checkout from scratch.

Also, use:

- Exponential backoff for transient failures.
- Dead-letter queues for repeatedly failing messages.
- Monitoring and alerts for stuck Sagas.
- A reconciliation process to compare order, inventory and payment states.
- Manual intervention for failures that cannot be automatically compensated.

## **12. Final architecture**

Here is how I would present the overall design in an interview.

[Designing an E-Commerce System like Amazon That Actually Works | by Khushboo Kumari | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/IbARU721ENBQMD1wUEVWSLGi0NZ1X-gsK7AiKHjAYH8KM37AUaLVMvIl53hPws_OdJQGIZMXaULwds0UEr0xt378f47swJ0V3OPmjothuoMXpauRxSkpHSIae9AuYS8uIdNfbTc-8q5zxDlduvdDOUYl42MR9HuBaRzt4aXuccs?purpose=inline)

[medium.com](https://medium.com/%40k.khusi431/designing-an-e-commerce-system-like-amazon-that-actually-works-7f72143fcbe2?utm_source=chatgpt.com)

```
                  CLIENT
                    |
                    v
                API GATEWAY
                    |
                    v
                ORDER SERVICE
                    |
                    v
             SAGA ORCHESTRATOR
                    |
          +---------+----------+
          |         |          |
          v         v          v
      INVENTORY   PAYMENT    ORDER
       SERVICE    SERVICE   SERVICE
          |         |          |
          v         v          v
      INVENTORY  PAYMENT     ORDER
       DATABASE  DATABASE   DATABASE
          |
          v
      OUTBOX TABLE
          |
          v
         KAFKA
          |
          v
    EVENT CONSUMERS
```

In a production implementation, the orchestrator itself should have durable storage for Saga state and its outgoing commands. It should also use an outbox or equivalent reliable messaging mechanism.

## **13. Important interview questions you should be prepared for**

| Interview question                                       | What you should explain                                                          |
| -------------------------------------------------------- | -------------------------------------------------------------------------------- |
| What if payment succeeds but Order Service fails?        | Retry order confirmation; don't immediately refund.                              |
| What if the same checkout request arrives twice?         | API idempotency key and unique constraint.                                       |
| What if Kafka delivers the same event twice?             | Inbox pattern and idempotent consumer.                                           |
| What if DB commits but Kafka publishing fails?           | Transactional Outbox.                                                            |
| What if inventory is unavailable?                        | Reject reservation and cancel pending order.                                     |
| What if payment fails?                                   | Release reserved inventory.                                                      |
| What if payment is captured but order fails permanently? | Refund and reconcile.                                                            |
| What if the orchestrator crashes?                        | Persisted Saga state and recovery.                                               |
| What if inventory is reserved forever?                   | TTL and coordinated expiration.                                                  |
| Can Saga provide ACID transactions across services?      | No. It provides eventual consistency using local transactions and compensations. |
| Can Kafka guarantee exactly-once business execution?     | No. Use idempotency and transactional processing at service boundaries.          |

## **14. How I would explain this in an Amazon interview**

Here is a concise interview-ready answer:

> I would implement checkout using an orchestration-based Saga pattern because checkout involves multiple independent services and requires coordinated failure handling.
>
> When a customer checks out, Order Service creates a pending order and starts a Saga.
>
> The orchestrator first asks Inventory Service to reserve the requested quantities. Inventory performs an atomic conditional update to ensure we don't oversell.
>
> Once inventory is reserved, the orchestrator asks Payment Service to authorize the payment. After successful authorization, inventory is committed, payment is captured, and the order is confirmed.
>
> If any operation fails, the Saga executes compensating transactions. For example, if payment authorization fails, we release the inventory reservation and cancel the order. If payment capture succeeds but order confirmation fails permanently, we retry confirmation first and issue a refund if the order ultimately cannot be completed.
>
> To handle duplicate requests, I would implement idempotency keys at the API and individual service levels.
>
> Since Kafka provides at-least-once delivery in our design, I would use an Inbox Pattern to prevent duplicate event processing and a Transactional Outbox Pattern to guarantee reliable event publication after database commits.
>
> I would also persist Saga state, implement retry mechanisms, reservation expiry, dead-letter queues, and reconciliation jobs to recover from failures and maintain eventual consistency.

## **15. My recommendation for your preparation**

For a Lead Software Engineer interview, don't stop at understanding the definition of Saga.

I would prioritize these concepts:

**Priority 1 – Must understand**

Critical

- Saga orchestration vs choreography
- Forward transactions vs compensating transactions
- Inventory reservation vs inventory commitment
- Idempotency and duplicate requests

  **Priority 2 – Production readiness**

  Important
- Transactional Outbox
- Inbox Pattern
- Kafka retries and duplicate delivery
- Saga recovery and state persistence

  **Priority 3 – Lead-level depth**

  Advanced
- Reservation expiry and race conditions
- Payment authorization vs capture
- Reconciliation and stuck Saga recovery
- Observability and operational failure handling

**One particularly important follow-up:** Be ready to explain what happens if two customers simultaneously try to purchase the last available iPhone. The answer should involve atomic conditional inventory updates, database transactions, and reservation idempotency.

That is where you can demonstrate that you understand the actual distributed system, rather than just the Saga definition.