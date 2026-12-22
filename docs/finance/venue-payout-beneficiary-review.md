# Venue Payout Beneficiary Review

**Status:** Backend contract in Findlyts source; a focused finance review UI is now present in `eugeneksenne/fomo-admin-studio-app`. Runtime verification, initial staff bootstrap, full Staff & Security management and approved KYC evidence integration remain outstanding.  
**Permission:** `finance.beneficiary_review` (or `super_user`)  
**Authentication:** Recent TOTP MFA (AAL2, within five minutes)  
**Source of truth:** `fomo_venue_payout_beneficiaries` in Supabase.

## Purpose

A venue's ticket earnings belong to the venue ledger, but withdrawals must be paid to the verified individual Venue Owner. A verified venue claim and phone/email OTP are necessary but do not by themselves establish the legal payout beneficiary.

Admin Studio must provide a protected queue for owner-requested payout-beneficiary reviews. Approval is a compliance decision, not a card-linking action. A linked card never grants beneficiary approval.

## Review queue

The Findlyts Edge Function exposes the following service-backed actions:

- `list_venue_payout_beneficiary_reviews` — returns pending review IDs, venue IDs, owner IDs, current status and timestamps.
- `review_venue_payout_beneficiary` — accepts `verified`, `rejected` or `suspended`, plus a short non-sensitive review note.

Both actions require:
- An active row in `fomo_platform_staff_memberships`.
- Either `role = super_user` or the explicit `finance.beneficiary_review` permission.
- A recent TOTP step-up.
- Server-side service-role execution; the client never receives service credentials.

The table is RLS-enabled and not readable or writable by `anon` or `authenticated`. Do not use `profiles.role`, venue team membership or scanner permissions as platform finance authority.

## Decision rules

- **Pending:** Owner has requested review. Withdrawals remain disabled.
- **Verified:** Only after the reviewer has completed the approved individual identity/legal checks. The server records `verified_at`, `verified_by`, source, audit event and owner notification.
- **Rejected:** Keep withdrawals disabled. Notify the owner to contact support for next steps.
- **Suspended:** Immediately block payout eligibility and notify the owner.
- Re-review or reversal of a prior decision must be audited and must not alter already-requested withdrawal destination snapshots.

## Evidence and privacy

- Do not store identity documents, ID numbers, card PAN, CVV, expiry or Paystack authorization codes in this queue or its review note.
- Store only a non-sensitive reason and the reference to the approved secure verification process, if one is integrated.
- If a third-party KYC provider is adopted, record its decision/reference and verification timestamp, not its raw document payload.
- Review notes are limited to 500 characters and must not contain identity numbers or payment credentials.

## Payout enablement is separate

Beneficiary approval is only one gate. Withdrawals remain disabled until all of the following also pass:

1. The event sale is attributed to the venue-scoped ledger.
2. The earnings release policy confirms provider settlement, event completion, refund-window expiry and risk clearance.
3. The Paystack authorization recipient is active and proven eligible for ZAR transfers for the Findlyts merchant account.
4. The card's 24-hour destination-change hold has elapsed.
5. The owner completes recent TOTP step-up before requesting a withdrawal.
6. The transfer is reconciled through a verified Paystack webhook or server-side verification.

No bank-account fallback is permitted in the Venue Owner payout experience. The separate consumer wallet is unchanged.

## Bootstrap and release gate

`fomo_platform_staff_memberships` is fail-closed. No platform finance reviewer is implicitly created from a profile or venue role. The initial `super_user` membership must be provisioned through a trusted service-role operation after the platform operator is verified. Do not ship the Admin Studio review screen as usable until that membership exists and the permission checks are tested.

**Current gap:** The focused beneficiary-review UI now exists in `eugeneksenne/fomo-admin-studio-app` and calls the protected Edge Function using only the public Supabase key and signed-in user session. It supports queue refresh, fresh TOTP step-up, approve/reject/suspend decisions and non-sensitive review notes. The broader Admin Studio shell, staff membership management UI, initial Super User bootstrap and approved KYC evidence workflow still need implementation. The backend actions and database contract live in `eugeneksenne/findlyts_official`.
