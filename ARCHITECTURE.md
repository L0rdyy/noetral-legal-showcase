# Architecture

## Scope and status

Noetral Legal is being developed as a web-based multi-tenant SaaS. This document describes its documented initial technical baseline and intended architecture. It does not constitute an audit of the current codebase or a guarantee of production readiness.

## High-level design

```mermaid
flowchart TD
    U[Law firm users] --> W[Next.js web application]
    W --> A[Supabase Auth]
    W --> S[Server-side application logic]
    S --> D[(PostgreSQL / Supabase)]
    D --> R[Office membership and RLS policies]
    S -. planned .-> I[External integration boundary]
    I -. planned .-> M[AI model APIs]
    I -. planned .-> E[Legal and messaging services]
```

Solid lines describe the initial architectural approach. Dotted lines describe planned integration boundaries. This is a conceptual diagram, not a deployment or network map.

## Application layer

The application uses Next.js App Router, React and TypeScript. Server-side logic handles authenticated office context and application operations. The interface is designed to support separate functional modules while sharing navigation and authentication.

## Multi-tenant data model

The initial tenancy model separates offices from users and associates users with offices through membership records. Memberships define application roles such as administrator, lawyer and assistant. A user may belong to more than one office; access to office data must depend on verified membership and the permissions appropriate to that office.

```mermaid
erDiagram
    USER ||--o{ OFFICE_MEMBERSHIP : holds
    OFFICE ||--o{ OFFICE_MEMBERSHIP : contains
    OFFICE ||--o{ CLIENT : manages
```

This diagram is intentionally simplified. Entity names are conceptual and do not disclose the private database schema.

## Authentication and authorization

Supabase Auth provides the initial authentication mechanism. PostgreSQL Row Level Security (RLS) is part of the initial access-control design, alongside server-side authorization and role checks.

The intended access boundary is the office. All tenant-scoped reads and writes must be checked against authenticated membership. Cross-tenant isolation, role permissions and session behavior require explicit testing before production deployment.

## Future integrations

External services should be accessed through server-side integration boundaries. Planned examples include legal case data providers, messaging services and language model APIs. Integration work should consider authentication, rate limits, retries, cost controls, data minimization and auditability.

For AI-assisted workflows, the intended design is to limit model context to authorized data, treat external content as untrusted, and require human review for sensitive legal outputs or actions. Evaluation should use synthetic or authorized test data.

## Engineering priorities

- Maintain tenant isolation across application modules and data access paths.
- Validate inputs on the server and enforce least privilege.
- Keep credentials and provider API keys out of public repositories and browser bundles.
- Add automated checks for critical authentication and business workflows.
- Validate deployment, observability, recovery and data retention before production use.

## Further reading

[Product overview](README.md) | [Roadmap](ROADMAP.md) | [Security principles](SECURITY.md)
