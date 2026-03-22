# ADR-001: Microservices Architecture

**Date:** 2026-03-22
**Status:** Accepted

## Context

LTI needs an architecture that allows independent scaling of AI workloads (compute-intensive) vs. business logic (I/O-intensive), and enables teams to deploy and iterate on services independently.

## Decision

Adopt a **microservices architecture** with 5 backend services (Node.js) and 2 AI services (Python), each owning its domain data and communicating via REST (sync) or message broker (async).

## Alternatives Considered

### Alternative 1: Monolith
- **Pros:** Simpler deployment, easier debugging, lower initial complexity, faster to build MVP.
- **Cons:** Cannot scale AI and business logic independently. Single codebase couples all domains. Mixing Node.js and Python in one process is not viable.

### Alternative 2: Modular Monolith
- **Pros:** Clean domain boundaries within a single deployable. Simpler ops than microservices.
- **Cons:** Still cannot separate Node.js and Python runtimes. Scaling is all-or-nothing. Eventual extraction to microservices adds migration cost later.

## Consequences

### Positive
- AI services (Python) and business services (Node.js) scale independently.
- Teams can deploy services without coordinating releases.
- Technology flexibility per service.

### Negative
- Higher operational complexity (service discovery, distributed tracing, network failures).
- Data consistency requires event-driven patterns instead of simple transactions.
- Requires Kubernetes or equivalent orchestration from day one.

## Related ADRs

- ADR-002 (event-driven communication between services)
- ADR-005 (AI service separation)
