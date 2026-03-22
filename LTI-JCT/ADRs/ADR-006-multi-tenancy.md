# ADR-006: Multi-Tenancy via PostgreSQL Row-Level Security

**Date:** 2026-03-22
**Status:** Accepted

## Context

LTI is a SaaS platform serving multiple organizations. Each organization's data (candidates, requisitions, scorecards) must be strictly isolated. A data leak between tenants would be a critical security and compliance failure.

## Decision

Implement multi-tenancy using **PostgreSQL Row-Level Security (RLS)** with `organization_id` on every table. RLS policies enforce isolation at the database level, making it impossible for application bugs to leak data across tenants.

## Alternatives Considered

### Alternative 1: Database per tenant
- **Pros:** Strongest isolation. Easy to reason about. Simple backup/restore per tenant.
- **Cons:** Operational nightmare at scale — hundreds of databases to manage, migrate, and monitor. Connection pooling is complex. Cost scales linearly with tenants.

### Alternative 2: Schema per tenant
- **Pros:** Good isolation within one database. Easier migrations than DB-per-tenant.
- **Cons:** Schema migrations must be applied N times. Connection pool fragmentation. Most ORMs don't support dynamic schema switching well.

### Alternative 3: Application-level filtering (WHERE organization_id = ?)
- **Pros:** Simplest to implement. No special database configuration.
- **Cons:** A single missing WHERE clause leaks all tenant data. No database-level enforcement. Relies entirely on developer discipline.

## Consequences

### Positive
- Database enforces isolation — even buggy application code cannot access other tenants' data.
- Single database, single schema — simple operations, migrations, and connection pooling.
- Shared infrastructure keeps costs low for a startup.

### Negative
- RLS policies add slight query overhead (~1-2%).
- All queries must set the `app.current_organization_id` session variable.
- Very large tenants may require eventual sharding.

## Related ADRs

- ADR-001 (microservices share the PostgreSQL cluster with per-service schemas)
