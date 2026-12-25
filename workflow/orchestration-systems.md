# Workflow and Orchestration Systems

[← All design patterns](../README.md)

A **workflow** is a defined sequence/graph of steps that delivers a business/technical outcome, with state, dependencies, and failure handling. A **workflow/orchestration system** is a runtime that persists workflow state, schedules steps, retries on failure, and gives visibility and control.

## Contents

- [1) What and Why](#1-what-and-why)
- [2) Core Concepts (Vocabulary)](#2-core-concepts-vocabulary)
- [3) Taxonomy (Ways to Think About Systems)](#3-taxonomy-ways-to-think-about-systems)
- [4) Framework](#4-framework)
- [5) Worked Examples](#5-worked-examples)
- [6) Design Patterns and Guarantees](#6-design-patterns-and-guarantees)
- [7) Operations and Governance](#7-operations-and-governance-often-missed)
- [8) Common Pitfalls](#8-common-pitfalls)
- [9) When NOT to Use](#9-when-not-to-use)
- [10) Quick Checklist](#10-quick-checklist)
- [11) Related Patterns](#11-related-patterns)

## 1) What and Why

**Why use a workflow system (vs ad hoc scripts/queues):**

- **Reliability:** retries, timeouts, resumability after crashes.
- **Coordination:** dependencies, fan-out/fan-in, waits for events/humans.
- **Visibility:** status, history, audit trail, debugging.
- **Scale/ops:** concurrency control, backfills, versioned rollouts.

**Orchestration vs choreography:**

- *Orchestration:* central controller commands steps (e.g., Airflow, Step Functions, Temporal). Easier to reason about.
- *Choreography:* services react to events; flow emerges (e.g., Kafka/PubSub events). Looser coupling, harder global visibility.

## 2) Core Concepts (Vocabulary)

- **Workflow definition vs run:** the blueprint (code/spec) vs one execution instance (with ID, input, state).
- **Step/Task/Activity:** a unit of work; may run locally or on remote workers.
- **State:** progress plus variables persisted by the engine (durable) or held in memory (ephemeral).
- **Trigger:** schedule (cron), event/webhook, API call, manual, sensor/poll.
- **Dependency/graph:** DAG (no cycles) or state machine/cyclic graph (loops, waits).
- **Worker:** process that executes tasks pulled/pushed by the engine.
- **Signal/event:** external input to a running workflow (approval, payment callback).
- **Timer:** durable "sleep until time T" without holding a thread.
- **Idempotency:** same step run twice => same effect (keyed by business ID).
- **Compensation (Saga):** undo steps on failure (refund after failed shipment).
- **Replay/determinism:** some engines (Temporal/Cadence) rebuild state by replaying history; workflow code must be deterministic.

## 3) Taxonomy (Ways to Think About Systems)

There are several independent axes for classifying workflow systems:

- **Execution/deployment:** in-memory/embedded (fast, fragile) vs distributed/durable (survives crashes) vs managed service.
- **Paradigm:** DAG schedulers (Airflow/Dagster/Prefect/Argo) | durable execution (Temporal/Cadence/Durable Functions/Restate) | state machines (Step Functions/GCP Workflows/Logic Apps) | BPM (Camunda/jBPM).
- **Control:** orchestration vs choreography.
- **Trigger/lifetime:** scheduled/batch vs event-driven; short-lived jobs vs long-running (minutes–months), human-in-the-loop.
- **Authoring:** declarative (YAML/JSON/BPMN) vs code-first (SDKs).
- **Domain/semantics:** data/ETL, CI/CD, microservice sagas, enterprise/BPM; stateless tasks vs durable state; execution guarantees (at-least-once tasks + idempotency => effectively-once).

### Common systems mapped to those dimensions

| System | Exec/Deploy | Paradigm | Control | Trigger / Lifetime | Authoring | Typical domain |
|---|---|---|---|---|---|---|
| In-memory (custom state machine, Celery chains in-proc) | In-memory/embedded | Ad hoc/state machine | In-process orchestration | Event/short-lived | Code-first | App-local logic |
| Apache Airflow | Distributed | DAG scheduler | Central orchestrator | Scheduled/batch; task-sized | Code-first (Python DAGs) | Data/ETL pipelines |
| Dagster | Distributed | DAG/asset scheduler | Central orchestrator | Scheduled + sensors/events | Code-first (Python) | Data/ELT assets |
| Prefect | Distributed | DAG/workflow orchestrator | Central orchestrator | Scheduled + event-driven | Code-first (Python) | Data/general pipelines |
| Argo Workflows | Distributed (K8s) | DAG/step workflow | Central controller | Event/scheduled; job-sized | Declarative (YAML) | K8s jobs, CI/CD, data |
| Temporal | Distributed, durable | Durable execution | Orchestrated (service + workers) | Event-driven; long-running | Code-first (SDKs) | Microservices, business sagas |
| Cadence | Distributed, durable | Durable execution | Orchestrated (service + workers) | Event-driven; long-running | Code-first (SDKs) | Business workflows |
| Azure Durable Functions | Distributed, durable | Durable execution | Orchestrated (Durable Task) | Event-driven; long-running | Code-first (code) | Serverless business flows |
| Restate | Distributed, durable | Durable execution | Orchestrated service | Event-driven; long-running | Code-first (SDKs) | Microservice workflows |
| AWS Step Functions | Managed distributed | State machine/orchestration | Central orchestrator | Event/scheduled; short or long | Declarative (ASL JSON) | AWS integration, business flows |
| GCP Workflows | Managed distributed | State machine/orchestration | Central orchestrator | Event/HTTP; short-medium | Declarative (YAML/JSON) | GCP service orchestration |
| Azure Logic Apps | Managed distributed | State machine/integration | Central orchestrator | Event-driven; long-running | Declarative (designer/JSON) | Enterprise integration |
| Camunda | Distributed (or embedded) | BPM/engine | Central orchestrator | Long-running, human-in-loop | Declarative (BPMN) + code | BPM/enterprise processes |
| jBPM | Distributed (or embedded) | BPM/engine | Central orchestrator | Long-running, human-in-loop | Declarative (BPMN) + code | BPM/enterprise processes |

## 4) Framework

**Think -> Choose -> Design -> Implement -> Operate**

### A. Think (model the problem)

1. **Outcome & SLA:** what "done" means; latency, freshness, throughput.
2. **Work units:** steps, dependencies, parallelism, fan-out/fan-in.
3. **State & lifetime:** seconds or months? Needs to wait for humans/events? What state must survive crashes?
4. **Failure modes:** what can fail (network, vendor, bad data)? Retryable vs fatal; need rollback/compensation?
5. **Triggers & volume:** cron vs events; runs/day; burstiness.
6. **Boundaries:** which system owns the source of truth; where idempotency keys come from.

### B. Choose (match axes)

- Batch ETL with dependencies/backfills -> DAG scheduler (Airflow/Dagster).
- Long-running, event-driven business logic with complex code -> durable execution (Temporal).
- Glue cloud services with simple branching -> managed state machine (Step Functions).
- Human approvals + audit/compliance -> BPM (Camunda).
- Just a few async jobs, no coordination -> queue/cron may be enough (do not over-engineer).

### C. Design

- **Define contract:** workflow input/output, step interfaces, schemas.
- **Idempotency:** every side-effecting step keyed (e.g., `charge:{orderId}`); safe to retry.
- **Timeouts/retries:** per-step retry policy (backoff, max attempts); distinguish transient vs permanent errors.
- **State model:** keep workflow state small; store large data externally (S3/DB) and pass refs.
- **Compensation:** for each forward step define undo (saga) where needed.
- **Concurrency control:** one workflow per business entity (e.g., `workflowId=order-123`) to avoid races.
- **Versioning plan:** how to deploy new logic while old runs are in-flight.

### D. Implement

- Make tasks **atomic, observable, idempotent**; no hidden side effects.
- Externalize config/secrets; never bake credentials in definitions.
- For replay engines (Temporal): keep workflow code deterministic (no random/clock/direct IO in workflow; do IO in activities).
- Set explicit timeouts, heartbeats for long tasks, and dead-letter/alert paths.
- Package workers with CI; pin dependencies; infra-as-code for definitions.

### E. Operate

- **Observability:** metrics (success rate, latency, queue depth, retries), logs per run/step, tracing, UI.
- **Controls:** pause/resume, cancel, retry-from-step, backfill, rate limits/concurrency caps.
- **Testing:** unit-test task logic; integration-test workflows with mocked activities; replay/regression tests for versioning.
- **Security/governance:** least-privilege IAM for workers, audit logs, PII handling, change review.

## 5) Worked Examples

### Example 1 — Daily sales ETL (Airflow/Dagster; DAG, scheduled)

- **Trigger:** daily 02:00 UTC; backfillable by date.
- **Flow:** `extract_api(partition=dt) -> land_s3 -> transform -> load_warehouse -> dq_checks -> notify`.
- **Design choices:** DAG (acyclic); each task idempotent by partition (`overwrite partition dt`); retries=3 with exponential backoff; SLA alert if not done by 06:00.
- **Failure handling:** transient API error -> auto-retry; bad data -> `dq_checks` fails, mark run failed, page on-call, no load.
- **Why this system:** needs schedules, dependency graph, backfills, column/asset lineage (Dagster) — classic scheduler territory.

### Example 2 — E-commerce order fulfillment (Temporal/Step Functions; durable saga)

- **Trigger:** `OrderPlaced(orderId)` event; lifetime minutes–days.
- **Flow:** `reserve_inventory -> charge_payment(idempotencyKey=orderId) -> create_shipment -> send_confirmation`.
- **Compensation (saga):** if shipment fails after charge -> `refund_payment` and `release_inventory`.
- **Durable waits:** wait up to 24h for "payment_captured" signal/timer; on timeout cancel and compensate.
- **Design choices:** `workflowId=order-{orderId}` (one per order, dedup); activities retry on timeout; payment/shipment calls use idempotency keys; state persisted so a worker crash mid-way resumes.
- **Why this system:** long-running, unreliable external services, needs durable timers/signals and exactly-once-effect semantics via idempotency.

### Example 3 — Employee onboarding (Camunda/Logic Apps; BPM, human-in-loop)

- **Trigger:** HR submits form; lifetime days–weeks.
- **Flow:** `create_accounts -> provision_email -> (human) manager_approval -> assign_equipment -> grant_access -> notify`.
- **Human step:** task assigned to manager; escalates/reminds after 48h; can approve/reject (branch).
- **Design choices:** BPMN model for clarity/audit; every transition logged; SLAs/escalations; permissions per role.
- **Why this system:** human decisions, long waits, audit/compliance, non-developer stakeholders read the model.

## 6) Design Patterns and Guarantees

- **Saga (compensation):** sequence of local transactions with undo steps.
- **Outbox/inbox:** publish events reliably with DB state to avoid dual-write loss.
- **Fan-out/fan-in:** parallel tasks then join/aggregate (map-reduce style).
- **Human-in-the-loop:** wait for signal plus timeout/escalation path.
- **Exactly-once effects (practical):** at-least-once execution + idempotent steps + dedup keys.
- **Dead-letter/parking lot:** route poison messages for manual review.

## 7) Operations and Governance (Often Missed)

- **Versioning/migration:** running workflows may outlive code deploys; use versioned workflows or compatible changes.
- **Backfill/replay:** re-run historical partitions safely (idempotent) or rebuild state.
- **Cost & scaling:** worker autoscaling, queue depth, step/service call costs (Step Functions charges per transition).
- **Data/privacy:** PII in state/logs; retention and encryption.
- **Access control:** who can start/cancel/retry workflows.

## 8) Common Pitfalls

- Non-idempotent side effects (double-charges/emails on retry).
- No timeouts (stuck runs) or retrying non-retryable errors.
- Huge payloads in workflow state instead of references.
- Non-deterministic code in replay-based engines.
- Using a heavy orchestrator for a single cron job (or a cron script for a complex saga).

## 9) When NOT to Use

- Single, short, local operation -> plain function/script.
- Simple async offload with no coordination -> message queue + worker.
- Pure stream transform with no per-entity long-lived state -> stream processor.
- Rule of thumb: add a workflow system when you need **coordination + durable state + retries/visibility** across steps.

## 10) Quick Checklist

- [ ] Defined trigger, inputs/outputs, success criteria, SLA
- [ ] Steps are idempotent; retries/timeouts per step
- [ ] Compensation or failure path for each critical step
- [ ] Workflow ID = business key; concurrency/race handled
- [ ] State small; secrets managed; PII policy set
- [ ] Observability (metrics/logs/traces) + alerts
- [ ] Versioning & backfill strategy; tests incl. replay/integration
- [ ] Least-privilege access; audit trail

## 11) Related Patterns

- [Saga Pattern](../saga/saga-pattern.md) — components, gotchas, and decision framework for compensating multi-service workflows.
- [Transactional Outbox Pattern](../outbox/outbox-pattern.md) — reliable event publishing for message-driven workflows.
