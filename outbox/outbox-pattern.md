# Transactional Outbox Pattern

[← All design patterns](../README.md)

The **Transactional Outbox** pattern solves the *dual-write* problem: you need to update your database **and** publish a message/event (to Kafka, RabbitMQ, SNS, etc.) atomically. Doing both as separate calls can leave systems inconsistent — the DB commits but the message is lost, or the message is sent but the DB rolls back.

**Core idea:** in the same DB transaction as your business change, insert a message row into an `outbox` table. A separate relay process reads the outbox and publishes it to the broker, then marks it delivered.

## Contents

- [Where it is used](#where-it-is-used)
- [Detailed example (e-commerce order)](#detailed-example-e-commerce-order)
- [Real-world use cases](#real-world-use-cases)
- [Key operational considerations](#key-operational-considerations)
- [Related patterns](#related-patterns)

## Where it is used

1. **Microservices domain-event publishing** (most common)
   - Service saves state and emits `OrderCreated`, `PaymentCaptured`, etc.
2. **Saga workflows (choreography/orchestration)**
   - Reliable emission of saga steps and compensations across services.
3. **CQRS read-model / search index sync**
   - Update write DB plus enqueue event to update Elasticsearch/Redis/read DB.
4. **Reliable notifications/webhooks**
   - Ensure email/SMS/push/webhook is sent if-and-only-if the business action committed.
5. **Data replication/integration between bounded contexts**
   - Sync customer/order changes to billing, analytics, shipping services.
6. **Audit/event log fan-out**
   - Persist an auditable event record and also distribute it downstream.

## Detailed example (e-commerce order)

### Problem (without outbox)

```text
BEGIN
  INSERT INTO orders(...)
COMMIT
PUBLISH "OrderCreated" to Kafka   <-- app crashes here => order exists, no event
```

Or the reverse: publish succeeds but DB commit fails, so consumers act on a non-existent order.

### Solution (with outbox)

**Single transaction:**

```sql
BEGIN;

INSERT INTO orders (id, customer_id, total, status)
VALUES ('o123', 'c9', 4999, 'CREATED');

INSERT INTO outbox (
  id, aggregate_type, aggregate_id, event_type, payload, status, created_at
) VALUES (
  'e456', 'Order', 'o123', 'OrderCreated',
  '{"orderId":"o123","customerId":"c9","total":4999}', 'PENDING', now()
);

COMMIT;
```

Both rows commit or neither does.

**Outbox table (typical):**

```sql
CREATE TABLE outbox (
  id UUID PRIMARY KEY,
  aggregate_type VARCHAR NOT NULL,
  aggregate_id   VARCHAR NOT NULL,
  event_type     VARCHAR NOT NULL,
  payload        JSONB   NOT NULL,
  status         VARCHAR NOT NULL, -- PENDING/PUBLISHED/FAILED
  created_at     TIMESTAMP NOT NULL,
  published_at   TIMESTAMP NULL
);
CREATE INDEX ON outbox(status, created_at);
```

### Publishing relay (two common implementations)

- **Poller:** background worker periodically runs `SELECT ... WHERE status='PENDING' ORDER BY created_at LIMIT N FOR UPDATE SKIP LOCKED`, publishes to the broker, then runs `UPDATE outbox SET status='PUBLISHED', published_at=now()`.
- **CDC (log tailing):** a tool like Debezium reads the DB transaction log and streams new outbox rows to Kafka (no polling lag/load; preferred at scale).

**Flow:**

```text
Order API -> (1 tx) Orders DB + Outbox row
                 |
         Relay/CDC reads outbox
                 |
              Kafka topic: orders.events
                 |
      Inventory / Billing / Email consumers
```

## Real-world use cases

- **Payment service:** commit `payment_id=paid` + outbox `PaymentSucceeded` => shipping service starts fulfillment.
- **User signup:** save user + outbox `UserRegistered` => email service sends welcome mail (no lost or duplicate-prone ad hoc send).
- **Product update:** update product price in DB + outbox `ProductPriceChanged` => search indexer updates Elasticsearch.
- **Webhook platform:** store event + outbox delivery task => dispatcher retries until 2xx, with traceability.

## Key operational considerations

- **At-least-once delivery:** the relay may publish twice (crash after publish, before mark-sent). Consumers must be **idempotent** (dedupe by `event_id`).
- **Ordering:** preserve per-aggregate order (publish in `created_at` order per `aggregate_id`; partition Kafka by `aggregate_id`).
- **Cleanup/retention:** archive or delete published rows to keep the table small.
- **Schema/versioning:** version payloads (`event_type`, `event_version`) for backward compatibility.
- **Transaction scope:** the outbox row must be in the *same* DB and transaction as the business write.
- **Observability:** monitor outbox lag, failed publishes, retries, and dead-letter queues.

**Rule of thumb:** use the outbox pattern whenever a committed DB change must reliably trigger side effects across process/service boundaries.

## Related patterns

- [Saga Pattern](../saga/saga-pattern.md) — uses the outbox to publish saga events atomically.
- [Workflow and Orchestration Systems](../workflow/orchestration-systems.md) — practical exactly-once effects and messaging patterns.
