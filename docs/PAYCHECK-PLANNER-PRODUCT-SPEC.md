# Paycheck Planner — Product Specification

## Product promise
Help households know where their money went, where it needs to go, and how much they can safely spend before the next paycheck.

## Target customer
Households paid weekly, biweekly, semimonthly, or monthly that need to coordinate bills, planned spending, and shared household purchases. The initial customer is a household that prefers envelope budgeting and wants less manual receipt entry.

## Product principles
1. Accuracy before automation: never silently post uncertain classifications.
2. Paycheck-first: organize cash flow around actual pay dates, not only calendar months.
3. Household privacy: a household's receipts, transactions, balances, and personal rules are private.
4. Explainable categorization: show why a line item received a suggested category and allow correction.
5. Reversible bookkeeping: edits and receipt reprocessing must preserve an audit trail and avoid duplicate charges.
6. Mobile-first, accessible, fast, and usable without bank linking.

## MVP scope
### P0 — Core household budgeting
- Authenticated user accounts and household membership.
- Household owner/admin and member roles.
- Pay schedules: weekly, biweekly, semimonthly, monthly, and custom.
- Paycheck calendar with expected net income and actual received amount.
- Recurring bills with due date, expected amount, status, and paycheck assignment.
- Envelopes with planned allocations, actual spending, available balance, and optional rollover.
- Manual income and expense entries.
- Safe-to-spend calculation that subtracts obligations and planned allocations due before the next payday.
- Household activity history and export.

### P0 — Receipt capture and item-level allocation
- Upload or photograph a receipt.
- Extract merchant, date, subtotal, tax, tip, total, and individual line items.
- Each line item stores raw description, normalized description, quantity, unit price, line total, suggested envelope, confidence, and review status.
- Split a single merchant receipt across multiple envelopes at line-item level.
- Allow a line item to be split manually when one item belongs to more than one envelope.
- Reconcile line items, discounts, tax, and total against the receipt. Flag mismatches.
- User confirms or edits the proposed allocations before posting.
- Posted allocations create balanced ledger entries and update envelope balances exactly once.
- Keep the original receipt private to its household and apply retention/deletion controls.

### P0 — Learning and categorization
- Global product/category knowledge is separate from household rules.
- Household rules override global suggestions.
- User corrections become household rules immediately when the user chooses to save them.
- Cross-household learning is opt-in and uses minimized product/category feedback, not receipt images or transaction amounts.
- Do not publish a global mapping from a single unverified correction.
- Global mappings require confidence thresholds, corroboration from independent households, abuse checks, and a rollback path.
- Category confidence is calibrated against labeled evaluation data; model-generated confidence alone is not treated as ground truth.
- Low-confidence items require review.

### P1 — Family and household experience
- Invite members by secure invitation.
- Shared envelope balances and receipt history.
- Attribution of who scanned or edited a transaction.
- Notifications for low envelopes and bills due before payday.

### P1 — Integrations
- Bank transaction import, only after manual and receipt workflows are reliable.
- Subscription billing and plan entitlements.
- Export to CSV.

## Explicitly out of scope for first release
- Investment advice, credit scoring, lending, bill payment, money movement, tax preparation.
- Automatic bank transfers.
- Public sharing of receipt images or household transactions.
- Training a foundation model on raw customer receipts.
- Unlimited receipt scanning without cost controls.

## Initial categorization behavior
- High confidence: suggest auto-allocation, but keep user-visible review and undo.
- Medium confidence: require one-tap confirmation.
- Low confidence: require manual category selection.
- Thresholds must be tuned using a representative test set; initial numeric thresholds are configuration, not a promise of accuracy.

## Core success metrics
- Receipt total reconciliation rate.
- Item-level category precision and correction rate.
- Percentage of receipts posted without manual rework.
- Time from photo capture to confirmed posting.
- Weekly active households.
- 4-week household retention.
- Envelope balance accuracy.
- Paid conversion and monthly churn.

## Acceptance criteria for receipt posting
1. The sum of item allocations plus allocated tax/discount adjustments equals the receipt total.
2. A receipt cannot be posted twice.
3. Every posted amount is traceable to a receipt and line item.
4. Corrections reverse or amend prior ledger effects; they do not silently overwrite history.
5. A household member cannot read another household's receipt, line items, rules, or balances.
6. A global learning contribution contains no name, address, card data, receipt image, household ID, transaction amount, or household balance.
