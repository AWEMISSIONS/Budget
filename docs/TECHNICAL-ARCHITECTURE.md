# Paycheck Planner — Technical Architecture

## Proposed stack
- Frontend: responsive TypeScript web application, installable as a Progressive Web App.
- Backend: Supabase Auth, Postgres, Storage, and Edge Functions.
- Receipt extraction: provider adapter so OCR vendors can be evaluated and swapped; no vendor lock-in in domain logic.
- AI categorization: deterministic rules + shared product taxonomy + household rules + model-assisted fallback.
- Payments: Stripe subscriptions after MVP validation.
- Hosting: static/PWA frontend with secure server-side API calls.

## System boundaries
1. Browser/mobile client: capture receipt, display budgets, confirm allocations.
2. Auth and household service: identities, invitations, roles, household membership.
3. Receipt ingestion function: validates upload, calls OCR provider, normalizes extracted data.
4. Categorization service: applies household rules, global taxonomy, merchant context, and confidence policy.
5. Ledger service: validates totals and posts balanced allocation entries idempotently.
6. Shared knowledge service: accepts only eligible, minimized, opt-in feedback; never exposes household data.
7. Subscription service: enforces server-side entitlements and usage limits.

## Core entities
- profiles
- households
- household_members
- pay_schedules
- paychecks
- envelopes
- envelope_allocations
- bills
- receipts
- receipt_items
- transactions
- transaction_allocations
- household_category_rules
- global_product_taxonomy
- categorization_feedback
- audit_events
- subscriptions
- usage_events

## Data ownership and isolation
- Every household-owned row carries household_id.
- All exposed tables have Row Level Security enabled.
- Access is granted only to authenticated members of the row's household, with role checks for administrative changes.
- Do not use user-editable profile metadata as an authorization source.
- Global taxonomy is read-only to ordinary clients. Writes flow through a validated server-side function.
- Do not expose service-role or secret keys in the browser.
- Storage paths are household-scoped and protected by storage policies.
- Views exposed through the API must use security_invoker where supported, or be kept in a non-exposed schema with restricted grants.

## Receipt and ledger invariants
- A receipt has a processing state: uploaded, extracting, needs_review, approved, posted, failed, or deleted.
- Posting is transactional and idempotent.
- A posted receipt's allocations must reconcile to its total.
- Use integer minor currency units (cents) for all money calculations.
- Preserve raw OCR extraction separately from user-approved normalized values.
- Corrections append audit events and ledger reversals/adjustments.
- Duplicate detection uses household-scoped receipt fingerprints and amount/date/merchant heuristics; never use a global fingerprint that reveals a household's activity.

## Shared learning privacy design
- Default: no cross-household contribution until a user explicitly opts in.
- Never upload raw receipt images to the shared knowledge system.
- Never share merchant transaction totals, tax, tip, timestamps, exact purchase basket, household identifiers, or personal rules.
- Prefer normalized catalog identifiers (e.g. UPC/GTIN) plus coarse product class and category label.
- For free-text descriptions without a stable product identifier, apply minimization and aggregation; do not expose the original receipt line text globally.
- A correction from one household affects that household immediately, but only enters global review after opt-in and eligibility checks.
- Global mappings need corroboration from multiple independent households and a quality review/automated abuse controls.
- Maintain mapping provenance, confidence, version, and rollback history.
- Provide a way to withdraw future contributions and remove eligible feedback where feasible; disclose limits for already aggregated data.

## Security and reliability requirements
- Validate MIME type, file size, and image dimensions.
- Malware scanning and rate limits for uploads.
- Short-lived signed upload/download URLs.
- Secrets only in server-side environment.
- Rate-limit receipt OCR and AI requests by account and plan.
- Log security events without logging receipt contents or sensitive financial details.
- Backups and tested restore procedure.
- Automated tests for RLS cross-household isolation, ledger reconciliation, idempotency, and correction workflows.

## Build sequence
1. Product shell and local demo data.
2. Supabase project, auth, household model, and RLS.
3. Pay schedule, paycheck, envelope, bill, and ledger schema.
4. Manual transaction workflow and safe-to-spend calculations.
5. Receipt upload and OCR provider adapter.
6. Categorization, review UI, and household rules.
7. Shared taxonomy and privacy-preserving feedback pipeline.
8. Family invitations, audit log, and usage limits.
9. Subscription billing and public launch readiness.
