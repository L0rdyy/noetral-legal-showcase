# Security

## Development status

Noetral Legal is currently in active development. This document describes security principles and engineering priorities. It is not a security certification, an independent assessment, or a statement of regulatory compliance.

## Security principles

- **Tenant isolation:** office-scoped data must be accessible only to authorized members of the relevant office.
- **Least privilege:** application roles and database permissions should grant only the access required for each operation.
- **Authentication and sessions:** identity and session state should be validated on the server for protected operations.
- **Data protection:** confidential information should be minimized and handled according to applicable privacy requirements.
- **Secret management:** credentials, tokens and service-role keys must never be included in public source files or screenshots.
- **Human oversight:** AI-assisted legal workflows should preserve meaningful human review and avoid unauthorized disclosure of sensitive records.

The documented initial architecture uses Supabase Auth, office membership records and PostgreSQL Row Level Security. These mechanisms still require testing and review across all relevant workflows.

## Public repository boundaries

This repository contains product information and high-level technical documentation only. It is not the application source repository and must not contain:

- Real client or case data.
- Credentials, environment files, API keys or session tokens.
- Database dumps, production logs or private configuration.
- Screenshots that disclose confidential records or personal information.

## Reporting a security concern

Please do not publish sensitive vulnerability details, client information or credentials in a public GitHub issue. Use a verified official Noetral contact channel where available, and share only the minimum information necessary to describe the concern.

Official website: [noetral.com.br](https://noetral.com.br/)

A dedicated vulnerability reporting address and response policy have not yet been published in this repository. Do not test against production systems or third-party services without explicit authorization.

[Back to product overview](README.md)
