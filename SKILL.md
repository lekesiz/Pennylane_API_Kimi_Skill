---
name: pennylane-api
description: Use when writing code that calls the Pennylane API v2, debugging Pennylane integration errors, or designing SDKs and clients for Pennylane
---

# Pennylane API

## Overview

Pennylane is a French accounting/finvoicing SaaS. Its public REST API is documented at `https://pennylane.readme.io/`. API v1 is deprecated; all new work should target **API v2**.

## Base URL & Authentication

- **Base URL:** `https://app.pennylane.com/api/external/v2`
- **Auth:** `Authorization: Bearer <TOKEN>`
- **Token types:**
  - Company API token (single company)
  - Firm API token (accounting firm, multi-company)
  - OAuth 2.0 access token (marketplace integrations)

## Scopes

Endpoints require granular OAuth-style scopes. Common scopes:

| Scope | Typical access |
|-------|--------------|
| `customers:all` / `customers:readonly` | Customers |
| `suppliers:all` / `suppliers:readonly` | Suppliers |
| `products:all` / `products:readonly` | Products |
| `customer_invoices:all` / `customer_invoices:readonly` | Customer invoices |
| `supplier_invoices:all` / `supplier_invoices:readonly` | Supplier invoices |
| `quotes:all` / `quotes:readonly` | Quotes |
| `billing_subscriptions:all` / `billing_subscriptions:readonly` | Billing subscriptions |
| `ledger_entries:all` / `ledger_entries:readonly` | Ledger entries/lines |
| `ledger_accounts:all` / `ledger_accounts:readonly` | Ledger accounts |
| `journals:all` / `journals:readonly` | Journals |
| `file_attachments:all` | File uploads |
| `transactions:all` / `transactions:readonly` | Bank transactions |

The legacy `ledger` scope is deprecated and replaced by the granular scopes above plus `file_attachments:all`.

## Pagination

- Most list endpoints use **cursor pagination**.
- Response shape: `{ "items": [...], "has_more": bool, "next_cursor": "..." }`
- Pass the next cursor as `?cursor=<value>` and page size as `?limit=<1-100>`.
- Some older ledger endpoints still expose deprecated `page`/`per_page` during the 2026 migration.

## Filtering & Sorting

- Filter query: `?filter=[{"field":"external_reference","operator":"eq","value":"ACME_001"}]`
- Common operators: `eq`, `not_eq`, `lt`, `lteq`, `gt`, `gteq`, `in`, `not_in`, `start_with`.
- Sort query: `?sort=id` (ascending) or `?sort=-id` (descending).

## Rate Limits

- Default: **4 requests/second** across endpoints.
- Customer invoice endpoints: **2 requests/second**.
- Exceeding limits returns HTTP `429`; implement exponential backoff.

## 2026 API Migration

Pennylane is rolling out breaking changes through 1 July 2026. Opt in/out with:

```http
X-Use-2026-API-Changes: true
```

or query param `?use_2026_api_changes=true`. Major changes:

- `ledger` scope removed; use granular scopes.
- Cursor pagination replaces offset pagination on ledger-related endpoints.
- Ledger entry IDs no longer have a 3-digit suffix.
- `journal_id`/`ledger_account_id` become nested objects (`journal`, `ledger_account`).
- `ledger_attachment_id` becomes `file_attachment_id`; use `POST /file_attachments`.

## Endpoint Groups

| Group | Example endpoints |
|-------|-------------------|
| Auth/Profile | `GET /me` |
| Customers | `GET /customers`, `POST /company_customers`, `POST /individual_customers` |
| Suppliers | `GET /suppliers`, `POST /suppliers` |
| Products | `GET /products`, `POST /products` |
| Customer Invoices | `GET /customer_invoices`, `POST /customer_invoices`, `PUT /customer_invoices/{id}/finalize` |
| Supplier Invoices | `GET /supplier_invoices`, `POST /supplier_invoices/import` |
| Quotes | `GET /quotes`, `POST /quotes` |
| Billing Subscriptions | `GET /billing_subscriptions`, `POST /billing_subscriptions` |
| Commercial Documents | `GET /commercial_documents` |
| Purchase Requests | `GET /purchase_requests`, `POST /purchase_requests/imports` |
| Categories | `GET /categories`, `GET /category_groups` |
| Ledger Accounts | `GET /ledger_accounts`, `POST /ledger_accounts` |
| Journals | `GET /journals`, `POST /journals` |
| Ledger Entries | `GET /ledger_entries`, `POST /ledger_entries`, `POST /ledger_entry_lines/lettering` |
| Transactions | `GET /transactions`, `POST /transactions` |
| Banking | `GET /bank_accounts`, `GET /bank_establishments` |
| Mandates | `GET /sepa_mandates`, `GET /gocardless_mandates` |
| E-Invoices | `POST /e-invoices/imports` |
| File Attachments | `GET /file_attachments`, `POST /file_attachments` |
| Exports | `POST /exports/fecs`, `POST /exports/general_ledgers` |
| Fiscal Years / Reports | `GET /fiscal_years`, `GET /trial_balance` |
| Changelogs | `GET /changelogs/customer_invoices`, `GET /changelogs/ledger_entry_lines` |
| Webhooks | `GET /webhook_subscription`, `POST /webhook_subscription` |

For the full endpoint catalog with methods, paths, and scopes, see `endpoints.md` next to this file.

## Common Mistakes

| Mistake | Correct approach |
|---------|-----------------|
| `POST /customers` to create a customer | Use `POST /company_customers` or `POST /individual_customers`; `/customers` is list-only. |
| `country` in address objects | Use `country_alpha2`. |
| `eq` on `emails` filter | Use `in` operator on the `emails` field. |
| Passing numeric amounts | Pass amount fields as strings (e.g., `"1500.00"`). |
| Reusing `external_reference` | Generate a unique reference per document. |
| Assuming idempotency | Creation endpoints are **not** idempotent; deduplicate on your side. |
| Importing an invoice without uploading PDF first | Call `POST /file_attachments` first, then use the import endpoint. |
| Forgetting scopes after migration | Replace `ledger` with `journals:*`, `ledger_accounts:*`, `ledger_entries:*`, `file_attachments:all`. |
