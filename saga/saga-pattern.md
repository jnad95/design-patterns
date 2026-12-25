# Saga Pattern

[← All design patterns](../README.md)

A **saga** is a business transaction split into a sequence of **local transactions** across services. Each local transaction commits in its own service/DB. If a step fails, the saga runs **compensating transactions** to semantically undo completed steps.

- Solves: consistency across services **without distributed 2PC/ACID**.
- Guarantees: **eventual consistency** (not immediate atomicity/isolation).
- Classic use: order/payment/inventory/shipping, travel booking, food delivery.
- Tradeoff: ACID guarantees are exchanged for eventual consistency to enable scalable microservice architectures.

```text
Happy:   T1 -> T2 -> T3 -> T4  (all commit)
Fail@T3: T1 -> T2 -> T3(fail) -> C2 -> C1  (compensate completed steps)
```

## Contents

- [1) What a Saga Is](#1-what-a-saga-is)
- [2) Components of a Saga](#2-components-of-a-saga)
- [3) Orchestration vs Choreography](#3-orchestration-vs-choreography)
- [4) Worked Examples](#4-worked-examples)
- [5) Gotchas and Things to Look Out For](#5-gotchas-and-things-to-look-out-for)
- [6) Framework: Choosing and Implementing a Saga](#6-framework-choosing-and-implementing-a-saga)
- [7) Related Patterns](#7-related-patterns)

## 1) What a Saga Is

A saga coordinates a multi-step business process across services as a sequence of local transactions (no distributed ACID lock). Each step commits locally and triggers the next; if a step fails, compensating actions undo prior steps. There are two coordination styles: **choreography** (services react to events) and **orchestration** (a central coordinator directs steps).

### When to use

| Use a saga when | Avoid a saga when |
|---|---|
| Consistency must span multiple services/DBs | The transaction is within a single service (use a local ACID DB transaction) |
| Long-running business processes | Real-time strong consistency/isolation is required |
| Eventual consistency is acceptable | Simple CRUD across few services, or 2PC is acceptable |
| Steps can be compensated or retried | Very short-lived operations |

## 2) Components of a Saga

| Component | What it is | Notes |
|---|---|---|
| **Saga (the workflow)** | The end-to-end business process | Has a unique `sagaId/correlationId` (e.g., `orderId`). |
| **Participant / Service** | A service that owns a piece of data and logic | Each has its **own DB** (data ownership boundary). |
| **Local Transaction (T)** | Atomic ACID transaction inside one service | Commits independently; irreversible by DB rollback once committed. |
| **Compensating Transaction (C)** | A new transaction that *logically* undoes a prior T | Semantic undo (e.g., refund), not "un-commit". Must be **idempotent and retryable**. |
| **Message** | Command or event carrying `sagaId`, payload, `messageId` | The coordination mechanism. |
| **Saga Coordinator** | Logic that advances/compensates the saga | **Orchestration:** explicit orchestrator. **Choreography:** implicit (distributed across participants). |
| **Saga Log / State Machine** | Persisted saga state (`STARTED`, `STEP2_DONE`, `COMPENSATING`, `DONE/FAILED`) | Needed for recovery, auditing, debugging. In choreography, state is implicit across services. |
| **Broker / Transport** | Kafka/RabbitMQ/etc. delivering messages | At-least-once delivery in practice; expect duplicates/reordering. |
| **Outbox/Inbox** | Reliability pattern for DB+message atomicity | Prevents "DB committed but event lost" (and vice versa). |
| **Timeout/Deadline monitor** | Detects stuck sagas | Triggers retry or compensation when no response arrives. |

### Transaction classification

- **Compensatable:** can be undone later (e.g., reserve inventory -> release).
- **Pivot:** the point-of-no-return / decisive step (e.g., charge captured, order committed as "go"). If it succeeds, the saga goes forward.
- **Retriable:** guaranteed to eventually succeed after the pivot (e.g., send confirmation); no compensation needed, just retry.

A safe saga shape: `T1..Tk (compensatable) -> Tp (pivot) -> Tk+1..Tn (retriable)`.

## 3) Orchestration vs Choreography

### Orchestration

A central **orchestrator** (saga manager) tells participants what to do (commands) and tracks state.

```text
           [OrderSaga Orchestrator]
           /      |        |       \
      Order   Payment  Inventory  Shipping   (commands/replies)
```

- **Flow lives in one place** (explicit state machine).
- Orchestrator persists the current step, outcomes, and pending compensations.
- On failure, the orchestrator issues compensating commands in reverse order.

### Choreography

No central coordinator. Participants **subscribe to events** and emit events.

```text
Order --OrderCreated--> Payment --PaymentCaptured--> Inventory --InventoryReserved--> Shipping
  ^                        ^                           |
  |                        |                           v
  +----OrderCancelled------+----PaymentRefunded--- InventoryFailed
```

- **Flow is emergent** from event subscriptions.
- Each service decides its reaction; no one holds full saga state.
- On failure, a participant emits a failure event and interested services react with compensations.

### Comparison

| Dimension | Orchestration | Choreography |
|---|---|---|
| Control/visibility | Centralized, easy to see full flow | Distributed, hard to see end-to-end |
| Coupling | Participants coupled to orchestrator contract | Participants coupled to events (but not to a coordinator) |
| Complexity growth | Scales better with many steps/branches | Gets tangled ("event spaghetti") as steps grow |
| Single point of failure/bottleneck | Orchestrator is critical (but can be HA) | No coordinator; broker becomes critical |
| Adding/changing steps | Change orchestrator (and contracts) | Change/add subscribers; risk ripple effects |
| Best for | Complex, multi-step, branching, business-critical flows | Simple, linear flows (2-4 steps), low coordination |
| Testing/debugging | Easier to trace (one state machine) | Needs distributed tracing/correlation |
| Team autonomy | Coordinator team owns flow | Higher autonomy, but needs strong event governance |

> Rule of thumb: **default to orchestration for non-trivial workflows**; use choreography when the flow is simple and naturally event-driven.

## 4) Worked Examples

### 4.1) Place Order Saga (orchestration, Order → Payment → Inventory → Shipping)

**Services (each has its own DB):** `OrderService` (orders), `PaymentService` (charges/refunds), `InventoryService` (stock reservations), `ShippingService` (shipments).
**Orchestrator:** `OrderSaga` (stores `saga_id`, current step, status).

**Happy path (order #O1, $50, item SKU-9):**

| Step | Local transaction (commits in that service only) | Orchestrator does next |
|---|---|---|
| T1 | Order: insert order `O1, status=PENDING` | call Payment |
| T2 | Payment: charge card, insert `payment=P1, CAPTURED, saga=O1` | call Inventory |
| T3 | Inventory: reserve SKU-9, `reservation=R1, RESERVED` | call Shipping |
| T4 | Shipping: create `shipment=S1, SCHEDULED` | call Order |
| T5 | Order: update `O1, status=CONFIRMED` | saga `COMPLETED` |

No distributed 2PC; each DB commit is independent.

**Failure case: Inventory cannot reserve (out of stock).**

1. **T1 Order created** (`PENDING`) — committed.
2. **T2 Payment captured** ($50) — committed.
3. **T3 Inventory reserve fails** (`OUT_OF_STOCK`) — returns failure.
4. Saga switches to **compensating mode** (reverse order of completed steps):

| Compensation | Action | Effect |
|---|---|---|
| C2 | Payment: issue refund for `P1` (insert `refund, REFUNDED, saga=O1`) | money returned (semantic undo, not DB rollback) |
| C1 | Order: update `O1, status=CANCELLED, reason=OUT_OF_STOCK` | order closed |

End state is consistent: no reservation, no kept charge, order not confirmed.

**Why this matters:**

- **Compensation != rollback:** T2's charge already committed; you add a new transaction (refund) that logically reverses it.
- **Eventual consistency:** between T2 and C2 the customer was charged but unfulfillable; the saga guarantees convergence to a consistent outcome.
- **Idempotency:** the orchestrator may retry C2 after a timeout. Payment must detect "refund for saga=O1 already done" and return success (use `saga_id` as idempotency key).
- **Saga state/log:** the orchestrator persists progress so it can resume after crashes (knows which compensations remain).
- **Pivot transaction:** sometimes T2 (payment) is the "point of no return"; steps before it are compensatable, after it the saga must go forward.

### 4.2) Place Order Saga (choreography, same example)

No orchestrator tells services what to do. Each service listens for events it cares about, performs its own **local ACID transaction**, and publishes a new event (or a failure/compensation event). An event broker (Kafka/RabbitMQ/etc.) carries messages; `sagaKey/orderId` correlates the flow.

**Happy path (O1, $50, SKU-9):**

| # | Service (trigger) | Local transaction (atomic in its DB) | Event published |
|---|---|---|---|
| 1 | Order (API request) | insert `Order{O1, PENDING, sagaKey=O1}` | `OrderCreated{orderId:O1, sku:SKU-9, amt:50}` |
| 2 | Payment (on `OrderCreated`) | charge card; insert `Payment{P1, CAPTURED, orderId:O1}` | `PaymentCaptured{orderId:O1, paymentId:P1}` |
| 3 | Inventory (on `PaymentCaptured`) | reserve stock; insert `Reservation{R1, RESERVED, orderId:O1}` | `InventoryReserved{orderId:O1, reservationId:R1}` |
| 4 | Shipping (on `InventoryReserved`) | create shipment; insert `Shipment{S1, SCHEDULED, orderId:O1}` | `ShipmentScheduled{orderId:O1, shipmentId:S1}` |
| 5 | Order (on `ShipmentScheduled`) | update `Order{O1 -> CONFIRMED}` | `OrderConfirmed{orderId:O1}` (optional) |

```text
OrderSvc --OrderCreated--> PaymentSvc --PaymentCaptured--> InventorySvc --InventoryReserved--> ShippingSvc --ShipmentScheduled--> OrderSvc
```

Each step commits only after its own DB work succeeds; the published event is the hand-off.

**Failure path (Inventory out of stock at step 3):** steps 1-2 already committed. Inventory fails locally and emits a failure event; other services react with compensations.

| # | Service (trigger) | Local transaction | Event published |
|---|---|---|---|
| 3f | Inventory (on `PaymentCaptured`) | record `ReservationFailed{O1, OUT_OF_STOCK}` (no reservation) | `InventoryReservationFailed{orderId:O1, reason:OUT_OF_STOCK}` |
| 4c | Payment (on `InventoryReservationFailed`) | insert `Refund{P1, REFUNDED, orderId:O1}` (call gateway) | `PaymentRefunded{orderId:O1, paymentId:P1}` |
| 4c' | Order (on `InventoryReservationFailed`) | update `Order{O1 -> CANCELLED, reason=OUT_OF_STOCK}` | `OrderCancelled{orderId:O1}` |

```text
InventorySvc --InventoryReservationFailed--> PaymentSvc --PaymentRefunded--> (done)
                                         \--> OrderSvc  --OrderCancelled--> (done)
```

Order and Payment both react to the same failure event in parallel. That is normal in choreography; compensations must be independent. If compensation ordering mattered, chain via events (e.g., Order cancels only after `PaymentRefunded`).

**Critical implementation details:**

- **Atomic "DB update + publish":** do not "commit DB then publish" (crash loses the event) or "publish then commit" (phantom event). Use a **transactional outbox**: write business row + outbox event in the same DB transaction; a relayer publishes outbox rows to the broker.
- **Idempotent consumers:** the broker delivers at-least-once (duplicates/retries). Each handler must be safe to repeat (e.g., "if refund for orderId=O1 exists, skip"; dedupe by `eventId/orderId`).
- **Event schema and versioning:** events are contracts; include IDs, `eventId`, `occurredAt`, `sagaKey/orderId`; evolve compatibly.
- **Compensation = new transaction:** a refund does not erase the charge record; it adds a reversing record.
- **No central saga state:** progress is inferred from events/each service's own state. This removes a single coordinator but makes end-to-end status harder to see (needs tracing/correlation by `orderId`).
- **Coupling/complexity tradeoff:** choreography removes the orchestrator (no SPOF/bottleneck) but spreads flow logic across services; as steps grow, "who reacts to what" becomes hard to reason about (cyclic/event spaghetti). Prefer orchestration when the flow is complex.

### 4.3) Travel package booking (Flight + Hotel + Payment, both styles)

**Scenario:** User books a trip package (NYC->Paris flight + 3-night hotel) for $1,200. Each system has its own DB.
**Services:** `Booking`, `Flight`, `Hotel`, `Payment` (broker for messages).

**A) Orchestration (central `BookingSaga` coordinator):** `BookingSaga` owns saga state (`sagaId=B1`, step, status) and issues commands.

| Step | Command -> Service | Local transaction (commits locally) | Saga state |
|---|---|---|---|
| T1 | `CreateBooking` -> Booking | `Booking{B1,PENDING,flight=F9,hotel=H3,$1200}` | STARTED |
| T2 | `ReserveFlight` -> Flight | reserve seat `FlightRes{FR1,RESERVED,B1}` | FLIGHT_OK |
| T3 | `ReserveHotel` -> Hotel | reserve room `HotelRes{HR1,RESERVED,B1}` | HOTEL_OK |
| T4 | `CapturePayment` -> Payment | charge card `Pay{P1,CAPTURED,B1}` | PAID |
| T5 | `ConfirmBooking` -> Booking | `Booking{B1,CONFIRMED}` | COMPLETED |

**Failure + compensation (Hotel has no rooms at T3):** T1,T2 committed; T3 returns `HOTEL_UNAVAILABLE`. Orchestrator moves to COMPENSATING (reverse):

| Comp | Command -> Service | Compensating transaction |
|---|---|---|
| C2 | `CancelFlight` -> Flight | `FlightRes{FR1,CANCELLED,B1}` (seat released) |
| C1 | `FailBooking` -> Booking | `Booking{B1,FAILED,reason=HOTEL_UNAVAILABLE}` |

Payment never ran, so no refund. If failure happened at T4, compensations would be: refund Payment -> cancel Hotel -> cancel Flight -> fail Booking.
**Key points:** the orchestrator persists step/state (resumable after crash); retries commands with `sagaId` as idempotency key; compensation is a new transaction (semantic undo).

**B) Choreography (event-driven, no coordinator):** services react to events on the broker; `orderId/sagaKey=B1` correlates the flow.

| # | Consumer (trigger) | Local transaction | Event published |
|---|---|---|---|
| 1 | Booking (API) | create `Booking{B1,PENDING}` | `BookingCreated{B1,F9,H3,$1200}` |
| 2 | Flight (on `BookingCreated`) | reserve `FR1,RESERVED` | `FlightReserved{B1,FR1}` |
| 3 | Hotel (on `FlightReserved`) | reserve `HR1,RESERVED` | `HotelReserved{B1,HR1}` |
| 4 | Payment (on `HotelReserved`) | capture `P1,CAPTURED` | `PaymentCaptured{B1,P1}` |
| 5 | Booking (on `PaymentCaptured`) | `Booking{B1,CONFIRMED}` | `BookingConfirmed{B1}` |

```text
Booking --BookingCreated--> Flight --FlightReserved--> Hotel --HotelReserved--> Payment --PaymentCaptured--> Booking
```

**Failure + compensation (Hotel unavailable):**

| # | Consumer (trigger) | Local transaction | Event published |
|---|---|---|---|
| 3f | Hotel (on `FlightReserved`) | record no-room (no reservation) | `HotelReservationFailed{B1,NO_ROOMS}` |
| 4c | Flight (on `HotelReservationFailed`) | cancel `FR1,CANCELLED` | `FlightCancelled{B1,FR1}` |
| 4c | Booking (on `HotelReservationFailed`) | `Booking{B1,FAILED,NO_ROOMS}` | `BookingFailed{B1}` |

```text
Hotel --HotelReservationFailed--> Flight  (cancels seat)
                             \--> Booking (marks failed)
```

**Key points:** DB+event published atomically via outbox; consumers are idempotent (duplicate events safe); no central state — trace by `B1`. Works well here, but adding steps (car rental, loyalty points) increases event-chaining complexity, where orchestration is easier to manage.

### 4.4) Food delivery order (both styles)

**Services (separate DBs):** `Order`, `Restaurant`, `Delivery`, `Payment`.
**Case:** Order `O77`, $32, BurgerPlace, deliver to 12 Main St.

**A) Orchestration (`FoodOrderSaga` coordinator):** stores saga state (`sagaId=O77`, step, status) and sends commands.

| Step | Command -> Service | Local transaction (commits locally) | Saga state |
|---|---|---|---|
| T1 | `CreateOrder` -> Order | `Order{O77,PENDING,$32}` | STARTED |
| T2 | `AcceptOrder` -> Restaurant | create kitchen ticket `Ticket{T1,ACCEPTED,O77}` | RESTAURANT_OK |
| T3 | `AssignCourier` -> Delivery | assign driver `Dispatch{D5,ASSIGNED,O77}` | COURIER_OK |
| T4 | `CapturePayment` -> Payment | charge card `Payment{P1,CAPTURED,O77,$32}` | PAID |
| T5 | `ConfirmOrder` -> Order | `Order{O77,CONFIRMED,eta=25m}` | COMPLETED |

**Failure: no courier available at T3.** T1,T2 committed; Delivery returns `NO_COURIER`. Orchestrator compensates in reverse:

| Comp | Command -> Service | Compensating transaction |
|---|---|---|
| C2 | `CancelTicket` -> Restaurant | `Ticket{T1,CANCELLED,O77}` (stop prep / void ticket; semantic undo) |
| C1 | `MarkOrderFailed` -> Order | `Order{O77,CANCELLED,reason=NO_COURIER}` |

Payment never ran, so no refund. If failure were at T4 (card declined), compensations would be: `UnassignCourier` -> `CancelTicket` -> `MarkOrderFailed`.
**Notes:** the orchestrator persists step for crash recovery; every command/compensation uses `O77` as idempotency key (safe retries).

**B) Choreography (event-driven):** no coordinator. Services consume/publish events via broker; correlated by `orderId=O77`. Each uses an outbox (DB + event atomically) and idempotent handlers.

| # | Consumer (trigger) | Local transaction | Event published |
|---|---|---|---|
| 1 | Order (API) | create `Order{O77,PENDING}` | `OrderPlaced{O77,$32,BurgerPlace}` |
| 2 | Restaurant (on `OrderPlaced`) | create `Ticket{T1,ACCEPTED,O77}` | `RestaurantAccepted{O77,T1}` |
| 3 | Delivery (on `RestaurantAccepted`) | create `Dispatch{D5,ASSIGNED,O77}` | `CourierAssigned{O77,D5}` |
| 4 | Payment (on `CourierAssigned`) | capture `Payment{P1,CAPTURED,O77}` | `PaymentCaptured{O77,P1}` |
| 5 | Order (on `PaymentCaptured`) | `Order{O77,CONFIRMED}` | `OrderConfirmed{O77}` |

```text
Order --OrderPlaced--> Restaurant --RestaurantAccepted--> Delivery --CourierAssigned--> Payment --PaymentCaptured--> Order
```

**Failure: no courier available:**

| # | Consumer (trigger) | Local transaction | Event published |
|---|---|---|---|
| 3f | Delivery (on `RestaurantAccepted`) | record no-driver for O77 | `CourierAssignmentFailed{O77,NO_COURIER}` |
| 4c | Restaurant (on `CourierAssignmentFailed`) | `Ticket{T1,CANCELLED,O77}` | `TicketCancelled{O77,T1}` |
| 4c | Order (on `CourierAssignmentFailed`) | `Order{O77,CANCELLED,NO_COURIER}` | `OrderCancelled{O77}` |

```text
Delivery --CourierAssignmentFailed--> Restaurant (cancels ticket)
                                  \--> Order      (cancels order)
```

Both compensations react to the same failure event in parallel. Duplicates are safe (e.g., ignore if the ticket is already cancelled for `O77`). Compensation is semantic (cancel ticket), not a DB rollback. Choreography is simple here; adding steps (promo credits, ETA updates, refunds) makes orchestration easier to trace and control.

## 5) Gotchas and Things to Look Out For

### Consistency and semantics

- **Compensation != rollback.** The original T committed. C is a new action (refund, cancel, restock). Some actions are hard to compensate (email sent, item shipped) — design around this.
- **Not ACID-isolated (the big one).** Other transactions see intermediate states (order PENDING but payment captured). Anomalies: dirty reads, lost updates, non-repeatable reads.
- **Isolation countermeasures (pick deliberately):**
  - *Semantic lock:* mark record `PENDING/RESERVED` so others know a saga is in flight.
  - *Commutative operations:* design updates so order does not matter.
  - *Pessimistic view:* reorder steps to reduce risky windows.
  - *Reread/value check / versioning:* detect stale writes (optimistic concurrency).
  - *By-value:* use saga-specific values to avoid overwrites.
- **Eventual consistency window is visible to users.** UX must handle "processing/pending"; support read-your-status by `sagaId`.

### Reliability and messaging

- **Dual-write problem.** "Write DB then publish event" can lose the event on crash; the reverse can publish a phantom event. **Fix:** transactional **outbox** (write state + outbox row in the same DB transaction; relayer publishes) or change-data-capture. For consumption, use an **inbox/dedupe table**.
- **At-least-once delivery => duplicates.** Every handler (T and C) MUST be **idempotent**. Use `sagaId/messageId` as idempotency key; store "already processed".
- **Out-of-order / redelivered messages.** Consumers must tolerate reordering; guard by state checks (ignore if already past this step or cancelled).
- **Compensations can fail too.** C must be **retriable** (keep retrying until success) or escalate to manual intervention. Never "give up" silently.
- **Timeouts and ambiguity.** No reply != failure (it may have succeeded but the response was lost). Distinguish *unknown* from *failed*; query state or retry idempotently.
- **Exactly-once is a myth.** Aim for **effectively-once** = at-least-once + idempotent handlers.

### Design and modeling

- **Pick the pivot transaction carefully.** Put irreversible/external side effects at or after the pivot; keep before-pivot steps compensatable.
- **Not everything is compensatable.** Define business-meaningful compensations (restocking fee? cancel shipment only if not dispatched?). Involve domain experts.
- **Forward vs backward recovery.** Backward = compensate. Forward = keep retrying/re-route (works when a step is retriable and the business requires completion). Choose per step.
- **Data ownership.** A saga must not write another service's DB directly; only via its API/command/event.
- **Schema evolution.** Events/commands are contracts; version them, stay backward-compatible.
- **Long-running / human steps.** Sagas may wait hours/days (approval, delivery); state must persist, with timeouts/SLA escalations.

### Choreography-specific

- **Event spaghetti / cyclic flows.** Hard to reason about as participants grow. Document the event map.
- **Hidden flow and lost observability.** No single place shows "where is order O77?" — requires correlation IDs, distributed tracing, and a projection/read model.
- **Accidental coupling.** Many consumers latch onto an event's payload/meaning; changing it breaks others.

### Orchestration-specific

- **Orchestrator becomes a logic hub.** Keep it coordinating, not containing domain logic (domain stays in participants).
- **Orchestrator availability.** Must be HA and its state durably stored (it is the source of truth for progress).
- **God-service risk.** Do not let one orchestrator own unrelated flows.

### Operations

- **Observability is mandatory.** Correlation/saga IDs in logs, metrics (saga duration, stuck, compensated), tracing, audit trail.
- **Stuck sagas.** Need monitoring + dead-letter handling + manual reconcile tooling.
- **Testing.** Unit-test state machine; integration-test happy/fail paths; contract-test events/commands; chaos-test duplicates, drops, reordering, crashes.
- **Security/PII in events.** Events may be logged/replicated; minimize sensitive data.

## 6) Framework: Choosing and Implementing a Saga

### Phase A — Decide "Do I need a saga?"

1. **Is this a single-service transaction?** -> use a local ACID DB transaction. (Do not use a saga.)
2. **Do multiple services/DBs need to stay consistent?** -> consider a saga.
3. **Do you need immediate strong consistency/isolation?** -> a saga is wrong (rethink boundaries; maybe merge services, or accept 2PC only where truly needed/possible). If **eventual consistency is acceptable**, a saga fits.
4. **Can the invariant be redesigned?** (e.g., reserve-then-confirm, tolerate temporary mismatch) -> often simplifies.

### Phase B — Model the saga (before coding)

1. **Name the business transaction and its invariant** ("an order is either fully booked+paid or fully cancelled").
2. **List steps as local transactions T1..Tn** with owner service, input/output, DB effect.
3. **For each T, define C (compensation).** If you cannot define C, redesign the step (move it after the pivot / make it retriable / add a human/manual process).
4. **Classify steps:** compensatable / **pivot** / retriable. Arrange into a safe shape.
5. **Define failure modes per step:** business failure (no stock) vs technical (timeout/unknown). Decide backward (compensate) or forward (retry) recovery.
6. **Define the end states** (`COMPLETED`, `COMPENSATED/FAILED`, `NEEDS_MANUAL`).

### Phase C — Choose coordination style

- Pick **orchestration** if: >3-4 steps, branching/conditional logic, need clear visibility, frequent changes, strict SLA/audit.
- Pick **choreography** if: simple linear flow, few participants, naturally event-driven, teams want autonomy.
- **Hybrid is fine:** orchestrate within a bounded context, publish events across contexts.

### Phase D — Design for reliability (non-negotiables)

- [ ] Unique `sagaId/correlationId` propagated everywhere.
- [ ] **Outbox** (or equivalent) for atomic state+message.
- [ ] **Idempotent** handlers (T and C) with dedupe key.
- [ ] Persisted **saga state/log** (or reconstructable state) + state machine.
- [ ] **Timeouts** + retry policy (backoff, max attempts) + dead-letter path.
- [ ] Compensations are **retriable**; define escalation for stuck/irreversible cases.
- [ ] Handle **ambiguous** outcomes (query-before-retry).
- [ ] Optimistic concurrency/versioning on state updates.

### Phase E — Operate and evolve

- [ ] Distributed tracing, structured logs with `sagaId`, metrics/alerts on stuck and compensated sagas.
- [ ] Admin tooling to inspect/replay/complete stuck sagas.
- [ ] Contract tests for commands/events; failure-injection tests (duplicate, drop, reorder, crash mid-saga).
- [ ] Versioned event/command schemas; backward-compatible changes.
- [ ] Document the flow (state diagram for orchestration; event map for choreography).

**Mental checklist to say out loud:** *"What's the pivot? How do we undo each step? What if this message is duplicated/lost/reordered? What if we crash here? How do we know a saga is stuck? Can the user see an in-between state?"*

## 7) Related Patterns

- [Transactional Outbox Pattern](../outbox/outbox-pattern.md) — atomic DB update + event publish (used by choreography and orchestration sagas).
- [Workflow and Orchestration Systems](../workflow/orchestration-systems.md) — broader taxonomy, framework, and worked examples of orchestration systems.
