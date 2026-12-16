# E-commerce Checkout: Saga Pattern Notes

## Orchestration first, then Choreography

> **Interview scenario**
>
> A customer adds multiple products to a cart and clicks **Checkout**.
> The system must: 1. Validate stock for every requested SKU. 2. Reserve
> stock so another checkout cannot consume it. 3. Process payment. 4.
> Commit the inventory reservation. 5. Confirm the order. 6. Handle
> duplicate requests/events, failures, timeouts, and concurrent
> checkouts safely.

These notes use PostgreSQL-style SQL. The same design applies to other
relational databases with syntax adjustments.

------------------------------------------------------------------------

# Part 1 --- Saga with Orchestration

## 1. What is orchestration?

A **Saga Orchestrator** is a coordinator that controls the workflow.

-   The orchestrator knows the sequence of steps.
-   It sends a command to one service and waits for its result.
-   It decides which step runs next.
-   If a step fails, it invokes compensating actions for previously
    completed steps.
-   Saga progress is persisted so the workflow can recover after a
    process crash.

A Saga is **not** one distributed database transaction. Each service
commits its own local database transaction. Compensation is a business
operation, not a database rollback across services.

### High-level flow

``` mermaid
flowchart TD
    A[Checkout API] --> B[Create PENDING order]
    B --> C[Persist Saga STARTED]
    C --> D[Reserve all inventory]
    D --> E{Reservation successful?}
    E -- No --> X[Reject / cancel order]
    E -- Yes --> F[Authorize payment]
    F --> G{Payment authorized?}
    G -- No --> H[Release inventory]
    H --> I[Cancel order and fail Saga]
    G -- Yes --> J[Commit inventory reservation]
    J --> K{Inventory committed?}
    K -- No --> L[Void payment authorization]
    L --> M[Release reservation if still held]
    M --> N[Fail Saga]
    K -- Yes --> O[Capture payment]
    O --> P{Capture successful?}
    P -- No --> Q[Retry / reconcile payment]
    Q --> R[If permanently failed: refund or reverse inventory allocation]
    P -- Yes --> S[Mark order CONFIRMED]
    S --> T[Saga COMPLETED]
```

### Recommended business sequence

For a payment provider that supports separate **authorization** and
**capture**:

1.  Create a `PENDING` order.
2.  Reserve inventory.
3.  Authorize payment (validate/freeze the payment amount; do not
    capture yet).
4.  Commit inventory reservation.
5.  Capture payment.
6.  Mark order `CONFIRMED`.

This is a design choice, not a universal mandatory sequence. It avoids
capturing money before stock has been committed. The system must still
handle the case where capture succeeds but the response is lost.

If the payment provider only supports immediate charge, the workflow
needs a refund compensation when a later critical step fails.

## 2. Service responsibilities

  -----------------------------------------------------------------------
  Service                 Owns                    Responsibility
  ----------------------- ----------------------- -----------------------
  Checkout / Order        Order DB                Accept checkout, create
                                                  pending order, expose
                                                  order status

  Saga Orchestrator       Saga DB                 Drive steps, persist
                                                  progress, retry, invoke
                                                  compensation

  Inventory               Inventory DB            Atomically reserve,
                                                  commit, and release
                                                  stock

  Payment                 Payment DB              Authorize, capture,
                                                  void, refund;
                                                  deduplicate payment
                                                  operations

  Notification            Notification DB         Send confirmation after
                                                  order is confirmed
  -----------------------------------------------------------------------

Each service owns its database. Do not update another service's tables
directly.

## 3. State machines

### Order states

``` text
PENDING
  ├── CONFIRMED
  └── CANCELLED
```

You may use intermediate states such as `PAYMENT_AUTHORIZED` or
`PROCESSING` if they are useful to the business and support team.

### Saga states

``` text
STARTED
  -> INVENTORY_RESERVED
  -> PAYMENT_AUTHORIZED
  -> INVENTORY_COMMITTED
  -> PAYMENT_CAPTURED
  -> COMPLETED

Failure path:
  -> COMPENSATING
  -> FAILED
```

Persist the current state and completed steps. Do not keep the only copy
of Saga progress in application memory.

### Inventory reservation states

``` text
RESERVED -> COMMITTED
    |
    +----> RELEASED
    |
    +----> EXPIRED
```

Only one terminal transition should win. A reservation must not be both
committed and released.

### Payment states

``` text
INITIATED -> AUTHORIZED -> CAPTURED
                    |
                    +----> VOIDED

CAPTURED -> REFUNDED
```

A refund is not the same as voiding an authorization: - **Void**: cancel
an authorization that has not been captured. - **Refund**: return money
after capture.

------------------------------------------------------------------------

## 4. Database table structures

The tables below are grouped by service/database ownership. In a real
microservice deployment, these can be separate databases. The SQL is
presented together for learning.

### 4.1 Order service tables

``` sql
CREATE TABLE orders (
    order_id            UUID PRIMARY KEY,
    customer_id         UUID NOT NULL,
    idempotency_key     VARCHAR(120) NOT NULL,
    request_hash        VARCHAR(64) NOT NULL,
    status              VARCHAR(30) NOT NULL,
    total_amount        NUMERIC(12, 2) NOT NULL,
    currency            CHAR(3) NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_orders_customer_idempotency
        UNIQUE (customer_id, idempotency_key),

    CONSTRAINT ck_orders_status
        CHECK (status IN ('PENDING', 'CONFIRMED', 'CANCELLED'))
);

CREATE TABLE order_items (
    order_item_id       UUID PRIMARY KEY,
    order_id            UUID NOT NULL REFERENCES orders(order_id),
    product_id          UUID NOT NULL,
    sku                 VARCHAR(100) NOT NULL,
    quantity            INTEGER NOT NULL CHECK (quantity > 0),
    unit_price          NUMERIC(12, 2) NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_order_items_order_id ON order_items(order_id);
```

Notes: - `idempotency_key` is supplied by the client for a checkout
attempt. - `request_hash` is a hash of the canonical checkout payload. -
If the same key is submitted with the same payload, return the existing
order/result. - If the same key is submitted with a different payload,
reject it (typically HTTP 409). - Store the price used for this order in
`order_items`; do not rely on a later catalog price to reconstruct the
order.

### 4.2 Saga orchestrator tables

``` sql
CREATE TABLE sagas (
    saga_id             UUID PRIMARY KEY,
    order_id            UUID NOT NULL UNIQUE,
    saga_type           VARCHAR(60) NOT NULL,
    status              VARCHAR(30) NOT NULL,
    current_step        VARCHAR(60),
    last_error_code     VARCHAR(100),
    last_error_message  TEXT,
    version             BIGINT NOT NULL DEFAULT 0,
    started_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT ck_sagas_status
        CHECK (status IN (
            'STARTED',
            'IN_PROGRESS',
            'COMPENSATING',
            'COMPLETED',
            'FAILED'
        ))
);

CREATE TABLE saga_steps (
    saga_step_id        UUID PRIMARY KEY,
    saga_id             UUID NOT NULL REFERENCES sagas(saga_id),
    step_name           VARCHAR(60) NOT NULL,
    step_status         VARCHAR(30) NOT NULL,
    attempt_count       INTEGER NOT NULL DEFAULT 0,
    idempotency_key     VARCHAR(160) NOT NULL,
    request_payload     JSONB,
    result_payload      JSONB,
    last_error          TEXT,
    started_at          TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_saga_step UNIQUE (saga_id, step_name),
    CONSTRAINT uq_saga_step_idempotency UNIQUE (idempotency_key)
);

CREATE INDEX idx_sagas_status_updated
    ON sagas(status, updated_at);
```

Why persist steps? - The orchestrator can crash after a remote service
succeeds but before it records success. - On restart, it can inspect the
step and safely retry with the same idempotency key. - Operators can see
which Saga is stuck and which compensation is pending.

The `version` column can be used for optimistic locking when multiple
orchestrator workers may try to update the same Saga.

### 4.3 Inventory service tables

``` sql
CREATE TABLE inventory (
    product_id              UUID PRIMARY KEY,
    sku                     VARCHAR(100) NOT NULL UNIQUE,
    available_quantity      INTEGER NOT NULL CHECK (available_quantity >= 0),
    reserved_quantity       INTEGER NOT NULL DEFAULT 0
                                CHECK (reserved_quantity >= 0),
    committed_quantity      INTEGER NOT NULL DEFAULT 0
                                CHECK (committed_quantity >= 0),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE inventory_reservations (
    reservation_id      UUID PRIMARY KEY,
    saga_id             UUID NOT NULL,
    order_id            UUID NOT NULL,
    status              VARCHAR(20) NOT NULL,
    expires_at          TIMESTAMPTZ NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_inventory_reservation_saga UNIQUE (saga_id),
    CONSTRAINT ck_inventory_reservation_status
        CHECK (status IN ('RESERVED', 'COMMITTED', 'RELEASED', 'EXPIRED'))
);

CREATE TABLE inventory_reservation_items (
    reservation_item_id UUID PRIMARY KEY,
    reservation_id      UUID NOT NULL
                            REFERENCES inventory_reservations(reservation_id),
    product_id          UUID NOT NULL,
    quantity            INTEGER NOT NULL CHECK (quantity > 0),

    CONSTRAINT uq_reservation_product UNIQUE (reservation_id, product_id)
);

CREATE INDEX idx_reservations_expiry
    ON inventory_reservations(status, expires_at);
```

`available_quantity` is stock that a new checkout can reserve.
`reserved_quantity` is held for active checkouts. `committed_quantity`
is stock allocated to completed orders (whether it represents sold stock
or an audit counter depends on the inventory accounting model).

### 4.4 Payment service tables

``` sql
CREATE TABLE payments (
    payment_id          UUID PRIMARY KEY,
    order_id            UUID NOT NULL UNIQUE,
    saga_id             UUID NOT NULL UNIQUE,
    status              VARCHAR(30) NOT NULL,
    amount              NUMERIC(12, 2) NOT NULL,
    currency            CHAR(3) NOT NULL,
    provider_reference  VARCHAR(160),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT ck_payment_status
        CHECK (status IN (
            'INITIATED',
            'AUTHORIZED',
            'CAPTURED',
            'VOIDED',
            'REFUNDED',
            'FAILED'
        ))
);

CREATE TABLE payment_operations (
    payment_operation_id UUID PRIMARY KEY,
    payment_id           UUID NOT NULL REFERENCES payments(payment_id),
    operation_type       VARCHAR(30) NOT NULL,
    idempotency_key      VARCHAR(160) NOT NULL UNIQUE,
    status               VARCHAR(30) NOT NULL,
    provider_reference   VARCHAR(160),
    response_payload     JSONB,
    created_at           TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at           TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_payment_operation
        UNIQUE (payment_id, operation_type)
);
```

In a production system, you may need multiple capture/refund attempts or
partial refunds. Adjust the uniqueness rules to match the provider and
business semantics.

### 4.5 Inbox and outbox tables

Use an outbox in a service that must atomically update its database and
publish an event.

``` sql
CREATE TABLE outbox_events (
    event_id            UUID PRIMARY KEY,
    aggregate_id        UUID NOT NULL,
    event_type          VARCHAR(120) NOT NULL,
    payload             JSONB NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at        TIMESTAMPTZ,
    publish_attempts    INTEGER NOT NULL DEFAULT 0
);

CREATE INDEX idx_outbox_unpublished
    ON outbox_events(created_at)
    WHERE published_at IS NULL;
```

Consumers can use an inbox / processed-events table:

``` sql
CREATE TABLE processed_events (
    event_id            UUID PRIMARY KEY,
    consumer_name       VARCHAR(120) NOT NULL,
    processed_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT uq_consumer_event UNIQUE (consumer_name, event_id)
);
```

The consumer should insert the event ID and perform its local business
update in the **same database transaction**. If the event ID already
exists, it is a duplicate and should not repeat the business operation.

------------------------------------------------------------------------

## 5. Checkout API and idempotency

Example request:

``` http
POST /checkout
Idempotency-Key: checkout-7f21...
Content-Type: application/json
```

``` json
{
  "items": [
    { "productId": "product-uuid-1", "quantity": 2 },
    { "productId": "product-uuid-2", "quantity": 1 }
  ],
  "paymentMethodToken": "provider-token"
}
```

### Checkout idempotency rules

1.  Client generates one idempotency key per logical checkout attempt.
2.  Server canonicalizes the request and calculates `request_hash`.
3.  Server inserts the order with a unique
    `(customer_id, idempotency_key)`.
4.  If the key already exists:
    -   Same hash: return the existing order and its current status.
    -   Different hash: reject with conflict.
5.  Do not create a second Saga for the same order.

Example insert:

``` sql
INSERT INTO orders (
    order_id, customer_id, idempotency_key, request_hash,
    status, total_amount, currency
)
VALUES (
    :orderId, :customerId, :idempotencyKey, :requestHash,
    'PENDING', :totalAmount, :currency
)
ON CONFLICT (customer_id, idempotency_key) DO NOTHING;
```

After this statement, load the row by `(customer_id, idempotency_key)`
and compare `request_hash`. Do not assume that `DO NOTHING` means the
new request is identical.

------------------------------------------------------------------------

## 6. Inventory reservation: the concurrency-critical part

### The race condition

Suppose SKU-A has one unit available.

-   Customer A requests one unit.
-   Customer B requests one unit.
-   Both requests read `available_quantity = 1`.
-   Both then try to reserve it.

A separate `SELECT` followed by an unconditional `UPDATE` is unsafe.
Both requests may see the same old value.

### Correct approach: atomic conditional update

``` sql
UPDATE inventory
SET available_quantity = available_quantity - :quantity,
    reserved_quantity  = reserved_quantity + :quantity,
    updated_at         = NOW()
WHERE product_id = :productId
  AND available_quantity >= :quantity;
```

Then check the affected row count: - `1 row updated`: reservation
succeeded for that SKU. - `0 rows updated`: SKU does not exist or there
is insufficient stock.

The condition and decrement are one atomic database operation.
Concurrent updates to the same row are serialized by the database; the
second transaction re-evaluates the condition against the latest row
version.

### Multiple items: all-or-nothing reservation

For a normal single order, a simple policy is **all-or-nothing**: -
Reserve every SKU. - If any SKU cannot be reserved, roll back the entire
Inventory DB transaction. - Do not proceed to payment. - Return
unavailable SKUs and current available quantities to the client. - Keep
the cart so the customer can edit quantities and retry.

Pseudocode:

``` text
BEGIN INVENTORY DB TRANSACTION

1. Check whether this sagaId already has a reservation.
   - If yes, return the existing reservation result.

2. Sort product IDs into a deterministic order.
   - Reduces deadlock risk when different checkouts reserve overlapping SKUs.

3. For each requested SKU:
   - Run the atomic conditional UPDATE.
   - If affected row count is 0:
       ROLLBACK the transaction.
       Return INSUFFICIENT_STOCK.

4. Insert inventory_reservations row.
5. Insert inventory_reservation_items rows.
6. Insert InventoryReserved event into the outbox.

COMMIT
```

Example SQL for one item:

``` sql
BEGIN;

UPDATE inventory
SET available_quantity = available_quantity - 2,
    reserved_quantity = reserved_quantity + 2,
    updated_at = NOW()
WHERE product_id = '00000000-0000-0000-0000-000000000001'
  AND available_quantity >= 2;

-- Application checks that exactly one row was updated.
-- If not, ROLLBACK and report insufficient stock.

COMMIT;
```

For multiple SKUs, execute all conditional updates and reservation
inserts in the same transaction. If any update fails, roll back all
earlier updates in that transaction.

**Important:** The example above is a single-SKU illustration. In
application code, use bound parameters and check every affected-row
count before committing.

### Why sort product IDs?

Consider: - Transaction A locks SKU-1, then waits for SKU-2. -
Transaction B locks SKU-2, then waits for SKU-1.

This can form a deadlock. If all transactions lock/update SKU rows in
the same deterministic order, the risk is reduced. Still handle database
deadlock errors by retrying the whole local transaction with bounded
backoff.

### Reservation idempotency

The inventory operation must be idempotent by logical operation key, for
example:

``` text
reserve:{sagaId}
commit:{sagaId}
release:{sagaId}
```

A duplicate `ReserveInventory` command must return the existing
reservation outcome. It must not decrement stock a second time.

Use the unique constraint on `inventory_reservations.saga_id` plus
transaction-safe application logic. A duplicate-key exception should
cause the service to load and return the existing reservation, not to
perform another decrement.

------------------------------------------------------------------------

## 7. Inventory commit and release queries

### Commit reservation

Only a currently reserved reservation can be committed.

``` sql
BEGIN;

UPDATE inventory_reservations
SET status = 'COMMITTED',
    updated_at = NOW()
WHERE saga_id = :sagaId
  AND status = 'RESERVED'
RETURNING reservation_id;
```

If no row is returned: - Load the existing reservation. - If it is
already `COMMITTED`, return success (idempotent retry). - If it is
`RELEASED` or `EXPIRED`, do not commit it. - If it does not exist,
report the appropriate error.

If the status transition succeeds, move quantities for every reservation
item:

``` sql
UPDATE inventory i
SET reserved_quantity = i.reserved_quantity - ri.quantity,
    committed_quantity = i.committed_quantity + ri.quantity,
    updated_at = NOW()
FROM inventory_reservation_items ri
WHERE ri.reservation_id = :reservationId
  AND i.product_id = ri.product_id;
```

Insert an `InventoryCommitted` outbox event in the same transaction,
then commit.

**Implementation note:** The reservation status transition, inventory
quantity changes, and outbox insert must be in one Inventory DB
transaction. If any part fails, roll back all of them. Lock/update rows
in a deterministic product order where practical.

### Release reservation (compensation)

``` sql
BEGIN;

UPDATE inventory_reservations
SET status = 'RELEASED',
    updated_at = NOW()
WHERE saga_id = :sagaId
  AND status = 'RESERVED'
RETURNING reservation_id;
```

Only if this returns a reservation ID, restore quantities:

``` sql
UPDATE inventory i
SET available_quantity = i.available_quantity + ri.quantity,
    reserved_quantity = i.reserved_quantity - ri.quantity,
    updated_at = NOW()
FROM inventory_reservation_items ri
WHERE ri.reservation_id = :reservationId
  AND i.product_id = ri.product_id;
```

Insert an outbox event such as `InventoryReleased`, then commit.

If no row is returned: - `RELEASED` or `EXPIRED`: treat the release as
already completed. - `COMMITTED`: do not blindly release; this is a
different business operation and may require a return/restock
workflow. - Missing reservation: investigate or return a not-found
result.

The state transition and quantity update must be in the same local
transaction. This prevents two concurrent release attempts from adding
stock twice.

------------------------------------------------------------------------

## 8. Orchestrator execution logic

Simplified pseudocode:

``` java
public void executeCheckout(UUID sagaId) {
    // Load the durable Saga record; never rely only on in-memory state.
    Saga saga = sagaRepository.findById(sagaId);

    try {
        // Step 1: Reserve all requested inventory.
        // The command uses a stable key such as "reserve:{sagaId}".
        inventoryClient.reserve(sagaId, saga.getOrderId());

        // Persist progress only after the Inventory service confirms success.
        sagaRepository.markStepCompleted(sagaId, "RESERVE_INVENTORY");

        // Step 2: Authorize payment, not capture it yet.
        // Use a stable payment idempotency key.
        paymentClient.authorize(sagaId, saga.getOrderId());

        // Persist successful authorization.
        sagaRepository.markStepCompleted(sagaId, "AUTHORIZE_PAYMENT");

        // Step 3: Commit the stock reservation.
        inventoryClient.commit(sagaId);

        // Persist inventory commitment.
        sagaRepository.markStepCompleted(sagaId, "COMMIT_INVENTORY");

        // Step 4: Capture the authorized payment.
        paymentClient.capture(sagaId);

        // Persist payment capture.
        sagaRepository.markStepCompleted(sagaId, "CAPTURE_PAYMENT");

        // Step 5: Confirm the order only after critical steps succeed.
        orderClient.confirm(saga.getOrderId());

        // Mark the Saga completed.
        sagaRepository.markCompleted(sagaId);

    } catch (InsufficientStockException ex) {
        // Reservation failed atomically; no payment should have been authorized.
        orderClient.cancel(saga.getOrderId(), "INSUFFICIENT_STOCK");
        sagaRepository.markFailed(sagaId, "INSUFFICIENT_STOCK");

    } catch (PaymentAuthorizationException ex) {
        // Payment authorization failed after stock was reserved.
        // Release is a compensating business operation.
        sagaRepository.markCompensating(sagaId);
        retryCompensation(() -> inventoryClient.release(sagaId));
        orderClient.cancel(saga.getOrderId(), "PAYMENT_AUTHORIZATION_FAILED");
        sagaRepository.markFailed(sagaId, "PAYMENT_AUTHORIZATION_FAILED");

    } catch (InventoryCommitException ex) {
        // Authorization exists, but inventory commit failed.
        // First retry/reconcile the inventory operation safely.
        // If it cannot be completed, void the authorization and release
        // the reservation only if it is still in RESERVED state.
        sagaRepository.markCompensating(sagaId);
        retryOrReconcileInventoryCommit(sagaId);

        if (inventoryCommitPermanentlyFailed(sagaId)) {
            retryCompensation(() -> paymentClient.voidAuthorization(sagaId));
            retryCompensation(() -> inventoryClient.release(sagaId));
            orderClient.cancel(saga.getOrderId(), "INVENTORY_COMMIT_FAILED");
            sagaRepository.markFailed(sagaId, "INVENTORY_COMMIT_FAILED");
        }

    } catch (PaymentCaptureException ex) {
        // A capture failure may be definitive or ambiguous.
        // Query the payment provider using the same provider reference/key.
        // Do not assume that a timeout means the customer was not charged.
        reconcileCaptureBeforeCompensating(sagaId);
    }
}
```

This is teaching pseudocode, not production-ready exception handling. In
production: - Persist each step's state before/after remote calls with
recoverable semantics. - Use stable idempotency keys for every
command. - Distinguish a definitive business failure from a
timeout/unknown outcome. - Retry transient failures with bounded
exponential backoff and jitter. - Resume incomplete Sagas from persisted
state. - Make compensations idempotent. - Do not mark the Saga `FAILED`
while required compensation is still pending; keep it `COMPENSATING`. -
Use a worker/queue to retry failed compensations and alert on
long-running Sagas.

### Important: the remote-call / local-record crash window

Example: 1. Orchestrator sends `ReserveInventory`. 2. Inventory reserves
stock and commits its DB transaction. 3. The response is lost. 4.
Orchestrator crashes before recording `INVENTORY_RESERVED`.

After restart, the orchestrator may send the command again. This is why
the Inventory service must deduplicate `reserve:{sagaId}` and return the
existing reservation rather than reserve twice.

------------------------------------------------------------------------

## 9. Failure handling matrix --- orchestration

  -----------------------------------------------------------------------
  Failure point           What may already have   Orchestrator action
                          happened?               
  ----------------------- ----------------------- -----------------------
  Order creation fails    No Saga should proceed  Return error; retry
                                                  safely if transient

  Inventory reservation   Inventory transaction   Cancel/reject pending
  reports insufficient    rolled back             order; do not call
  stock                                           payment

  Inventory reservation   Reservation may have    Query/retry with same
  times out               succeeded               `reserve:{sagaId}` key

  Payment authorization   Inventory is reserved   Release inventory;
  fails definitively                              cancel order

  Payment authorization   Provider may have       Query provider by same
  times out               authorized              key/reference before
                                                  retry or void

  Inventory commit fails  Payment is authorized;  Retry/reconcile commit;
                          stock may still be      if permanently
                          reserved                impossible, void
                                                  authorization and
                                                  release only if still
                                                  reserved

  Payment capture fails   Inventory may be        Retry according to
  definitively            committed               policy; if permanently
                                                  failed, reverse
                                                  inventory allocation
                                                  through an explicit
                                                  business operation

  Payment capture times   Customer may already be Query provider before
  out                     charged                 retry/refund; never
                                                  infer failure from
                                                  timeout alone

  Order confirmation      Payment may be captured Retry confirmation
  fails                   and inventory committed idempotently; do not
                                                  immediately refund for
                                                  a temporary
                                                  order-service outage

  Orchestrator crashes    Any previous remote     Reload Saga and step
                          step may have succeeded records;
                                                  retry/reconcile using
                                                  the same idempotency
                                                  keys

  Compensation fails      Some resources may      Keep Saga
                          remain held/authorized  `COMPENSATING`; retry
                                                  and alert; do not
                                                  pretend it is fully
                                                  rolled back
  -----------------------------------------------------------------------

### Timeout is not the same as failure

A timeout means the caller does not know the outcome.

For example, a payment capture request may have reached the provider and
charged the customer, but the response may have been lost.

Correct handling: 1. Keep the operation in an
`UNKNOWN`/pending-reconciliation state. 2. Query the provider using its
reference or idempotency key. 3. If captured, record capture success. 4.
If not captured, retry using the same idempotency key if supported. 5.
Refund only when you have established that a charge occurred and the
business flow requires reversal.

------------------------------------------------------------------------

## 10. Concurrency and correctness checklist

### A. Two customers competing for the last item

Use the atomic conditional update:

``` sql
UPDATE inventory
SET available_quantity = available_quantity - :qty,
    reserved_quantity = reserved_quantity + :qty
WHERE product_id = :productId
  AND available_quantity >= :qty;
```

Only one transaction can successfully claim the last unit. Check
affected rows.

### B. Same customer clicks Checkout twice

-   Require a client idempotency key.
-   Unique constraint: `(customer_id, idempotency_key)`.
-   Return the existing order/Saga for a repeated request.
-   Compare request hashes to reject reuse of the same key with a
    different payload.

### C. Kafka delivers the same event twice

-   Use a stable `event_id`.
-   Consumer inserts `(consumer_name, event_id)` into
    `processed_events`.
-   Insert and business update happen in the same local DB transaction.
-   Also enforce operation-level idempotency (`reserve:{sagaId}`,
    `capture:{sagaId}`), because two different event IDs can represent
    the same logical command.

### D. Two orchestrator workers pick the same Saga

Use optimistic locking or a claim/lease.

Optimistic locking example:

``` sql
UPDATE sagas
SET current_step = :newStep,
    version = version + 1,
    updated_at = NOW()
WHERE saga_id = :sagaId
  AND version = :expectedVersion;
```

If affected rows = 0, another worker changed the Saga. Reload and do not
blindly continue.

A worker lease can also be used:

``` sql
-- Example fields to add to sagas:
-- claimed_by VARCHAR(120), lease_until TIMESTAMPTZ

UPDATE sagas
SET claimed_by = :workerId,
    lease_until = NOW() + INTERVAL '30 seconds'
WHERE saga_id = :sagaId
  AND (lease_until IS NULL OR lease_until < NOW());
```

In real code, ensure the claim is atomic and verify the affected row
count.

### E. Reservation expires while payment is processing

Reservations should have a TTL, for example 10 minutes. A background
worker finds expired reservations, but it must not release a reservation
that has just been committed.

Use a conditional state transition:

``` sql
UPDATE inventory_reservations
SET status = 'EXPIRED',
    updated_at = NOW()
WHERE reservation_id = :reservationId
  AND status = 'RESERVED'
  AND expires_at < NOW()
RETURNING reservation_id;
```

Only if this returns a row should the worker restore the reserved
quantity to available quantity, in the same Inventory DB transaction.

Commit and expiry compete on the same reservation state: - If commit
changes `RESERVED` to `COMMITTED` first, expiry updates zero rows. - If
expiry changes `RESERVED` to `EXPIRED` first, commit updates zero
rows. - The losing operation must inspect the current state and return
the correct result.

Do not let an expiry worker release stock based only on a stale read.

### F. Deadlocks

-   Update multiple SKU rows in deterministic product-ID order.
-   Keep local DB transactions short.
-   Do not make network calls while holding inventory row locks.
-   Retry deadlock/serialization failures with bounded backoff and
    jitter.
-   Never retry a non-idempotent business operation without an
    idempotency key.

### G. Transactional outbox

The service should commit its business update and event record together:

``` text
BEGIN local DB transaction
  update inventory/reservation
  insert outbox event
COMMIT

Publisher reads unpublished outbox rows and publishes to Kafka.
Publisher marks rows as published.
```

If the publisher crashes after Kafka accepts the event but before
`published_at` is updated, it may publish the event again. Consumers
must therefore be idempotent.

------------------------------------------------------------------------

## 11. What if only some cart items are available?

There are two valid business policies.

### Policy A --- All-or-nothing (recommended default for a single order)

Example cart: - SKU-A: request 2, available 2 - SKU-B: request 3,
available 1 - SKU-C: request 1, available 5

Result: - Reservation transaction tries all SKUs. - SKU-B cannot be
reserved. - The entire Inventory DB transaction rolls back. - SKU-A and
SKU-C remain available. - No payment authorization is attempted. - Order
is rejected/cancelled (or remains editable as a checkout draft,
depending on product design). - API returns SKU-B's available quantity
so the UI can ask the customer to edit the cart.

### Policy B --- Partial checkout

-   Reserve only the available items.
-   Return unavailable items to the user.
-   Ask the user to confirm the modified order and total.
-   Process payment only after the user accepts the modified order.

Do not silently reduce quantities and charge the customer without
confirmation.

------------------------------------------------------------------------

## 12. Operational and interview points

-   Persist Saga state and step history.
-   Use idempotency at API, service-operation, and event-consumer
    levels.
-   Use transactional outbox for reliable event publication.
-   Use inbox/deduplication for event consumption.
-   Retry transient errors; do not retry definitive business failures
    forever.
-   Use exponential backoff with jitter and a maximum attempt policy.
-   Put poison messages into a DLQ and provide replay tooling.
-   Monitor Sagas stuck in `STARTED`, `IN_PROGRESS`, or `COMPENSATING`.
-   Reconcile Order, Inventory, and Payment states periodically.
-   Alert when a reservation is held too long or a payment is in an
    unknown state.
-   Provide an operator/manual repair path for irreconcilable cases.
-   Keep customer-facing order state understandable: `PROCESSING`,
    `CONFIRMED`, or `CANCELLED`, rather than exposing every internal
    Saga step.

### One-minute interview explanation

> I would use an orchestrated Saga for checkout. The order service
> creates a pending order and a durable Saga record. The orchestrator
> first asks Inventory to reserve all SKUs atomically in one local
> transaction. If any SKU is unavailable, the inventory transaction
> rolls back and payment is not attempted. If reservation succeeds, the
> orchestrator authorizes payment, commits the reservation, captures
> payment, and finally confirms the order. If a later step fails, the
> orchestrator invokes compensating business operations such as
> releasing stock or voiding an authorization. Every command has a
> stable idempotency key, Saga progress is persisted, and the services
> use an outbox/inbox pattern for reliable event delivery. Atomic
> conditional inventory updates prevent two customers from reserving the
> last unit. Timeouts are treated as unknown outcomes and reconciled
> with the downstream service rather than assumed to be failures.

------------------------------------------------------------------------

# Part 2 --- Saga with Choreography

## 13. What is choreography?

In choreography, there is **no central Saga orchestrator** deciding the
next step.

-   A service completes its local transaction.
-   It publishes an event describing what happened.
-   Other services subscribe to events and decide what action to take.
-   Each participating service owns its reaction to success/failure
    events.
-   Compensation is triggered by events, not by a central coordinator
    calling every service.

### High-level success flow

``` mermaid
flowchart TD
    A[Checkout API] --> B[Order Service creates PENDING order]
    B --> C[Publish OrderCreated]
    C --> D[Inventory consumes OrderCreated]
    D --> E{Can reserve all items?}
    E -- No --> F[Publish InventoryReservationFailed]
    F --> G[Order consumes failure and cancels order]
    E -- Yes --> H[Reserve stock and publish InventoryReserved]
    H --> I[Payment consumes InventoryReserved]
    I --> J{Payment authorized?}
    J -- No --> K[Publish PaymentAuthorizationFailed]
    K --> L[Inventory consumes failure and releases stock]
    K --> M[Order consumes failure and cancels order]
    J -- Yes --> N[Publish PaymentAuthorized]
    N --> O[Inventory consumes PaymentAuthorized and commits reservation]
    O --> P[Publish InventoryCommitted]
    P --> Q[Payment consumes InventoryCommitted and captures payment]
    Q --> R{Capture succeeded?}
    R -- No --> S[Publish PaymentCaptureFailed]
    S --> T[Start recovery / reversal workflow]
    R -- Yes --> U[Publish PaymentCaptured]
    U --> V[Order consumes PaymentCaptured and confirms order]
    V --> W[Publish OrderConfirmed]
    W --> X[Notification consumes OrderConfirmed]
```

This is a conceptual event flow. The exact ordering of inventory
commitment and payment capture is a business/design decision. The key
characteristic is that services react to events without a central
coordinator.

## 14. Choreography event sequence

  ------------------------------------------------------------------------------
  Event                          Producer                Consumers / action
  ------------------------------ ----------------------- -----------------------
  `OrderCreated`                 Order                   Inventory attempts
                                                         all-or-nothing
                                                         reservation

  `InventoryReserved`            Inventory               Payment authorizes
                                                         payment

  `InventoryReservationFailed`   Inventory               Order cancels/rejects
                                                         order

  `PaymentAuthorized`            Payment                 Inventory commits
                                                         reservation

  `PaymentAuthorizationFailed`   Payment                 Inventory releases
                                                         reservation; Order
                                                         cancels

  `InventoryCommitted`           Inventory               Payment captures
                                                         payment

  `PaymentCaptured`              Payment                 Order confirms order

  `PaymentCaptureFailed`         Payment                 Recovery workflow
                                                         reconciles payment and
                                                         inventory

  `OrderConfirmed`               Order                   Notification sends
                                                         confirmation
  ------------------------------------------------------------------------------

A choreography design needs a clear event contract and ownership rule
for every transition.

## 15. Choreography database requirements

The business tables are mostly the same as in orchestration: - Order
service: `orders`, `order_items`. - Inventory service: `inventory`,
`inventory_reservations`, `inventory_reservation_items`. - Payment
service: `payments`, `payment_operations`.

The key difference is that there is no central orchestrator database
controlling the Saga steps. Each service stores its own local state and
event-processing history.

Each participating service should have:

``` sql
CREATE TABLE processed_events (
    event_id            UUID NOT NULL,
    consumer_name       VARCHAR(120) NOT NULL,
    processed_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (consumer_name, event_id)
);

CREATE TABLE outbox_events (
    event_id            UUID PRIMARY KEY,
    aggregate_id        UUID NOT NULL,
    event_type          VARCHAR(120) NOT NULL,
    payload             JSONB NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at        TIMESTAMPTZ,
    publish_attempts    INTEGER NOT NULL DEFAULT 0
);
```

A service may also keep a local workflow/status table if it needs to
track its own processing. Avoid recreating a hidden central orchestrator
spread across services.

### Event envelope example

``` json
{
  "eventId": "event-uuid",
  "eventType": "InventoryReserved",
  "eventVersion": 1,
  "occurredAt": "2026-12-16T10:00:00Z",
  "sagaId": "saga-uuid",
  "orderId": "order-uuid",
  "correlationId": "request-uuid",
  "payload": {
    "reservationId": "reservation-uuid",
    "items": [
      { "productId": "product-uuid-1", "quantity": 2 }
    ]
  }
}
```

Important fields: - `eventId`: deduplicates delivery. - `eventType` and
`eventVersion`: identify the contract version. - `sagaId`: correlates
all events for the checkout. - `orderId`: identifies the business
order. - `correlationId`: helps trace a request across services. -
`occurredAt`: event time; do not use it as the only ordering guarantee.

## 16. Choreography: service responsibilities

### Order service

On checkout: 1. Validate request and idempotency key. 2. Create
`PENDING` order and order items. 3. Insert `OrderCreated` into its
outbox in the same DB transaction. 4. Outbox publisher sends event to
Kafka.

On `InventoryReservationFailed` or `PaymentAuthorizationFailed`: 1.
Deduplicate event. 2. Transition order from `PENDING` to `CANCELLED` if
allowed. 3. Commit the event receipt and order update in one
transaction.

On `PaymentCaptured`: 1. Deduplicate event. 2. Transition order to
`CONFIRMED` if the expected prior state is satisfied. 3. Insert
`OrderConfirmed` into outbox in the same transaction.

### Inventory service

On `OrderCreated`: 1. Deduplicate event. 2. Reserve all order items
atomically. 3. If successful, insert `InventoryReserved` into outbox. 4.
If stock is insufficient, roll back the reservation transaction and
publish `InventoryReservationFailed` in a separate successful
transaction that records the failure outcome.

On `PaymentAuthorizationFailed`: 1. Deduplicate event. 2. Release the
reservation for the matching `sagaId`. 3. Publish `InventoryReleased`.

On `PaymentAuthorized`: 1. Deduplicate event. 2. Commit the reservation
if it is still `RESERVED`. 3. Publish `InventoryCommitted`.

### Payment service

On `InventoryReserved`: 1. Deduplicate event. 2. Authorize payment with
provider idempotency key based on `sagaId`. 3. Publish
`PaymentAuthorized` or `PaymentAuthorizationFailed`.

On `InventoryCommitted`: 1. Deduplicate event. 2. Capture payment using
a stable provider idempotency key. 3. Publish `PaymentCaptured` or a
failure/unknown-outcome event.

Payment timeouts still require provider reconciliation. Do not publish a
definitive failure merely because the HTTP call timed out.

------------------------------------------------------------------------

## 17. Choreography consumer transaction pattern

A consumer should atomically record event processing and update its own
database.

Conceptual pseudocode:

``` text
BEGIN LOCAL DATABASE TRANSACTION

1. Insert (consumer_name, event_id) into processed_events.
2. If unique conflict:
      This event was already processed.
      Return without repeating the business action.

3. Apply the local business state transition.
4. Insert resulting event into outbox_events.

COMMIT
```

Example: Order service consumes `PaymentCaptured`:

``` sql
BEGIN;

INSERT INTO processed_events (consumer_name, event_id)
VALUES ('order-service-payment-captured', :eventId)
ON CONFLICT DO NOTHING
RETURNING event_id;

-- Application checks whether a row was returned.
-- If no row was returned, this is a duplicate: COMMIT and stop.

UPDATE orders
SET status = 'CONFIRMED',
    updated_at = NOW()
WHERE order_id = :orderId
  AND status = 'PENDING';

-- Application checks the affected row count and validates
-- whether an already-CONFIRMED order is an idempotent repeat
-- or whether the event arrived in an invalid state.

INSERT INTO outbox_events (
    event_id, aggregate_id, event_type, payload
)
VALUES (
    :newEventId, :orderId, 'OrderConfirmed', :payload
);

COMMIT;
```

Do not commit the event receipt separately from the business update.
Otherwise, a crash between the two can cause the event to be marked
processed even though the business action never happened.

For inventory and payment consumers, use the same pattern with their own
local tables and outbox.

------------------------------------------------------------------------

## 18. Choreography failure handling

  -----------------------------------------------------------------------
  Failure                             Event-driven response
  ----------------------------------- -----------------------------------
  Inventory cannot reserve            Publish
                                      `InventoryReservationFailed`; Order
                                      cancels; Payment does nothing

  Payment authorization fails         Publish
                                      `PaymentAuthorizationFailed`;
                                      Inventory releases; Order cancels

  Payment authorization times out     Payment reconciles with provider;
                                      do not immediately publish
                                      definitive failure

  Inventory commit fails              Inventory retries/reconciles;
                                      publish failure only when outcome
                                      is known; trigger explicit recovery
                                      workflow

  Payment capture fails               Payment retries/reconciles; if
                                      permanently failed, publish a
                                      failure event and start a defined
                                      reversal process

  Order service is unavailable        Kafka retains/retries event
                                      delivery; consumer resumes later

  Duplicate event                     Inbox/processed-event table
                                      prevents duplicate local effect

  Event publication fails             Outbox publisher retries

  Consumer crashes after DB commit    Event is redelivered; inbox makes
  but before Kafka acknowledgment     processing idempotent

  Compensation event is delayed       Reservation remains held until
                                      release succeeds or
                                      expiry/reconciliation acts; monitor
                                      age

  Events arrive out of order          Validate expected state/version;
                                      defer, retry, or reject invalid
                                      transition instead of applying
                                      blindly
  -----------------------------------------------------------------------

### Important choreography point

For a payment authorization failure: - Payment service publishes
`PaymentAuthorizationFailed`. - Inventory service independently consumes
it and releases stock. - Order service independently consumes it and
cancels the order.

There is no orchestrator catching an exception and directly calling
Inventory and Order to compensate. That would be orchestration, not
choreography.

For a later failure, the same rule applies: publish a meaningful event
and let the owning services react according to their contracts.

------------------------------------------------------------------------

## 19. Choreography concurrency and ordering

All the inventory concurrency rules from orchestration still apply: -
Atomic conditional updates. - All-or-nothing local transaction for
multiple SKUs. - Deterministic SKU update order. - Reservation state
transitions guarded by `WHERE status = 'RESERVED'`. - Stable
operation-level idempotency keys.

Additional event-stream considerations:

### Partitioning

Partition events by `orderId` or `sagaId` when practical so related
events are more likely to be processed in order by one consumer
partition.

This does not create a global ordering guarantee across topics or
services. Consumers must still validate state transitions.

### Out-of-order events

Example: `PaymentAuthorized` arrives after the reservation has expired.

Inventory must not blindly commit. It should check that the reservation
is still `RESERVED`. If it is `EXPIRED`, it must report the conflict and
trigger the defined payment void/recovery flow.

### Duplicate logical commands

An event can be duplicated with the same event ID, but a producer bug or
retry path may also create a new event ID for the same logical command.
Therefore: - Event-ID deduplication is necessary. - Operation-level
idempotency keyed by `sagaId` and operation type is also necessary.

### Eventual consistency

After checkout, the Order service may show `PENDING` while Inventory and
Payment are processing events. This is expected. The UI can poll or
subscribe to order status updates.

Do not tell the customer that an order is confirmed until the required
business steps have completed.

------------------------------------------------------------------------

## 20. Orchestration vs Choreography --- interview comparison

  -----------------------------------------------------------------------
  Dimension               Orchestration           Choreography
  ----------------------- ----------------------- -----------------------
  Coordinator             Central Saga            No central coordinator
                          orchestrator            

  Workflow knowledge      Primarily in            Distributed across
                          orchestrator            event consumers

  Communication           Commands and replies    Events
                          (often async)           

  Next-step decision      Orchestrator decides    Each service reacts to
                                                  an event

  Compensation            Orchestrator issues     Services react to
                          compensation commands   failure/compensation
                                                  events

  Visibility              Central Saga state is   Must correlate events
                          easier to inspect       and local states

  Coupling                Orchestrator knows      Services depend on
                          service workflow        event contracts

  Change complexity       Workflow changes often  Changes may require
                          centralized             coordinated
                                                  event-contract updates

  Failure recovery        Resume from persisted   Replay/retry events and
                          Saga steps              reconcile local state

  Best fit                Longer/more complex     Simpler event-driven
                          workflows with explicit workflows with fewer
                          steps                   dependencies
  -----------------------------------------------------------------------

### Common interview trap

**Incorrect choreography description:**

> Payment fails, then the orchestrator catches the exception and calls
> Inventory to release stock.

That is orchestration.

**Correct choreography description:**

> Payment publishes `PaymentAuthorizationFailed`. Inventory consumes the
> event and releases stock. Order consumes the same event and cancels
> the order.

### When would you choose each?

Choose orchestration when: - Checkout has several dependent steps. - The
sequence and compensation rules are complex. - You need a central view
of Saga progress. - Operational teams need to inspect and recover a
specific checkout workflow.

Choose choreography when: - The workflow is relatively simple. -
Services can react independently to business events. - Event-driven
decoupling is valuable. - The team can manage distributed workflow
visibility and event-contract evolution.

Neither pattern removes the need for idempotency, local transactions,
outbox/inbox, retries, reconciliation, or concurrency control.

------------------------------------------------------------------------

# Final revision checklist

Before ending an interview answer, make sure you cover:

1.  **Local transactions:** Each service commits only its own database
    transaction.
2.  **Saga:** A sequence of local transactions with compensating
    business actions.
3.  **Orchestration:** Central coordinator executes steps and invokes
    compensation.
4.  **Choreography:** Services publish and react to events; no central
    coordinator.
5.  **Inventory race:** Atomic conditional `UPDATE`, not `SELECT` then
    unconditional `UPDATE`.
6.  **Multiple SKUs:** Reserve all in one Inventory DB transaction for
    all-or-nothing checkout.
7.  **Idempotency:** API key, operation key, event ID, and provider key.
8.  **Outbox/inbox:** Reliable event publication and duplicate-safe
    consumption.
9.  **Timeouts:** Unknown outcome; query downstream/provider before
    deciding failure.
10. **Compensation:** Release reservation, void authorization, refund
    captured payment, or reverse allocation according to the actual
    state.
11. **Durability:** Persist Saga/step progress or service-local workflow
    state.
12. **Recovery:** Retry, DLQ, monitoring, reconciliation, and manual
    repair.
13. **Reservation expiry:** Conditional state transition so expiry
    cannot race incorrectly with commit.
14. **Customer experience:** Do not charge for unavailable stock; do not
    confirm until critical steps succeed.

## Shortest way to remember it

-   **Orchestration = "I coordinate the steps."**
-   **Choreography = "I publish what happened; interested services
    react."**
-   **Compensation = "I perform a new business action to counter an
    earlier action."**
-   **Idempotency = "Repeating the same logical operation does not
    repeat its effect."**
-   **Outbox = "Business update and event record commit together."**
-   **Concurrency safety = "The database condition and stock decrement
    happen atomically."**
