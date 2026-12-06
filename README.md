# Noetral Legal

**Legal management software for modern law firms.**

[![Status](https://img.shields.io/badge/Status-Active%20Development-7C3AED?style=flat-square)](ROADMAP.md)
[![Website](https://img.shields.io/badge/Noetral-Website-7C3AED?style=flat-square)](https://noetral.com.br/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs)](https://nextjs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-181818?style=flat-square&logo=supabase)](https://supabase.com/)

## Overview

Noetral Legal is a multi-tenant SaaS platform being developed by Noetral Technologies to help law firms centralize their daily operations. The goal is to bring client records, legal cases, documents, appointments, financial workflows and notifications into one cohesive workspace.

The product is currently in active development. This repository provides a public overview of the product, its technical direction and its development roadmap. The application source code is maintained separately in a private repository.

## Product capabilities

| Capability | Status |
| --- | --- |
| Authentication and office registration | Initial implementation |
| Multi-tenant office membership and user roles | Initial implementation |
| Client management and search | Initial implementation |
| Case management | Planned / implementation to be confirmed |
| Calendar and appointments | Planned / implementation to be confirmed |
| Document management | Planned / implementation to be confirmed |
| Financial workflows | Planned / implementation to be confirmed |
| CRM, notifications and external integrations | Roadmap; individual features may be in development |

The status of each module reflects the documented development baseline, not a claim of production readiness. See the [roadmap](ROADMAP.md) for the intended scope.

## Technology stack

| Layer | Technology |
| --- | --- |
| Application | Next.js, React, TypeScript |
| Server-side runtime | Node.js |
| Database | PostgreSQL (Supabase) |
| Authentication | Supabase Auth |
| Tenant access control | Office memberships, application roles and PostgreSQL Row Level Security (RLS) |
| Version control | Git and GitHub |

## AI development direction

Noetral Legal is exploring how language models and document intelligence could support legal professionals while keeping them in control of decisions and sensitive information.

Potential use cases include:

- Summarization and structured extraction from legal documents.
- Natural language search across authorized office records.
- Context-aware drafting assistance with human review.
- Classification and summarization of case updates.
- Workflow automation with explicit user approval where appropriate.

The roadmap includes evaluating model APIs, including xAI's Grok API, using synthetic or otherwise authorized data and measuring quality, privacy and cost. These are proposed integrations, not features claimed to be currently available or an existing partnership with any AI provider.

## Product preview

Public screenshots and a product demonstration will be added after review to ensure that no real client data, credentials or confidential information is exposed.

## Documentation

- [Architecture](ARCHITECTURE.md) — application structure, tenant model and intended integration boundaries.
- [Development roadmap](ROADMAP.md) — product priorities and planned capabilities.
- [Security](SECURITY.md) — security principles, limitations and responsible disclosure.

## About Noetral

Noetral Technologies is an independent technology initiative focused on software products, intelligent automation and practical digital transformation.

- Website: [noetral.com.br](https://noetral.com.br/)
- Developer: [Pedro Garcia](https://github.com/L0rdyy)

---

This is a public product showcase, not an open-source release of the Noetral Legal application.
