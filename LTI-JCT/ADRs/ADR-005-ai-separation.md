# ADR-005: Separate AI Services (Python) from Backend (Node.js)

**Date:** 2026-03-22
**Status:** Accepted

## Context

LTI requires AI capabilities (resume parsing, semantic matching, bias detection) that depend on Python ML libraries (scikit-learn, transformers, spaCy). The business logic services use Node.js. These workloads have different scaling profiles — AI is CPU/GPU-intensive and bursty, while business logic is I/O-bound and steady.

## Decision

Run AI services as **separate Python (FastAPI) microservices** that consume jobs from the message broker and scale independently from the Node.js backend services.

## Alternatives Considered

### Alternative 1: Node.js for everything (call Python via subprocess/API)
- **Pros:** Single runtime to manage. Simpler deployment.
- **Cons:** Subprocess calls are fragile. Cannot leverage Python ML ecosystem natively. Scaling AI means scaling everything.

### Alternative 2: Serverless functions for AI
- **Pros:** Pay-per-invocation. Auto-scaling. No servers to manage.
- **Cons:** Cold starts add 5-15s latency. ML model loading is expensive per invocation. Memory limits constrain large models. Vendor lock-in.

## Consequences

### Positive
- AI services scale horizontally based on queue depth, independently of business services.
- Full access to Python ML ecosystem (transformers, pandas, scikit-learn).
- AI team can deploy without affecting backend stability.

### Negative
- Two runtimes to maintain (Node.js + Python).
- AI results are async — not immediate (acceptable for screening, not for real-time features).
- Requires a message broker for job dispatch.

## Related ADRs

- ADR-001 (microservices enable runtime separation)
- ADR-002 (async events for AI job dispatch)
