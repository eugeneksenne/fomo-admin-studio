# Venue Earnings Release Operations

**Status:** Database release-policy contract, scheduled source worker and Admin Studio evidence-review UI are committed. No production release policy or worker is enabled.  
**Authority:** Service-role-only operations. No client or venue owner can release pending earnings.

## Default state

The initial ZA/ZAR policy is version 1 with:

- `release_mode = hold_all`
- `reserve_bps = 10000` (full reserve)
- Provider settlement confirmation required
- Event completion required
- Refund-window expiry required
- Risk clearance required
- Verified individual beneficiary required

This is intentionally fail-closed. Card linking, beneficiary approval or a successful customer charge does not make ticket proceeds withdrawable.

## Required release evidence

Before any policy can move from `hold_all`, the platform must have an approved operating policy and a trusted source for each gate:

1. **Provider settlement:** confirmed settlement into the correct Findlyts merchant balance, with a provider settlement reference. A successful card charge alone is not settlement confirmation.
2. **Event completion:** trusted event operations confirmation; not a device clock or venue-owner self-attestation.
3. **Refund exposure:** configured refund window elapsed, no pending/completed ticket returns, refunds or chargebacks.
4. **Risk:** risk/compliance state explicitly cleared.
5. **Beneficiary:** the individual Venue Owner has an approved beneficiary record.
6. **Policy:** active country/currency policy version, release mode and reserve are approved.

The release decision stores the policy version, gate states, expected release timestamp (only when known), reason and audit history.

## Server operations

The Findlyts database exposes service-role-only functions:

- `fomo_venue_earnings_release_update_state` — service-role-only state evaluation.
- `fomo_venue_earnings_release_update_state_audited` — accepts one evidence dimension at a time, stores a non-sensitive evidence reference/note and records the reviewer in the financial audit log. A reviewer cannot update multiple evidence dimensions for the same decision; separate reviewers are enforced using immutable audit history. A confirmed settlement requires a settlement reference.
- `fomo_venue_earnings_release_apply` — creates an immutable `TICKET_SALE_RELEASE` ledger entry, moves the approved amount from pending to available, preserves total earned, and records an audit/owner notification.
- `fomo_venue_ticket_sale_credit` — credits successful venue sales to pending balance and creates a release decision.

The default policy blocks every release. A manual release requires an active approved policy, all configured gates, beneficiary approval, a unique idempotency key and a non-sensitive reason. Automatic policy mode only releases when the trusted state-update path runs after all gates pass; a scheduled sweep/worker is still required for time-based reevaluation.

## Admin Studio implementation

The focused finance module in `eugeneksenne/fomo-admin-studio-app` now provides the pending/held/partially available evidence queue, venue/order context, policy version, amount and reason; per-dimension evidence updates; TOTP step-up; dimension-specific staff permissions; non-sensitive evidence references and notes; audit history display; and an independent manual-release approval action that is shown only when the active policy is `manual`.

The focused finance module also provides dual-control policy proposals and approvals. Policy changes create immutable versions, rebind all outstanding pending/held/partially available earnings in the same country/currency to the approved version, and re-evaluate them transactionally. Mandatory provider-settlement, event-completion, refund-window, risk and beneficiary gates remain enabled. The approval screen displays the estimated impact and warns that automatic mode may release eligible funds immediately. The focused finance module also includes a read-only recovery case and Paystack refund/dispute provider-hold queue. Verified refunds, chargebacks and payment reversals after release create a receivable capped at the released amount for that order. The system debits available venue balance first, then diverts future available credits; open recovery cases block manual and scheduled withdrawals. Pending refunds and verified open Paystack disputes create provider holds that also block withdrawals until terminally resolved. There is no dispute/write-off control in this module. The broader Admin Studio shell remains separate work. Policy proposals require `finance.release_policy_admin`; policy approvals require `finance.release_policy_approve`; manual release approval requires `finance.release_approval` or `super_user`. All require fresh TOTP AAL2. Policy approver must differ from requester; manual release approver must differ from every evidence reviewer on that decision. The SQL wrapper enforces this separation of duties and uses an idempotency key. The UI must continue to provide:
- Pending/held/partially available earnings queue with venue, order, amount, policy version and reason.
- Evidence references and review history (never raw card credentials or identity documents).
- Separate permissions for settlement review, risk clearance and release approval.
- MFA step-up and dual control for policy changes and manual release.
- Preview of pending, released, reserved and available amounts before approval.
- Immutable audit trail and owner notification.
- A visible warning that an approved card recipient does not guarantee ZAR transfer eligibility.

No single reviewer should be able to fabricate provider settlement confirmation and approve the release without the required evidence and audit.

## Explicit blockers

- No Paystack settlement-report reconciliation integration is connected to the release-state function.
- A source-level scheduled release sweep/worker exists, but Cron/Vault setup and deployment are not applied.
- No post-release chargeback receivable/recovery workflow is implemented; therefore the release policy must remain closed until that path is designed and tested.
- The focused earnings-release evidence queue UI exists, but policy configuration, manual release approval and post-release recovery operations are not part of this module yet.
- No live migration has been applied and no production policy has been enabled.

Do not set the policy to `manual` or `automatic`, reduce the reserve, or release funds until all blockers are resolved and adversarial tests pass.
