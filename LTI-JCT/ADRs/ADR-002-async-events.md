# ADR-002: Event-Driven Async Communication

**Date:** 2026-03-22
**Status:** Accepted

## Context

Microservices need to communicate when domain events occur (e.g., application received, scorecard submitted, stage changed). Synchronous REST calls between services create tight coupling and cascading failures.

## Decision

Use a **message broker** (RabbitMQ or Kafka) for asynchronous, event-driven communication between services. Services publish domain events; interested services subscribe and react independently.

## Alternatives Considered

### Alternative 1: Synchronous REST between services
- **Pros:** Simple to implement. Request/response is familiar. Easy to debug.
- **Cons:** Tight coupling — if the Notification Service is down, the Candidate Service call fails. Cascading failures. Slower due to chained HTTP calls.

### Alternative 2: Shared database
- **Pros:** No inter-service communication needed. Simple queries.
- **Cons:** Defeats the purpose of microservices. Schema coupling. No clear ownership. Scaling bottleneck.

## Consequences

### Positive
- Services are decoupled — failures don't cascade.
- New consumers can subscribe to existing events without modifying producers.
- AI workloads are naturally async (queue-based processing).

### Negative
- Eventual consistency instead of immediate consistency.
- Debugging distributed event flows is harder (requires distributed tracing).
- Message ordering and idempotency must be handled explicitly.

## Related ADRs

- ADR-001 (microservices architecture)
- ADR-004 (real-time uses Redis pub/sub, not the message broker)
