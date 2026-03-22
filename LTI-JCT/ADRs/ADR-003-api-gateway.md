# ADR-003: API Gateway as Single Entry Point

**Date:** 2026-03-22
**Status:** Accepted

## Context

The frontend and external integrations need a single, stable URL to access all backend services. Cross-cutting concerns (authentication, rate limiting, routing) must be handled consistently across all services.

## Decision

Use an **API Gateway** (Kong, Traefik, or Nginx) as the single entry point for all client traffic. The gateway handles JWT validation, rate limiting, and routes requests to the appropriate microservice.

## Alternatives Considered

### Alternative 1: Direct client-to-service communication
- **Pros:** Lower latency (no proxy hop). Simpler infrastructure.
- **Cons:** Clients must know individual service URLs. Auth logic duplicated in every service. No centralized rate limiting. CORS management per service.

### Alternative 2: BFF (Backend for Frontend)
- **Pros:** Tailored API per client type (web, mobile). Can aggregate multiple service calls.
- **Cons:** Additional service to build and maintain. Becomes a bottleneck if not careful. Overkill when there's only one frontend (React SPA).

## Consequences

### Positive
- Single URL for all API access. Simplified frontend configuration.
- Centralized auth, rate limiting, and logging.
- Services don't need to handle CORS or TLS termination.

### Negative
- Gateway is a single point of failure (must be highly available).
- Adds latency for every request (~1-5ms per hop).
- Gateway configuration must be kept in sync with service changes.

## Related ADRs

- ADR-001 (microservices require a routing layer)
