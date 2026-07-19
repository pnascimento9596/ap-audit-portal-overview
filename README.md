# AP Audit Portal

AP Audit Portal is a private, production-deployed product with separate operator and client workflows. This repository provides a public overview of the product and its current scope.

## Audit workflow

The portal supports controlled audit-period setup and publication, governed spreadsheet intake, role-specific work queues, document handling, and structured audit history.

Current workflow areas include:

- Credit recovery review, classification, notes, communications, bulk actions, undo, history, and Excel export
- Invoice-validation and RA3 progression, resolutions, acknowledgments, handoff batches, notes, and export
- W-9 coverage, expiration, remediation requests, client upload, operator review, verification, rejection, and exposure reporting
- Remittance intake, deterministic matching, operator confirmation, unmatched work, and reconciliation
- Cash-collection tracking, reversals, source attribution, and an append-only collection ledger
- Recovery dashboards, aging and trend analysis, contributor analysis, and CFO evidence exports

## Governed imports

Spreadsheet imports use reusable column mappings, preflight previews, anomaly and quarantine reporting, token-bound commits, provenance records, idempotency controls, and transactional reconciliation.

Exact remittance references can be matched deterministically. Vendor and amount candidates remain suggestions until an operator confirms them. Ambiguous and unmatched rows remain visible as work items.

## Task queues

Client and administrator queues are derived from the underlying audit records rather than duplicated into a separate task table.

Client work can include credit review, acknowledgments, W-9 uploads, and expired documents. Administrator work can include invoice follow-up, W-9 review, import anomalies, collection follow-up, and unmatched remittances.

## Documents and access

Supporting documents are stored in Cloudflare R2 and delivered through short-lived signed URLs. Uploads use file-signature and MIME validation. Access is tenant-scoped and recorded in the audit history.

The application also includes password reset and change flows, live user revalidation, explicit session extension, database-backed rate limiting, content-security policy enforcement, sanitization, and structured audit logging.

## Operations

Release and recovery work includes health checks, structured monitoring, managed migrations, restore ledgers and runbooks, object-storage reconciliation, additive backups, and restore rehearsal.

Validation covers unit and component behavior, disposable-PostgreSQL integration, route contracts, migrations, accessibility, and browser workflows.

## Technology

| Layer | Technology |
|---|---|
| Framework | Next.js 16 App Router and React 19 |
| Language | TypeScript in strict mode |
| Database | Neon PostgreSQL with Drizzle ORM |
| Storage | Cloudflare R2 |
| Email | Resend |
| Testing | Vitest, Testing Library, PostgreSQL integration suites, Playwright, and axe |
| Deployment | Vercel |

```mermaid
flowchart LR
    Intake["Credits, invoices, W-9s, and remittances"] --> Preflight["Preflight, mapping, and provenance"]
    Preflight --> Work["Client and operator queues"]
    Work --> Recovery["Review, matching, collections, and remediation"]
    Recovery --> Evidence["Audit history, exports, and CFO evidence"]
```

## Access

[Contact Paulo Nascimento](mailto:paulo@pnascimento.dev)

This is a showcase repository. The source code is maintained privately.

Built by [Paulo Nascimento](https://github.com/pnascimento9596)
