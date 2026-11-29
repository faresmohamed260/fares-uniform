# Staff POS preorder integration — backend follow-up

Status: OPEN / design contract only. Frontend preview is not a production checkout. No deployment, financial posting or inventory changes authorized by this PR.

## Reuse the existing contract

`fu_preorder` uses `sale.order` / `sale.order.line`, `res.partner`, `account.payment` and native stock pickings. `fu_create_preorder(partner_id, commitment_date, lines, store_location_id)` creates a draft preorder; `fu_record_payment(amount, journal_id, payment_method_line_id, payment_uuid, manual_confirmed)` posts attributable payments; `fu_allocate_ready` and `fu_collect` handle readiness and collection. Payment and collection states are distinct. D-014: the full preorder balance must be zero before any preorder collection. Cash/InstaPay only; manual bank-notification attestation; online-only preorder creation/payment/collection; any positive deposit up to balance. No preorder cancellation/refund policy is approved.

## Integration gates

- [ ] Mixed checkout: split exact variant quantities into immediate `pos.order` and deferred `sale.order` lines, preserving one cashier experience. Revalidate availability excluding reservations, exact prices/taxes/rounding and store scope. Pay immediate items in full; deposit applies only to deferred portion. Define atomicity or a recoverable saga, idempotent creation and payment UUIDs, recovery on disconnect/partial success, and no duplicate money or stock effects. Do not use native POS-sale down-payment path that auto-confirms and launches stock rules.
- [ ] Customer identity: authorized `res.partner` lookup/create, validated required name/phone, normalization and duplicate resolution; privacy and store scope. No customer data stored in browser logs.
- [ ] Pickup suggestion: separate configurable customer promise rule (preview proposes today + 7 calendar days in Cairo, manually overridable); production deadline lead time of 7 days is NOT the same policy. Validate date/time, timezone, overrides, and audit.
- [ ] Payment: map authorized journals/methods, verify cash tender/change, explicit manual InstaPay notification confirmation, no card preorder tender until authorized. Positive deposit bounded by server balance; derive paid/balance from posted payments, never UI totals. Reject offline preorder mutations; handle retries and conflicts. Existing ordinary offline checkout policy remains separate.
- [ ] Receipt: server-authoritative linked sale/preorder/payment references, available/preorder quantities, name/phone, pickup, amount paid, balance; print/reprint only after accepted payment, clear distinction between draft and paid receipt. No preview receipt treated as proof of payment.
- [ ] Preorders dashboard: connect real preorder list/detail, search, payment history, ready/collected/remaining quantities, additional payments and partial collection after full settlement. Server enforces roles and store scope. Production Finished is not Ready; allocate only physical Retail Store stock.
- [ ] Explicitly defer preorder refunds/cancellation and card/wallet integration until policy approved; ordinary-sale refund paths must reject preorder payment records.

## Acceptance tests

Mixed quantities of one variant, all-out-of-stock order, deposit/full/zero/excess validation, customer duplication, pickup rollover/override, reserved stock race, online loss before/after payment, replay/idempotency, partial success recovery, forbidden roles/store, payment proof, no collection with balance, partial collection, receipt reconciliation, EN/AR and native POS regression. Test against exact deployed backend revision before go-live.

Reference: local inspected ERP checkout `a2cac068` on `development/wanda-erp-modernization` (not a remotely available branch at review time); `docs/phases/PHASE_2B_PREORDER_COLLECTION.md`, `docs/phases/PHASE_3A_PREORDER_PRODUCTION.md`, `docs/architecture/STAFF_POS_PARITY_PLAN.md`. Verify deployed revision separately.