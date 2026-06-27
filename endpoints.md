# Pennylane API v2 Endpoint Catalog

Generated: 2026-06-27T22:03:20Z | Total paths: 120 | Total operations: 165

Base URL: `https://app.pennylane.com/api/external/v2`

OpenAPI spec: `https://pennylane.readme.io/openapi/accounting.json`


## Authentication & Profile

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/me` | User Profile | - |

## Customers

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/company_customers/{id}` | Retrieve a company customer | customers:all, customers:readonly |
| GET | `/api/external/v2/customers` | List customers (company and individual) | customers:all, customers:readonly |
| GET | `/api/external/v2/customers/{customer_id}/categories` | List categories of a customer | customers:readonly, customers:all |
| GET | `/api/external/v2/customers/{customer_id}/contacts` | List contacts of a customer | customers:all, customers:readonly |
| GET | `/api/external/v2/customers/{id}` | Retrieve a customer | customers:all, customers:readonly |
| GET | `/api/external/v2/individual_customers/{id}` | Retrieve an individual customer | customers:all, customers:readonly |
| POST | `/api/external/v2/company_customers` | Create a company customer | customers:all |
| POST | `/api/external/v2/individual_customers` | Create an individual customer | customers:all |
| PUT | `/api/external/v2/company_customers/{id}` | Update a company customer | customers:all |
| PUT | `/api/external/v2/customers/{customer_id}/categories` | Categorize a customer | customers:all |
| PUT | `/api/external/v2/individual_customers/{id}` | Update an individual customer | customers:all |

## Suppliers

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/suppliers` | List suppliers | suppliers:all, suppliers:readonly |
| GET | `/api/external/v2/suppliers/{id}` | Retrieve a supplier | suppliers:all, suppliers:readonly |
| GET | `/api/external/v2/suppliers/{supplier_id}/categories` | List categories of a supplier | suppliers:readonly, suppliers:all |
| POST | `/api/external/v2/suppliers` | Create a Supplier | suppliers:all |
| PUT | `/api/external/v2/suppliers/{id}` | Update a supplier | suppliers:all |
| PUT | `/api/external/v2/suppliers/{supplier_id}/categories` | Categorize a supplier | suppliers:all |

## Products

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/products` | List products | products:all, products:readonly |
| GET | `/api/external/v2/products/{id}` | Retrieve a product | products:all, products:readonly |
| POST | `/api/external/v2/products` | Create a product | products:all |
| PUT | `/api/external/v2/products/{id}` | Update a product | products:all |

## Customer Invoices

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/customer_invoices` | List customer invoices | customer_invoices:all, customer_invoices:readonly |
| GET | `/api/external/v2/customer_invoices/{customer_invoice_id}/appendices` | List appendices of a customer invoice | customer_invoices:all, customer_invoices:readonly |
| GET | `/api/external/v2/customer_invoices/{customer_invoice_id}/categories` | List categories of a customer invoice | customer_invoices:all, customer_invoices:readonly |
| GET | `/api/external/v2/customer_invoices/{customer_invoice_id}/custom_header_fields` | List custom header fields for a customer invoice | customer_invoices:all, customer_invoices:readonly |
| GET | `/api/external/v2/customer_invoices/{customer_invoice_id}/invoice_line_sections` | List invoice line sections for a customer invoice | customer_invoices:all, customer_invoices:readonly |
| GET | `/api/external/v2/customer_invoices/{customer_invoice_id}/invoice_lines` | List invoice lines for a customer invoice | customer_invoices:all, customer_invoices:readonly |
| GET | `/api/external/v2/customer_invoices/{customer_invoice_id}/matched_transactions` | List matched transactions for a customer invoice | customer_invoices:all, customer_invoices:readonly |
| GET | `/api/external/v2/customer_invoices/{customer_invoice_id}/payments` | List payments for a customer invoice | customer_invoices:all, customer_invoices:readonly |
| GET | `/api/external/v2/customer_invoices/{id}` | Retrieve a customer invoice | customer_invoices:all, customer_invoices:readonly |
| POST | `/api/external/v2/customer_invoices` | Create a customer invoice | customer_invoices:all |
| POST | `/api/external/v2/customer_invoices/create_from_quote` | Create a customer invoice from a quote | customer_invoices:all |
| POST | `/api/external/v2/customer_invoices/e_invoices/imports` | Import a customer e-invoice | customer_invoices:all |
| POST | `/api/external/v2/customer_invoices/import` | Import an invoice with file attached | customer_invoices:all |
| POST | `/api/external/v2/customer_invoices/{customer_invoice_id}/appendices` | Upload an appendix for a customer invoice | customer_invoices:all |
| POST | `/api/external/v2/customer_invoices/{customer_invoice_id}/matched_transactions` | Match a transaction to a customer invoice | customer_invoices:all |
| POST | `/api/external/v2/customer_invoices/{id}/link_credit_note` | Link a credit note to a customer invoice | customer_invoices:all |
| POST | `/api/external/v2/customer_invoices/{id}/send_by_email` | Send a customer invoice by email | customer_invoices:all |
| PUT | `/api/external/v2/customer_invoices/{customer_invoice_id}/categories` | Categorize a customer invoice | customer_invoices:all |
| PUT | `/api/external/v2/customer_invoices/{id}` | Update a customer invoice | customer_invoices:all |
| PUT | `/api/external/v2/customer_invoices/{id}/finalize` | Turn the draft invoice into a finalized invoice. | customer_invoices:all |
| PUT | `/api/external/v2/customer_invoices/{id}/mark_as_paid` | Mark a customer invoice as paid | customer_invoices:all |
| PUT | `/api/external/v2/customer_invoices/{id}/update_imported` | Update an Imported customer invoice | customer_invoices:all |
| DELETE | `/api/external/v2/customer_invoices/{customer_invoice_id}/matched_transactions/{id}` | Unmatch a transaction to a customer invoice | customer_invoices:all |
| DELETE | `/api/external/v2/customer_invoices/{id}` | Delete draft invoice | customer_invoices:all |

## Customer Invoice Templates

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/customer_invoice_templates` | List customer invoice templates | customer_invoice_templates:readonly |

## Supplier Invoices

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/supplier_invoices` | List supplier invoices | supplier_invoices:all, supplier_invoices:readonly |
| GET | `/api/external/v2/supplier_invoices/{id}` | Retrieve a supplier invoice | supplier_invoices:all, supplier_invoices:readonly |
| GET | `/api/external/v2/supplier_invoices/{supplier_invoice_id}/categories` | List categories of a supplier invoice | supplier_invoices:all, supplier_invoices:readonly |
| GET | `/api/external/v2/supplier_invoices/{supplier_invoice_id}/invoice_lines` | List invoice lines for a supplier invoice | supplier_invoices:all, supplier_invoices:readonly |
| GET | `/api/external/v2/supplier_invoices/{supplier_invoice_id}/matched_transactions` | List matched transactions for a supplier invoice | supplier_invoices:all, supplier_invoices:readonly |
| GET | `/api/external/v2/supplier_invoices/{supplier_invoice_id}/payments` | List payments for a supplier invoice | supplier_invoices:all, supplier_invoices:readonly |
| POST | `/api/external/v2/supplier_invoices/e_invoices/imports` | Import a supplier e-invoice | supplier_invoices:all |
| POST | `/api/external/v2/supplier_invoices/import` | Import a supplier invoice with a file attached | supplier_invoices:all |
| POST | `/api/external/v2/supplier_invoices/{supplier_invoice_id}/linked_purchase_requests` | Link a purchase request to a supplier invoice | supplier_invoices:all |
| POST | `/api/external/v2/supplier_invoices/{supplier_invoice_id}/matched_transactions` | Match a transaction to a supplier invoice | supplier_invoices:all |
| PUT | `/api/external/v2/supplier_invoices/{id}` | Update a supplier invoice | supplier_invoices:all |
| PUT | `/api/external/v2/supplier_invoices/{id}/validate_accounting` | Validate the accounting of a supplier invoice | supplier_invoices:all |
| PUT | `/api/external/v2/supplier_invoices/{supplier_invoice_id}/categories` | Categorize a supplier invoice | supplier_invoices:all |
| PUT | `/api/external/v2/supplier_invoices/{supplier_invoice_id}/e_invoice_status` | Update e-invoice status for a supplier invoice | supplier_invoices:all |
| PUT | `/api/external/v2/supplier_invoices/{supplier_invoice_id}/payment_status` | Update a supplier invoice payment status | supplier_invoices:all |
| DELETE | `/api/external/v2/supplier_invoices/{supplier_invoice_id}/matched_transactions/{id}` | Unmatch a transaction to a supplier invoice | supplier_invoices:all |

## Quotes

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/quotes` | List quotes | quotes:all, quotes:readonly |
| GET | `/api/external/v2/quotes/{id}` | Retrieve a quote | quotes:all, quotes:readonly |
| GET | `/api/external/v2/quotes/{quote_id}/appendices` | List appendices of a quote | quotes:all, quotes:readonly |
| GET | `/api/external/v2/quotes/{quote_id}/invoice_line_sections` | List invoice line sections for a quote | quotes:all, quotes:readonly |
| GET | `/api/external/v2/quotes/{quote_id}/invoice_lines` | List invoice lines for a quote | quotes:all, quotes:readonly |
| POST | `/api/external/v2/quotes` | Create a quote | quotes:all |
| POST | `/api/external/v2/quotes/{id}/send_by_email` | Send a quote by email | quotes:all |
| POST | `/api/external/v2/quotes/{quote_id}/appendices` | Upload an appendix for a quote | quotes:all |
| PUT | `/api/external/v2/quotes/{id}` | Update a quote | quotes:all |
| PUT | `/api/external/v2/quotes/{id}/update_status` | Update status of a quote | quotes:all |

## Billing Subscriptions

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/billing_subscriptions` | List billing subscriptions | billing_subscriptions:all, billing_subscriptions:readonly |
| GET | `/api/external/v2/billing_subscriptions/{billing_subscription_id}/invoice_line_sections` | List the invoice line sections of a billing subscription | billing_subscriptions:all, billing_subscriptions:readonly |
| GET | `/api/external/v2/billing_subscriptions/{billing_subscription_id}/invoice_lines` | List invoice lines for a billing subscription | billing_subscriptions:all, billing_subscriptions:readonly |
| GET | `/api/external/v2/billing_subscriptions/{id}` | Get a billing subscription | billing_subscriptions:all, billing_subscriptions:readonly |
| POST | `/api/external/v2/billing_subscriptions` | Create a billing subscription | billing_subscriptions:all |
| PUT | `/api/external/v2/billing_subscriptions/{id}` | Update a billing subscription | billing_subscriptions:all |

## Commercial Documents

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/commercial_documents` | List commercial documents | commercial_documents:all, commercial_documents:readonly |
| GET | `/api/external/v2/commercial_documents/{commercial_document_id}/appendices` | List appendices of a commercial document | commercial_documents:all, commercial_documents:readonly |
| GET | `/api/external/v2/commercial_documents/{commercial_document_id}/invoice_line_sections` | List invoice line sections for a commercial document | commercial_documents:all, commercial_documents:readonly |
| GET | `/api/external/v2/commercial_documents/{commercial_document_id}/invoice_lines` | List invoice lines for a commercial document | commercial_documents:all, commercial_documents:readonly |
| GET | `/api/external/v2/commercial_documents/{id}` | Retrieve a commercial document | commercial_documents:all, commercial_documents:readonly |
| POST | `/api/external/v2/commercial_documents/{commercial_document_id}/appendices` | Upload an appendix for a commercial document | commercial_documents:all |

## Purchase Requests

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/purchase_requests` | List purchase requests | purchase_requests:all, purchase_requests:readonly |
| GET | `/api/external/v2/purchase_requests/{id}` | Retrieve a purchase request | purchase_requests:all, purchase_requests:readonly |
| POST | `/api/external/v2/purchase_requests/imports` | Import a purchase order. | purchase_requests:all |

## Categories

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/categories` | List categories | categories:all, categories:readonly |
| GET | `/api/external/v2/categories/{id}` | Retrieve a category | categories:all, categories:readonly |
| GET | `/api/external/v2/category_groups` | List category groups | categories:all, categories:readonly |
| GET | `/api/external/v2/category_groups/{category_group_id}/categories` | List categories of a category group | categories:all, categories:readonly |
| GET | `/api/external/v2/category_groups/{id}` | Retrieve a category group | categories:all, categories:readonly |
| POST | `/api/external/v2/categories` | Create a category | categories:all |
| PUT | `/api/external/v2/categories/{id}` | Update a category | categories:all |

## Ledger Accounts

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/ledger_accounts` | List Ledger Accounts | ledger (DEPRECATED), ledger_accounts:readonly, ledger_accounts:all |
| GET | `/api/external/v2/ledger_accounts/{id}` | Get a ledger account | ledger (DEPRECATED), ledger_accounts:readonly, ledger_accounts:all |
| POST | `/api/external/v2/ledger_accounts` | Create a ledger account | ledger (DEPRECATED), ledger_accounts:all |
| PUT | `/api/external/v2/ledger_accounts/{id}` | Update a ledger account | ledger_accounts:all |

## Journals

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/journals` | List journals | ledger (DEPRECATED), journals:readonly, journals:all |
| GET | `/api/external/v2/journals/{id}` | Retrieve a journal | ledger (DEPRECATED), journals:readonly, journals:all |
| POST | `/api/external/v2/journals` | Create a journal | ledger (DEPRECATED), journals:all |

## Ledger Entries & Entry Lines

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/ledger_entries` | List Ledger Entries | ledger (DEPRECATED), ledger_entries:readonly, ledger_entries:all |
| GET | `/api/external/v2/ledger_entries/{id}` | Retrieve a Ledger entry | ledger (DEPRECATED), ledger_entries:readonly, ledger_entries:all |
| GET | `/api/external/v2/ledger_entries/{ledger_entry_id}/ledger_entry_lines` | List ledger entry lines of a Ledger Entry | ledger (DEPRECATED), ledger_entries:readonly, ledger_entries:all |
| GET | `/api/external/v2/ledger_entry_lines` | List ledger entry lines | ledger (DEPRECATED), ledger_entries:readonly, ledger_entries:all |
| GET | `/api/external/v2/ledger_entry_lines/{id}` | Retrieve a Ledger entry line | ledger (DEPRECATED), ledger_entries:readonly, ledger_entries:all |
| GET | `/api/external/v2/ledger_entry_lines/{ledger_entry_line_id}/categories` | List categories of a Ledger Entry line | ledger (DEPRECATED), ledger_entries:readonly, ledger_entries:all |
| GET | `/api/external/v2/ledger_entry_lines/{ledger_entry_line_id}/lettered_ledger_entry_lines` | List ledger entry lines lettered to a given ledger entry line | ledger (DEPRECATED), ledger_entries:readonly, ledger_entries:all |
| POST | `/api/external/v2/ledger_entries` | Create a ledger entry | ledger (DEPRECATED), ledger_entries:all |
| POST | `/api/external/v2/ledger_entry_lines/lettering` | Letter ledger entry lines | ledger (DEPRECATED), ledger_entries:all |
| PUT | `/api/external/v2/ledger_entries/{id}` | Update a ledger entry | ledger (DEPRECATED), ledger_entries:all |
| PUT | `/api/external/v2/ledger_entry_lines/{ledger_entry_line_id}/categories` | Link Analytical Categories to a Ledger Entry line | ledger (DEPRECATED), ledger_entries:all |
| DELETE | `/api/external/v2/ledger_entry_lines/lettering` | Unletter ledger entry lines | ledger (DEPRECATED), ledger_entries:all |

## Transactions

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/transactions` | List transactions | transactions:readonly, transactions:all |
| GET | `/api/external/v2/transactions/{id}` | Retrieve a transaction | transactions:readonly, transactions:all |
| GET | `/api/external/v2/transactions/{transaction_id}/categories` | List categories of a bank transaction | transactions:readonly, transactions:all |
| GET | `/api/external/v2/transactions/{transaction_id}/matched_invoices` | List invoices matched to a bank transaction | transactions:readonly, transactions:all |
| POST | `/api/external/v2/transactions` | Create a transaction | transactions:all |
| PUT | `/api/external/v2/transactions/{id}` | Update a transaction | transactions:all |
| PUT | `/api/external/v2/transactions/{transaction_id}/categories` | Categorize a bank transaction | transactions:all |

## Banking

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/bank_accounts` | List bank accounts | bank_accounts:all, bank_accounts:readonly |
| GET | `/api/external/v2/bank_accounts/{id}` | Retrieve a bank account | bank_accounts:all, bank_accounts:readonly |
| GET | `/api/external/v2/bank_establishments` | List bank establishments | bank_establishments:readonly |
| POST | `/api/external/v2/bank_accounts` | Create a bank account | bank_accounts:all |

## Mandates

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/gocardless_mandates` | List gocardless mandates | customer_mandates:all, customer_mandates:readonly |
| GET | `/api/external/v2/gocardless_mandates/{id}` | Get a Gocardless mandate | customer_mandates:all, customer_mandates:readonly |
| GET | `/api/external/v2/sepa_mandates` | List SEPA mandates | customer_mandates:all, customer_mandates:readonly |
| GET | `/api/external/v2/sepa_mandates/{id}` | Get a SEPA mandate | customer_mandates:all, customer_mandates:readonly |
| POST | `/api/external/v2/gocardless_mandates/mail_requests` | Send a GoCardless mandate email request | customer_mandates:all |
| POST | `/api/external/v2/gocardless_mandates/{gocardless_mandate_id}/associations` | Associate a GoCardless mandate to a customer | customer_mandates:all |
| POST | `/api/external/v2/gocardless_mandates/{gocardless_mandate_id}/cancellations` | Cancel a Gocardless mandate | customer_mandates:all |
| POST | `/api/external/v2/sepa_mandates` | Create a SEPA mandate | customer_mandates:all |
| PUT | `/api/external/v2/sepa_mandates/{id}` | Update a SEPA mandate | customer_mandates:all |
| DELETE | `/api/external/v2/sepa_mandates/{id}` | Delete a SEPA mandate | customer_mandates:all |

## Pro Account Mandates

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/pro_account/mandate_migrations` | List mandate migration candidates | customer_mandates:readonly, customer_mandates:all |
| GET | `/api/external/v2/pro_account/mandates` | List Pro Account payment mandates | customer_mandates:readonly, customer_mandates:all |
| POST | `/api/external/v2/pro_account/mandate_migrations` | Migrate a mandate to Pro Account | customer_mandates:all |
| POST | `/api/external/v2/pro_account/mandate_requests` | Send a Pro Account SEPA mandate request | customer_mandates:all |

## E-Invoices

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| POST | `/api/external/v2/e-invoices/imports` | [BETA] Import e-invoices | e_invoices:all |

## File Attachments

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/file_attachments` | List attachments | file_attachments:all, file_attachments:readonly |
| POST | `/api/external/v2/file_attachments` | Upload a file | file_attachments:all |

## Ledger Attachments (Deprecated)

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/ledger_attachments` | List attachments | ledger |
| POST | `/api/external/v2/ledger_attachments` | Upload a file | ledger |

## Exports

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/exports/analytical_general_ledgers/{id}` | Retrieve an Analytical General Ledger export | exports:agl |
| GET | `/api/external/v2/exports/fecs/{id}` | Retrieve a FEC export | exports:fec |
| GET | `/api/external/v2/exports/general_ledgers/{id}` | Retrieve a General Ledger export | exports:gl |
| POST | `/api/external/v2/exports/analytical_general_ledgers` | Create an Analytical General Ledger export | exports:agl |
| POST | `/api/external/v2/exports/fecs` | Create a FEC export | exports:fec |
| POST | `/api/external/v2/exports/general_ledgers` | Create a General Ledger export | exports:gl |

## Accounting Reports & Fiscal Years

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/fiscal_years` | List Company's Fiscal Years | fiscal_years:readonly |
| GET | `/api/external/v2/trial_balance` | Get the trial balance | trial_balance:readonly |

## PA Registrations

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/pa_registrations` | List PA Registrations | pa_registrations:readonly |

## Changelogs

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/changelogs/customer_invoices` | Get customer invoices changes events | customer_invoices:all, customer_invoices:readonly |
| GET | `/api/external/v2/changelogs/customers` | Get customer changes events | customers:all, customers:readonly |
| GET | `/api/external/v2/changelogs/ledger_entry_lines` | Get ledger entry line change events | ledger (DEPRECATED), ledger_entries:readonly, ledger_entries:all |
| GET | `/api/external/v2/changelogs/products` | Get product change events | products:all, products:readonly |
| GET | `/api/external/v2/changelogs/quotes` | Get quotes changes events | quotes:all, quotes:readonly |
| GET | `/api/external/v2/changelogs/supplier_invoices` | Get supplier invoices changes events | supplier_invoices:all, supplier_invoices:readonly |
| GET | `/api/external/v2/changelogs/suppliers` | Get supplier changes events | suppliers:all, suppliers:readonly |
| GET | `/api/external/v2/changelogs/transactions` | Get transaction change events | transactions:all, transactions:readonly |

## Webhooks

| Method | Path | Description | Scopes |
|--------|------|-------------|--------|
| GET | `/api/external/v2/webhook_subscription` | Get a webhook subscription | - |
| POST | `/api/external/v2/webhook_subscription` | Create a webhook subscription | - |
| PUT | `/api/external/v2/webhook_subscription` | Update a webhook subscription | - |
| DELETE | `/api/external/v2/webhook_subscription` | Delete a webhook subscription | - |

## Notes

- This list covers the Pennylane Company API v2 (accounting.json), which is the primary v2 surface documented on pennylane.readme.io.
- The OpenAPI spec contains 120 paths and 165 operations (some paths expose multiple methods).
- Authentication: Bearer token or OAuth2; scopes are required as listed.
- Pagination is cursor-based for most list endpoints; some legacy ledger endpoints still support offset pagination during the 2026 migration.
- The ledger scope is deprecated and replaced by granular scopes (journals:*, ledger_accounts:*, ledger_entries:*, file_attachments:all).
- POST /api/external/v2/ledger_attachments is deprecated in favor of POST /api/external/v2/file_attachments.
- A separate Firm API exists for accounting firms (multi-company access) but is not included in the public accounting.json spec; it may use /api/external/firm/v2 paths.
- Recent 2026 additions include Factur-X conversion, e-invoicing flows, PA registrations, Pro Account mandates, custom header fields, and supplier e-invoice status updates.
- Rate limits: generally 4 req/s globally and 2 req/s on customer_invoices endpoints.
- Some endpoints are marked as experimental or beta (e.g., e-invoices imports, includes=invoice_lines).
