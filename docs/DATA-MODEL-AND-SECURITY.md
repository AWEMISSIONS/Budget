# Paycheck Planner — Data Model and Security Notes

## Money and ledger model
- Store all monetary values as integer cents.
- Keep planned envelope allocations separate from actual posted spending.
- An envelope balance is derived from opening/rollover balance + allocations - posted debits + credits/reversals.
- Do not treat a planned bill as a cleared transaction.
- Pending, imported, and posted transactions have distinct states.
- A receipt posting operation must be atomic.

## Household access model
- A user may belong to multiple households.
- household_members is the authorization source.
- Roles: owner, admin, member, read_only.
- Household owners manage invitations and billing.
- Members can scan and categorize receipts according to household permissions.
- Read-only members cannot create or alter financial records.
- RLS policies must validate membership for the exact household_id on every read/write.

## Suggested core schema
### households
id, name, base_currency, created_by, created_at

### household_members
id, household_id, user_id, role, status, joined_at

### pay_schedules
id, household_id, name, frequency, next_pay_date, expected_net_cents, timezone

### paychecks
id, household_id, schedule_id, expected_date, actual_date, expected_net_cents, actual_net_cents, status

### envelopes
id, household_id, name, parent_id, monthly_or_pay_period_target_cents, rollover_enabled, active

### envelope_allocations
id, household_id, envelope_id, paycheck_id, planned_cents, allocated_at

### bills
id, household_id, name, expected_cents, due_date_or_rule, envelope_id, assigned_paycheck_id, status

### receipts
id, household_id, uploaded_by, merchant_name, purchased_at, currency, subtotal_cents, tax_cents, tip_cents, total_cents, processing_status, storage_path, posted_at, fingerprint

### receipt_items
id, household_id, receipt_id, raw_description_private, normalized_description, catalog_id, quantity, unit_price_cents, line_total_cents, suggested_category_id, confidence, review_status, final_envelope_id

### transactions
id, household_id, receipt_id, type, amount_cents, transaction_date, status, created_by, created_at

### transaction_allocations
id, household_id, transaction_id, receipt_item_id, envelope_id, amount_cents

### household_category_rules
id, household_id, matcher_type, matcher_value, envelope_id, created_by, enabled, created_at

### global_product_taxonomy
id, catalog_identifier, normalized_product_class, category_id, confidence, corroboration_count, status, version, updated_at

### categorization_feedback
id, opt_in_consent_version, catalog_identifier, coarse_product_class, category_id, feedback_kind, eligibility_status, created_at

### audit_events
id, household_id, actor_user_id, event_type, entity_type, entity_id, before_summary, after_summary, created_at

## Privacy boundary for shared learning
A household correction is private by default. Cross-household feedback is a separate, explicit opt-in action. The shared taxonomy receives only a minimized product/category signal after eligibility checks. No receipt image, household ID, account identity, line-item basket, exact amount, or payment data is included.

## Critical tests
1. User from Household A cannot SELECT, INSERT, UPDATE, or DELETE Household B rows.
2. A household rule never changes another household's suggestions.
3. A single correction does not directly overwrite a global category.
4. A posted receipt cannot be posted a second time.
5. Receipt allocations reconcile to the grand total to the cent.
6. Editing a posted receipt creates balanced reversals/adjustments and an audit event.
7. A user without opt-in cannot create global learning feedback.
8. Storage access is restricted to household members.
9. A removed member loses access after token/session refresh and server-side membership checks.
