# Development roadmap

Noetral Legal is in active development. This roadmap communicates the product direction and intended priorities. It does not commit to release dates or imply that planned features are already available. The current codebase has not been independently reviewed for this document.

## Phase 1 — SaaS foundation

Initial implementation documented:

- User authentication and office registration.
- Office membership and application role model.
- Client registration, editing, search and status management.
- Initial application navigation and workspace interface.

Next priorities:

- Verify tenant isolation, role permissions and critical workflows with automated tests.
- Improve onboarding, validation and error handling.

## Phase 2 — Core legal operations

Planned scope; current implementation status to be confirmed:

- Legal case registration and client associations.
- Calendar, appointments and deadlines.
- Client-related documents and service records.
- Expenses, fees and financial management.
- Notification center and unread notification tracking.
- Office settings and billing management.

## Phase 3 — Integrations and automation

Planned and subject to provider availability and applicable requirements:

- Legal case data integration using appropriate, authorized sources.
- Monitoring and communication of case updates.
- WhatsApp notifications with appropriate user consent and provider configuration.
- CRM and business workflow automation.
- Integration settings and operational monitoring.

## Phase 4 — AI-assisted legal operations

Exploratory initiatives:

- Document summarization and structured information extraction.
- Natural language search over authorized records.
- Context-aware drafting and workflow assistance.
- Summarization and classification of case updates.
- Evaluation of language model APIs, including xAI's Grok API.

AI experiments should be evaluated for output quality, privacy, authorization, latency and cost. Legal decisions and sensitive outputs should remain subject to qualified human review.

## Release readiness

Before production availability, prioritize security testing, cross-tenant authorization checks, privacy requirements, backup and recovery validation, and operational monitoring. Dates and detailed release commitments will be communicated when confirmed.

[Back to product overview](README.md)
