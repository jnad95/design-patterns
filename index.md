---
layout: default
title: Design Patterns
---

# Design Patterns

A collection of curated notes on software and distributed systems design patterns. Each page is a standalone Markdown document that renders directly on GitHub and on [GitHub Pages](https://jnad95.github.io/design-patterns/).

## Patterns

| Pattern | Description |
|---|---|
| [Transactional Outbox Pattern](outbox/outbox-pattern.md) | Reliable event publishing using the transactional outbox to solve the dual-write problem. |
| [Saga Pattern](saga/saga-pattern.md) | Managing consistency across services with choreography and orchestration, compensations, gotchas, and a decision framework. |
| [Workflow and Orchestration Systems](workflow/orchestration-systems.md) | Taxonomy of workflow systems (Airflow, Temporal, Step Functions, Camunda, etc.), a design/implementation framework, and worked examples. |

## How to read

- Start with the pattern that matches the problem you are solving; the pages cross-link where topics overlap (Outbox ↔ Saga ↔ Workflows).
- Every page includes a table of contents, worked examples, operational considerations, and a checklist where applicable.
