<p align="center">
  <img src="assets/branding/noetral-legal-logo.png" alt="Noetral Legal — Gestão Jurídica" width="207" />
</p>

<h1 align="center">Noetral Legal</h1>

<p align="center"><strong>One workspace for modern law firms.</strong></p>

<p align="center">
  A multi-tenant legal management SaaS by Noetral Technologies.<br />
  Built to bring clients, legal operations and financial workflows together.
</p>

<p align="center">
  <a href="https://noetral.com.br/">Website</a> ·
  <a href="#product-preview">Product Preview</a> ·
  <a href="ARCHITECTURE.md">Architecture</a> ·
  <a href="ROADMAP.md">Roadmap</a> ·
  <a href="SECURITY.md">Security</a>
</p>

<p align="center">
  <a href="ROADMAP.md"><img alt="Status: Active development" src="https://img.shields.io/badge/status-active%20development-7C3AED?style=flat-square" /></a>
  <img alt="Product: Multi-tenant SaaS" src="https://img.shields.io/badge/product-multi--tenant%20SaaS-252238?style=flat-square" />
  <img alt="Domain: Legal technology" src="https://img.shields.io/badge/domain-legal%20technology-252238?style=flat-square" />
</p>

---

## Overview

Noetral Legal is an independent software product in active development, designed to centralize the daily operations of law firms. Its goal is to combine client records, legal cases, appointments, deadlines, documents, notifications and financial workflows within a cohesive, office-scoped workspace.

This repository is a public product showcase. The application source code is maintained separately in a private repository.

## Product preview

The following screenshots show the actual Portuguese-language application interface. Identifying account and record details have been obscured for public presentation. Visible screens do not by themselves establish that every underlying workflow has been completed or tested.

### 01 · Workspace Dashboard

An overview of upcoming commitments, overdue deadlines, pending tasks, office indicators and quick actions.

<p align="center">
  <img src="assets/screenshots/dashboard.png" alt="Noetral Legal dashboard showing task and deadline indicators, agenda, office overview and quick actions" width="100%" />
</p>

### 02 · Client Management

An office-scoped client directory with individual and company records, search, status filtering and record actions.

<p align="center">
  <img src="assets/screenshots/clients.png" alt="Noetral Legal client directory with search, filters, active status and client actions; identifying details obscured" width="100%" />
</p>

### 03 · Financial Management

A preview of the financial workspace, including monthly income, expenses, balances, receivables, cash flow and transaction categories.

<p align="center">
  <img src="assets/screenshots/finance.png" alt="Noetral Legal financial workspace with monthly summaries, transaction filters and empty state" width="100%" />
</p>

## Product capabilities

| Area | Development status |
| --- | --- |
| Authentication and office registration | Initial implementation |
| Multi-tenant office membership and user roles | Initial implementation |
| Client management and search | Initial implementation; interface shown above |
| Workspace dashboard | Interface shown above |
| Financial management | Interface preview available; end-to-end workflows to be verified |
| Cases, deadlines, calendar, service records and documents | Product scope; individual implementation status to be confirmed |
| CRM, notifications and external integrations | Roadmap; individual features may be in development |

The project remains in active development. See the [roadmap](ROADMAP.md) for planned capabilities and release-readiness priorities.

## Technology stack

<p>
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
  <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-181818?style=flat-square&logo=supabase" />
</p>

The initial architecture uses Next.js, React and TypeScript with server-side application logic, Supabase Auth and PostgreSQL. Office memberships, application roles and Row Level Security (RLS) form the initial tenant access-control design. Cross-tenant isolation and permissions require ongoing verification before production use.

Read the [technical architecture](ARCHITECTURE.md) and [security principles](SECURITY.md) for more detail.

## AI development direction

Noetral Legal is exploring practical AI-assisted workflows that keep legal professionals in control of sensitive information and decisions.

| Planned use case | Goal |
| --- | --- |
| Document intelligence | Summarize documents and extract structured information |
| Natural language search | Find information within authorized office records |
| Context-aware assistance | Support drafting and review with human oversight |
| Case update intelligence | Classify and summarize legal case updates |
| Workflow automation | Assist with repetitive tasks under appropriate authorization |

We plan to evaluate language model APIs, including xAI's Grok API, using synthetic or otherwise authorized data and measuring quality, privacy, latency and cost. These are planned experiments, not currently available AI features or an existing provider partnership.

## Documentation

| Document | Description |
| --- | --- |
| [Architecture](ARCHITECTURE.md) | Application design, multi-tenancy and integration boundaries |
| [Development roadmap](ROADMAP.md) | Product priorities and future capabilities |
| [Security](SECURITY.md) | Security principles, limitations and responsible disclosure |

## About Noetral

Noetral Technologies is an independent technology initiative focused on software products, intelligent automation and practical digital transformation.

- **Website:** [noetral.com.br](https://noetral.com.br/)
- **Developer:** [Pedro Garcia](https://github.com/L0rdyy)

---

<p align="center"><strong>Noetral Technologies</strong><br />Building technology with purpose.</p>

<p align="center"><sub>Public product showcase · Not an open-source release of Noetral Legal.</sub></p>
