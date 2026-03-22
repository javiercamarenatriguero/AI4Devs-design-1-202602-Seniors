# ADR-004: WebSocket + Redis for Real-Time Collaboration

**Date:** 2026-03-22
**Status:** Accepted

## Context

The collaborative evaluation use case requires that when an interviewer submits a scorecard or a hiring manager adds a comment, all connected users see the update in real time (<500ms). This is a core differentiator of LTI.

## Decision

Use **WebSocket connections** for client-server real-time communication, backed by **Redis Pub/Sub** to broadcast events across multiple WebSocket server instances.

## Alternatives Considered

### Alternative 1: Server-Sent Events (SSE)
- **Pros:** Simpler than WebSockets. Works over HTTP. No special proxy configuration.
- **Cons:** Unidirectional (server to client only). Client actions still require REST calls. Limited browser connection pool (6 per domain).

### Alternative 2: Polling
- **Pros:** Simplest to implement. No persistent connections. Works everywhere.
- **Cons:** High latency (depends on poll interval). Wasteful — most polls return no data. Does not meet the <500ms requirement for real-time collaboration.

## Consequences

### Positive
- Sub-second updates for scorecards, comments, and pipeline changes.
- Bidirectional communication — clients can send and receive.
- Redis Pub/Sub enables horizontal scaling of WebSocket servers.

### Negative
- WebSocket connections are stateful — requires sticky sessions or Redis-backed state.
- More complex infrastructure than REST-only.
- Clients need reconnection logic for dropped connections.

## Related ADRs

- ADR-002 (async events use the message broker, not Redis pub/sub)
