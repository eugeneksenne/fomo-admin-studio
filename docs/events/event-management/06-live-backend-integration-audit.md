---
title: "Event Management Live Backend Integration Audit"
version: "1.0.0"
status: "Profile/order security, persistent venue partnerships and official event links deployed; event creation classification/location and ticketing integration pending"
project: "findlyts"
project_ref: "mcunpkwlenpcewaovrqu"
database: "PostgreSQL 17.6"
audit_date: "2026-12-20"
---

# Event Management — Live Backend Integration Audit

## 1. Executive result

**Gate: PARTIALLY UNBLOCKED. Profile/order security remediations and the persistent venue partnership request/approval backend have been applied and regression assertions pass. Event creation/publication integration and authoritative ticket/payment contracts remain blocked.**

The initial inspection was read-only. A subsequent targeted production security migration was applied on 2026-12-20 and recorded in the application repository at `supabase/migrations/20261220125013_event_management_profile_and_approval_security.sql`. It changed profile trigger/policy/privilege configuration and event-approval RPC grants/search paths; it did not alter application data or the six-step event wizard.

The live backend already contains meaningful Creator Studio, venue-claim, event-approval and ticket-management infrastructure. The correct direction is to reuse and reconcile those contracts, not create duplicate account, venue or ticket systems.

However, the current backend does not yet match the newly specified persistent organiser-to-venue partnership model, and there are security/permission gaps that must be addressed before relying on the existing flows.

## 2. What already exists

### 2.1 Organiser identity and profile foundation

Live structures observed:
- `public.profiles` — user identity and public profile fields, including display name, bio, avatar, city, phone, email, website and social links.
- `public.creator_accounts` — creator roles and account kind, with optional brand identity/contact fields.
- `public.creator_role_verifications` — role-specific verification state and evidence.
- `public.companies` and `public.company_memberships` — organisation identity, legal name, registration number, contact/social information, verification state and member roles/permissions.
- `creator_apply_role(p_role)` — creates the creator account/role application foundation.
- `creator_submit_verification(p_role, p_evidence)` — submits role evidence; the client can submit/re-submit but does not approve itself.
- `creator_my_profile()` and `creator_save_profile(...)` — read and update the user's creator profile/social information.

**Implication:** Individual organiser onboarding should reuse the existing FOMO profile, creator account and role-verification model. Organisation organisers should be reconciled with the existing company and company-membership model. Do not create a parallel organiser login or duplicate profile table without proving that the existing structures cannot support the agreed profile contract.

**Gap:** The current role model is generic Creator Studio role application/verification. The requested organiser registration also needs an explicit organiser-facing profile completion/status experience and clear capability gates. The live objects alone do not prove that the full organiser onboarding UX, representative authority process or required access gates are implemented.

### 2.2 Venue ownership and verification

Live structures/functions observed:
- `public.venues` — canonical venue records.
- `public.venue_claims` — claimant, venue, claim status, registered contact, evidence and review state.
- `public.creator_role_verifications` and `public.creator_verification_audit`.
- `creator_submit_claim_v2(...)`, `creator_review_venue_claim(...)`, and the existing OTP challenge functions.
- Claim approval requires registered-contact OTP verification and checks for an existing canonical venue owner before setting `venues.claimed_by`.

**Implication:** Reuse this claim/verification workflow as the prerequisite for venue owners to approve organiser connections. Do not create a second venue-ownership or claim system.

### 2.3 Event-centred approval already exists

Live structures observed:
- `public.event_venue_approval_requests` — request is tied to an `event_id`, `venue_id` and `creator_user_id`.
- `public.event_proposal_versions` — versioned event proposal snapshots.
- `public.event_approval_audit_log` — decision and transition history.
- `event_venue_approval_submit`, `event_venue_approval_decide`, `event_venue_approval_inbox`, `event_venue_approval_mine`, `event_venue_approval_detail`, `event_venue_approval_resubmit`, `event_venue_approval_withdraw`, and `event_publication_gates`.

The current approval flow is **event-specific**: an organiser manages an event, submits that event for approval at a venue, and the venue owner/authorised manager approves or rejects that event proposal.

**Important distinction:** This is not a persistent organiser-to-venue partnership. The inspected schema did not show a durable connection record granting an organiser permission to use a venue for future events.

The new product requirement is a persistent organiser-to-venue/branch connection, approved once by the verified venue owner, so the organiser can select that venue for future Venue Events. Do not mislabel the current event approval request as that persistent partnership.

**Required architecture decision:** Introduce/reuse a separately governed persistent relationship only after a full schema/migration review. The event publication gate must then recognise the active relationship. Decide explicitly whether event-specific approval remains as an additional optional gate or is no longer required when a valid partnership exists. Do not silently require two approvals for the same relationship.

### 2.4 Event creation and event permissions

Live structures/functions observed:
- `public.events` includes `organizer_id`, `created_by`, `venue_id`, `event_type`, `lifecycle`, `state`, `visibility`, location and timezone fields.
- `creator_create_event(...)` creates an event draft and uses an idempotency key.
- `creator_my_events()` returns events the user owns or has event-read capability for.
- `creator_event_capabilities(event_id)` and `creator_has_event_capability(...)` resolve owner/team permissions.
- Event owners currently receive a broad capability set including event read/edit, order viewing, refund management, door management and ticket scanning. Staff capabilities are derived from their venue/event assignment and permissions.

**Blocking mismatch:** `creator_create_event(...)` rejects a non-owner's non-null `p_venue_id` by calling `creator_owns_venue(p_venue_id)`. The new Event Organiser flow requires selecting a canonical venue with an approved organiser-venue connection, not claiming venue ownership. Therefore the current create function cannot directly support the specified Screen 2 canonical venue selection for an ordinary paired organiser.

The function can create a draft with no canonical `venue_id` if a custom `venue_name` is supplied; the event-specific approval submit function can later attach the venue. That is a different sequence from the agreed wizard contract, which selects and confirms the canonical venue in the existing location step.

**Required fix:** Reconcile the server-side event-create/venue-association contract so an active, scoped organiser-venue connection authorises selection of that canonical venue. Do this behind the existing wizard interface. Do not redesign or change the six-step wizard's screens, fields, order or UX.

### 2.5 Ticket sales and orders

Live structures/functions observed:
- `public.orders` includes event ID, creator ID, buyer name, amount, status, quantity, refund status, refunded timestamp, currency and timestamps.
- `public.tickets` includes event ID, holder, status, price paid, purchase time, ticket type, order ID, scan data, transfer data and refund timestamp.
- `creator_ticket_orders(event_id)` returns orders after checking `event.view_orders`.
- `creator_ticket_summary(event_id)` returns ticket counts by type/status and issued, scanned, refunded and transferred counts.

**Important metric gap:** The current summary function counts ticket records and statuses. It does not establish a complete payment-capture, refund settlement, chargeback or payout-ledger contract. The presence of `orders.amount` and `orders.status` alone is not proof that amounts represent captured/settled funds or that all payment states are reconciled.

The current summary also does not itself prove the requested definition of confirmed paid tickets. Before exposing confirmed sales/revenue, reconcile ticket status to the authoritative order/payment state and test partial refunds, failed payments, duplicate issuance, ticket transfers and currency handling.

**Implication:** The Ticket Sales specification's integration gate is correct. Implement verified ticket/order counts only where their semantics are proven. Keep gross captured sales, refunds, chargebacks and net settlement unavailable until an authoritative payment/ledger contract is identified.

## 3. Findings requiring action

### F-01 — Persistent venue partnership data model and request/approval RPCs

**Status: RESOLVED — live migration applied and read-only regression assertions passed.**

Migration: `20261220131313_persistent_venue_partnerships.sql` in `eugeneksenne/findlyts_official`.

Implemented:
- Persistent exact-venue/branch request, active partnership and append-only audit tables.
- User or verified-company organiser principal, with server-side role/membership/permission checks.
- Verified canonical venue owner only can approve, decline or revoke. Venue staff/managers cannot decide partnership requests in the initial release.
- Idempotent create, mine, inbox, detail, decide, withdraw, list and revoke RPCs.
- Atomic partnership activation, audit events and in-app notifications.
- RLS enabled, direct client table access revoked, authenticated-only protected RPC grants and internal owner-check helpers.

The existing event-scoped approval flow remains intact for legacy and one-off cases. The new persistent model is not yet connected to event creation or publication; that is tracked separately under F-02.

### F-02 — Event creation still rejects paired non-owner organisers

**Severity: High — functional blocker; partnership helper now deployed**

The current `creator_create_event` implementation still permits a non-null venue only when `creator_owns_venue` returns true. The new `creator_can_use_venue_for_event(p_venue_id,p_company_id)` helper now resolves an exact active partnership for an approved individual organiser or verified company principal, while keeping personal venue ownership separate from company authority. The create/update/publication RPCs do not yet call this helper.

**Action:** Wire the helper into the existing create/update/venue-assignment/publication server operations only after the event record-class and principal payload mapping is approved. Preserve the existing wizard UX and legacy event-specific approval behaviour.

### F-03 — Profile `account_type` privilege guard

**Status: RESOLVED — migration applied and regression assertion passed.**

**Severity: High — authorization gap**

The live profile privilege trigger compares many protected fields on UPDATE, including `is_staff`, `role`, `is_creator`, verification and trust fields, but does not compare `NEW.account_type` with `OLD.account_type`.

The authenticated role has UPDATE privilege on `profiles.account_type`, and the column constraint allows values including `event_organiser`. The self-update RLS policy is row-scoped to the user's own profile, but row ownership alone does not protect privileged columns.

The event publication gate separately checks approved `creator_role_verifications`, which is an important additional control. Nevertheless, a client-controlled account-type field must not be used as an authoritative organiser permission.

**Remediation applied:** The profile trigger now rejects client-side changes to `account_type` on UPDATE and non-null `account_type` values on client INSERT. The trusted signup trigger and trusted server-side operations remain able to provision server-managed values. The live regression assertion verifies the trigger definition. The application must still treat approved creator-role verification and server capabilities—not `account_type`—as authoritative.

### F-04 — Profile INSERT privilege boundary

**Status: RESOLVED — migration applied and regression assertions passed.**

**Severity: Critical to verify before release**

The live `profiles` table has a self-insert policy. The inspected privilege-field trigger is a BEFORE UPDATE trigger; no corresponding BEFORE INSERT protection was observed. Authenticated users have INSERT privilege on protected profile columns. The `is_staff()` helper trusts `profiles.is_staff`.

This establishes a potentially dangerous insert path if an authenticated account can reach a state where its profile row does not yet exist or must be recreated: the self-insert policy checks the row ID but does not itself prohibit privileged values.

**Remediation applied:** Removed the two client profile INSERT policies and revoked INSERT from `PUBLIC`, `anon` and `authenticated`. The profile guard now also runs BEFORE INSERT OR UPDATE and rejects non-default privilege values, including `account_type`, from untrusted database roles. The existing `auth.users` → `handle_new_user()` SECURITY DEFINER signup trigger was verified to remain installed. Live assertions confirm no client INSERT privilege or INSERT policy remains.

### F-05 — Event approval SECURITY DEFINER function grants

**Status: RESOLVED for the eight event-approval RPCs.**

**Severity: High — security hardening required**

The inspected `event_venue_approval_*` functions are SECURITY DEFINER and their ACL includes the PUBLIC execute grant (`=X`) as well as authenticated execution. They currently contain `auth.uid()` and venue-approval checks, which reduce exposure, but PUBLIC execution is unnecessary for authenticated organiser/venue-owner workflows and is not least privilege. Their configured search path is `public`.

**Remediation applied:** EXECUTE was revoked from PUBLIC and `anon` and granted to `authenticated` for all eight `event_venue_approval_*` RPCs. Their SECURITY DEFINER search paths are now pinned to `pg_catalog, public, auth, pg_temp`. Live privilege checks confirm `anon` cannot execute any of the eight and `authenticated` can execute them. Their existing internal `auth.uid()`, ownership and venue-approver checks were retained.

**Remaining wider project issue:** Supabase's security advisor still reports many other anonymous-executable SECURITY DEFINER functions, plus unrelated critical findings. Those were not bulk-modified because they span other product domains and require separate ownership/contract review.

### F-09 — Company workspace is not connected to event ownership or publishing

**Severity: High — organisation organiser blocker**

The Android Creator Studio already supports company creation, company verification, membership invitations, company switching and an `activeCompanyId` workspace context. However, the event creation path does not carry that company context:
- `CreatorStudioViewModel.publishEvent()` calls `repo.publishEvent(retryDraft)`.
- `CreatorStudioRepository.publishEvent()` calls `source.createEvent(retryDraft)`.
- `SupabaseCreatorStudioSource.createEvent()` calls `creator_create_event` without a company ID.
- `creator_event_capabilities` resolves individual event owner and staff capabilities, not company membership.
- `event_publication_gates` checks individual creator role verification, not company verification.

As a result, selecting a company workspace does not currently establish company ownership for events, and company verification/member permissions are not proven to govern event creation, access or publication.

**Action:**
- Carry the selected company principal end-to-end from ViewModel to repository, source and server RPC.
- Add an explicit company principal to company-owned events while preserving `created_by` as the actual user actor.
- Extend event capabilities to check active company membership and the company's explicit permissions.
- Require approved company verification before company-owned events can publish.
- Keep financial, refund, ticket and analytics access limited to the corresponding company permissions.
- Never infer the active company from whichever membership happens to be returned first.

### F-10 — Wizard step-count source-of-truth conflict

**Severity: Medium — traceability blocker; protected UI remains unchanged**

The source set currently disagrees:
- The Admin Studio workstream and the user's explicit no-touch instruction refer to an already-built six-step creation flow.
- The Android implementation declares `WIZARD_STEPS = 9` and renders nine step titles.
- The canonical Event Management Master and Creation/Editing specs describe a universal nine-step wizard.
- The canonical field matrix calls its sequence seven screens in its introduction and acceptance criteria, while its body enumerates seven numbered screens.

This is a documentation/source-of-truth conflict. It is not permission to redesign or change the wizard.

**Action:** Do not alter the existing wizard UI, fields, order or behaviour during this backend work. Record the current implementation and canonical documents as evidence, and obtain an explicit product decision on which step-count reference is authoritative before any client-side wizard change. Backend work must preserve the existing payload until that decision is made.

### F-11 — Event record class is not represented separately in the live event model

**Severity: High — product-rule and publication-gate blocker**

The canonical [Event Types and Categories specification](../../fomo_specs/discover_screen/07_events/EVENT_TYPES_AND_CATEGORIES_SPEC.md) distinguishes the event **record class** (Venue Event, Public Event or Tour Stop) from category, subcategory, event format, tags and visibility. The live `events` table has no separate `record_class` field.

The protected six-step Admin Studio contract explicitly makes Screen 1 Event Type a Venue Event/Public Event selector. However, the inspected Android `EventDraft.eventType` is a free-text descriptive value. The current Android payload sends examples such as “Club night”, “Concert” and “Festival” as `p_event_type` to `creator_create_event`. The six-step selector and Android payload therefore do not currently map to the same backend field. It is not safe to repurpose this legacy field as record class, nor to infer record class from `venue_id`: a Public Event can still have a confirmed physical location.

**Action:**
- Preserve the current `event_type` payload and its legacy values until a reviewed mapping exists.
- Define a separate canonical `record_class` contract for Venue Event, Public Event and Tour Stop, including stable database keys, location semantics and Tour Stop parent requirements.
- Reconcile the field matrix, actual Android wizard payload and canonical taxonomy before changing any client field or server constraint.
- Keep public/private visibility independent.
- Enforce record class in create/update/publication RPCs only after the approved field mapping is represented and tested. Do not change wizard screens, fields, order or behaviour as part of this backend work.

### F-06 — Ticket purchase, issuance and financial sales contract is not deployed end-to-end

**Severity: Critical — ticket-sales launch blocker**

Live Supabase inspection found:
- `public.orders`: 0 rows.
- `public.tickets`: 1 row, not linked to an order.
- `public.fomo_provider_events`: 1 row.
- `public.fomo_ledger_entries`: 1 row.
- `public.fomo_ticket_returns`: 0 rows.

There is no live order history from which to validate paid sales totals.

The Android checkout source calls `fomo_ticket_purchase_quote` and `fomo_create_ticket_order`, but neither function exists in the live database. The corresponding repository migrations `20261029140000_fomo_ticket_purchase_issuance.sql` and `20261029160000_fomo_ticket_scan_and_inventory_hold.sql` are present in GitHub but absent from the live Supabase migration history.

The live `fomo_payments_apply_provider_event` function records provider events and credits the organiser ledger, but the deployed version does not mark the order paid or issue tickets. The later repository migration that adds that behaviour is not deployed.

The current `creator_ticket_summary` counts ticket records, while `creator_ticket_orders` returns order rows without the Android `TicketOrder` model mapping payment status. It is not yet a trustworthy sales dashboard.

**Action:**
- Reconcile and deploy the ticket purchase/order/hold/issuance pipeline only after reviewing and correcting the missing migrations.
- Make order creation server-priced, idempotent and buyer-bound.
- Mark an order paid and issue tickets only after verified provider success.
- Validate provider amount and currency against the exact order before ledger credit and ticket issuance.
- Filter or explicitly label pending/failed/paid/refunded orders in the organiser workspace.
- Calculate captured sales from the immutable organiser ledger entries, not client-provided order amounts or ticket counts alone.
- Keep net revenue/refunds unavailable until actual refund/chargeback accounting is connected.
- Add authenticated buyer order-read access without granting buyer order-write access.
- Do not display sales as zero merely because the purchase pipeline is not deployed; show unavailable/not connected.

### F-07 — Broad event-owner capabilities need explicit product review

**Severity: Medium/High — permission-model review**

`creator_event_capabilities` grants the event owner a broad set that includes viewing orders, managing refunds, managing door operations and scanning tickets. This may be intentional for an event owner, but it must be checked against the new organiser/organisation/team model and the explicit venue-owner data boundary.

**Action:** Confirm the capability matrix for individual organisers, company owners/members, venue owners, venue managers and event staff. A venue connection must not add event order/buyer/refund capabilities. Any venue access to attendee/check-in data must be a separate event-scoped grant.

### F-08 — Event workspace query and lifecycle contract needs a final reconciliation

**Severity: Medium — integration requirement**

`creator_my_events()` is the existing organiser event-list entry point and returns up to 200 authorised events. It orders by start time descending. The management landing specification requires distinct Upcoming, Live and Drafts collections, server-authoritative lifecycle state, and a Draft list ordered by last edit.

**Action:** Confirm whether the client can safely filter the returned records or whether the query contract needs status-aware pagination/filtering. Ensure the 200-row cap cannot silently hide events and Draft ordering uses a reliable updated/edited timestamp. Do not infer Live from device time.

### F-12 — Authenticated clients could directly create and mutate orders

**Status: RESOLVED — production migration applied and regression assertions passed.**

Live metadata confirms:
- `orders_own` is an `ALL` policy for authenticated users with `creator_id = auth.uid()`.
- The authenticated database role has INSERT, UPDATE and DELETE privileges on `public.orders`.
- The live `orders` table therefore allows a user to directly create or alter order rows under their own creator ID, bypassing the server-priced checkout RPC that the Android source explicitly intends to use.
- The intended server-side order-creation RPC is currently missing from production.

The Android ticket purchase source explicitly states that client-side order insertion would allow a one-line price-tampering exploit and uses an RPC instead. The live database policy contradicts that security contract.

**Remediation applied:** Migration `20261220130737_event_ticket_order_write_guard_and_buyer_read.sql`:
- Added `orders.buyer_id` with a profile FK and buyer index.
- Removed the broad `orders_own` ALL policy.
- Replaced it with separate organiser and buyer SELECT-only policies.
- Revoked direct INSERT/UPDATE/DELETE on `orders` from PUBLIC, anon and authenticated.
- Revoked direct INSERT/UPDATE/DELETE on `tickets` from client roles.

Live privilege checks confirm client DML is denied while scoped SELECT remains. The committed regression test passed against the live database. Order writes must now use trusted server-side operations. This closes the direct-write vulnerability; it does not deploy the missing purchase RPCs or prove payment integrity.

### F-13 — Organiser refund action does not move money

**Severity: Critical — false financial-success state**

The Android ViewModel documents `refundOrder()` as “No money moves in-app — this records the refund.” The live `creator_refund_order` RPC changes order status to `REFUNDED`, sets `refund_status='refunded'`, voids ticket credentials and restores inventory. It does not call Paystack's refund API and does not credit the buyer's wallet.

The deployed `fomo-payments` Edge Function has no refund action. Therefore the current organiser UI can report “Refunded” while the buyer has not received a provider refund or wallet credit.

**Action:**
- Do not expose this operation as a successful financial refund.
- Until a real provider refund or explicitly approved wallet-credit contract is implemented, disable the organiser refund action or relabel the operation as a non-financial ticket/order void with an accurate confirmation.
- Keep order/ticket cancellation, provider refund, buyer wallet credit and organiser ledger reversal as distinct auditable outcomes.
- Never set `refund_status='refunded'` until the chosen refund destination confirms the money movement.

### F-14 — Provider payment amount and currency are not matched to the order

**Severity: Critical — payment verification gap**

The live `fomo_payments_apply_provider_event` RPC receives Paystack amount, currency and status in `p_payload`, but the deployed function ignores those values when crediting the organiser ledger. It derives the credited amount from `orders.amount` and treats `charge.success` as sufficient.

**Action:**
- Lock the referenced order.
- Verify the provider reference maps to that exact order.
- Compare provider amount (integer cents) and currency against the expected order amount/currency.
- Require a successful provider status and a pending, eligible order state.
- Only then credit the ledger, mark the order paid and issue tickets in one transaction.
- Record mismatches for reconciliation without issuing tickets or crediting earnings.

### F-15 — Ticket purchase quote/order functions do not enforce event availability

**Severity: High — purchase eligibility gap in unapplied migrations**

The repository's proposed purchase quote and order functions select an active ticket tier and check its sale window/inventory, but do not enforce the event's lifecycle and visibility before allowing checkout. Because these functions are SECURITY DEFINER, table RLS visibility alone is not a sufficient guard.

**Action:** Require the event to be in an explicitly purchasable lifecycle and visibility state before returning `canBuy=true` or creating an order. Preserve an explicit invitation/entitlement route if private or invite-only sales are a supported product requirement; do not make them public by bypassing RLS.

### F-16 — Inventory hold expiry is not scheduled, and holds are counted as sold

**Severity: High — inventory and reporting accuracy gap**

The unapplied inventory-hold migration creates `fomo_release_stale_orders(integer)` and grants it to service_role, but the live `cron.job` list contains no stale-ticket-order release job and the function is absent from the live database.

That migration also increments `event_ticket_tiers.quantity_sold` when it creates a pending payment hold. The Android Creator Studio UI displays `quantitySold` as “Sold”, so pending unpaid reservations would be reported as completed sales.

**Action:**
- Use separate sold and reserved counters, or provide a server-computed split that the UI labels accurately.
- Reserve inventory atomically under a tier row lock.
- Release expired pending holds on a reliable scheduled job.
- Convert a reservation to sold only after verified payment and ticket issuance.
- Ensure a failed payment, expired hold or replay cannot oversell or double-release inventory.

### F-20 — Public Event confirmed coordinates are not persisted by the current create/update RPC path

**Severity: High — Public Event location and map integrity blocker**

The six-step Create Event specification requires Public Event organisers to enter a physical place name and address, resolve coordinates, inspect the map pin and explicitly confirm the event location. The live `events` table has nullable `latitude` and `longitude` columns, and Android `EventDraft` has latitude/longitude properties. However:
- Android `SupabaseCreatorStudioSource.createEvent` does not include latitude or longitude in its `creator_create_event` payload.
- The live `creator_create_event` RPC signature has no latitude/longitude arguments and does not write those columns.
- Android `updateEvent` and live `creator_update_event` do not accept or update a canonical venue ID or confirmed coordinates.

As a result, the current backend cannot persist the confirmed Public Event pin required by the six-step location specification, and venue/location edits cannot reliably update the canonical association.

**Action:**
- Preserve the six-step UX and map-confirmation flow.
- Add a reviewed create/update contract for `record_class`, canonical venue/place association, public place name/address, confirmed latitude/longitude and timezone.
- Validate coordinates and location-kind semantics server-side; never trust raw device GPS without explicit pin confirmation.
- Add compatibility handling for existing events with missing coordinates.
- Do not enable Public Event publication or venue partnership gates on assumptions about missing location data.

### F-21 — Android official-links payload was ahead of the live event RPC schema

**Status: RESOLVED — additive production migrations applied and schema/grants verified.**

**Severity: Critical — event create/edit RPC contract mismatch**

The Android `SupabaseCreatorStudioSource.createEvent` and `updateEvent` calls send `p_official_links`. Before remediation, the live `creator_create_event` and `creator_update_event` signatures did not accept that named parameter, and `public.events.official_links` did not exist. The repository already contained the intended column and RPC migrations, but neither migration was present in the live migration history.

A PostgREST RPC call with a named argument absent from the exposed function signature cannot be resolved. Therefore the Android create/edit payload and live database contract were inconsistent.

**Remediation applied on 2026-12-20:**
- Added `public.events.official_links jsonb not null default '{}'::jsonb`.
- Deployed `validate_event_official_links(jsonb)` with HTTPS-only URL and platform-host validation.
- Updated `creator_create_event` and `creator_update_event` to accept and persist the Android `p_official_links` argument.
- Reapplied least-privilege grants: authenticated execution only; anon execution denied.
- Recorded the deployed changes in `findlyts_official` migrations `20261220132251_add_event_official_links.sql` and `20261220132311_creator_event_official_links_rpc.sql`.

**Verified:** The live column exists; both RPC signatures now include `p_official_links jsonb`; authenticated can execute the RPCs and anon cannot. This resolves the official-links parameter/column mismatch only. It does not prove full event create/edit success, venue partnership integration, record-class enforcement or Public Event coordinate persistence.
### F-19 — Live project has no verified venue/company fixture for partnership end-to-end testing

**Severity: Medium — live E2E verification limitation**

The current live dataset has:
- One approved individual Event Organiser role verification.
- Zero approved venue claims with `otp_verified_at` populated and matching `venues.claimed_by`.
- Zero companies with `verification_status='approved'` (the observed company record is still `draft`).

The schema, RPC grants, RLS and static regression assertions can be verified, but a genuine organiser → verified venue owner → approve → active partnership workflow cannot be exercised against a valid production venue-owner fixture without creating or modifying real ownership data.

**Action:**
- Do not fabricate a venue claim or alter a real venue owner to manufacture a test.
- Use a disposable Supabase branch/test project with dedicated organiser, company and OTP-verified venue-owner fixtures for multi-user integration tests.
- Before enabling the UI in production, complete an end-to-end test with separate authenticated organiser and venue-owner accounts.

### F-18 — Late successful payment can revive an expired/cancelled inventory hold

**Severity: Critical — oversell and unfulfilled-payment risk in the unapplied migration**

The repository's proposed inventory-hold migration cancels pending orders and releases reserved inventory after the hold expires. The proposed provider-success function then looks up the order by reference and marks it `PAID` before issuing tickets; it does not first require the order to remain pending with a valid reservation.

A delayed provider success arriving after the hold has been released could therefore issue tickets against inventory that may already have been sold to another buyer.

**Action:**
- Define a single order/payment state machine for pending, provider-pending, paid, failed, expired, cancelled and captured-but-unfulfilled states.
- Do not release a reservation while a payment intent may still be captured unless the provider has confirmed failure/expiry.
- On a late successful capture, do not silently issue beyond inventory. Route to a reconciled fulfilment or provider-refund workflow and keep the money out of organiser-available earnings until resolved.
- Add concurrency tests for provider success racing the expiry sweep, duplicate webhooks, and two buyers competing for the final unit.

### F-17 — Organiser order rows omit payment status in the Android model

**Severity: High — misleading sales display**

The server-side `creator_ticket_orders` returns all orders, but the Android `TicketOrder` model maps buyer, amount, quantity, promo code and refund status without mapping `orders.status`. The order row UI therefore cannot distinguish pending, failed, paid, cancelled and refunded payment states.

**Action:** Add authoritative order status and payment timestamp/reference fields to the event-scoped order contract and Android model. Clearly distinguish pending checkout from paid sales. Do not include pending orders in paid-order or revenue totals.

## 4. Permission and data boundaries verified

Observed policies include:
- `events_read_event_team` delegates event visibility to `creator_event_capabilities`.
- `event_venue_approval_requests` read access is limited to the requesting creator or an account for which `venue_can_approve(venue_id)` is true.
- Proposal versions and approval audit reads are scoped through the related request and the same creator/venue approver boundary.
- `venue_claims` has own-claim read and staff-management policies.
- `orders` has an owner policy on `creator_id = auth.uid()`; the ticket-order RPC uses event capability checks.
- `tickets` holder read is scoped to `auth.uid() = holder_id`.

These observations are not a complete RLS certification. Grants, every policy, every relevant function, views, triggers, storage access and cross-role behaviour still require test coverage.

## 5. Recommended implementation sequence

1. **Targeted security remediation:** F-03 and F-04 are remediated; F-05 is remediated for the eight event-approval RPCs. Continue with authenticated adversarial tests for staff self-promotion and account-type self-promotion, and separately triage the broader Supabase advisor findings.
2. **Identity reconciliation:** document individual organiser use of profiles/creator_accounts/creator_role_verifications and organisation/representative use of companies/company_memberships. Confirm the exact approval state and capabilities required to enter Event Management and publish.
3. **Venue relationship design:** define the persistent organiser-to-venue relationship and its owner approval/revocation contract. Reconcile it with, rather than duplicate or mislabel, event-specific approval requests.
4. **Event creation integration:** update only the backend authorization/venue association contract so a paired organiser can select the canonical venue in the already-existing six-step wizard. Do not change the wizard specification or UI.
5. **Ticket sales contract:** reconcile orders, tickets, provider payment states, refunds and settlement. Implement only metrics proven by authoritative records.
6. **Event workspace integration:** use existing event identity and capabilities; verify lifecycle filtering, pagination, drafts, event-scoped sales and attendee privacy.
7. **Verification:** run SQL/RLS tests, RPC authorization tests, concurrency/idempotency tests, cross-account isolation tests and end-to-end flows for organiser, company representative, venue owner, venue manager, event staff and unrelated user.

## 6. Required test matrix

At minimum, prove:
- Ordinary user cannot self-promote to staff, verified organiser or venue owner by direct profile INSERT/UPDATE.
- Organiser profile application cannot approve itself.
- Pending/rejected/suspended organiser cannot publish.
- Unclaimed, disputed or unverified venue cannot approve a connection.
- Venue owner can approve only their own claimed venue/branch or explicitly authorised venue scope.
- Organiser A cannot see Organiser B's private connection requests, event orders or attendee data.
- A venue owner does not receive organiser ticket/buyer data merely because a venue connection is active.
- A paired organiser can create/select a Venue Event at the approved branch without acquiring venue ownership or edit rights.
- Revocation blocks new venue-dependent actions but does not silently delete/cancel existing events.
- A concurrent approve/reject attempt results in exactly one valid decision.
- Duplicate request and event creation retries are idempotent.
- Ticket counts and financial metrics reconcile against source order/payment/ticket records, including refunds and failed payments.
- Event list pagination cannot hide authorised events.
- Selecting a company workspace carries the exact company ID through event creation; an unrelated or inactive company member cannot create/manage the company's events.
- A draft/unverified company cannot publish; an approved company still requires the user's applicable organiser capability.
- Company members receive only their explicit event/ticket/financial capabilities; membership alone never grants refund or financial access.
- The actual Android event wizard step sequence and canonical product specification are reconciled without changing the protected wizard UI.
- Venue/Public event mode is stored and validated independently from descriptive subtype text such as Club night, Concert or Festival.

## 7. Audit limitations

This audit and follow-up remediation inspected live metadata, selected table definitions, RLS policies, function definitions/ACLs, existing specifications and Supabase security findings. It did not:
- Execute authenticated adversarial tests as multiple real user accounts; the recorded SQL regression test is a metadata/privilege assertion, not a multi-user penetration test.
- Inspect every function, view, storage policy, trigger or edge function in the project.
- Trace payment-provider webhooks and settlement reconciliation end-to-end.
- Verify the mobile application's actual RPC call sequence or deployed Creator Studio UI.

The live migration and its regression assertions are recorded in the application repository. In addition to static assertions, a controlled authenticated-role test using an existing test profile attempted to change `account_type` and `is_staff`; both updates were rejected with insufficient privilege, and no profile values were changed.

The post-migration Supabase security advisor still reports wider project findings outside this targeted scope, including public `spatial_ref_sys` without RLS, three SECURITY DEFINER venue-intelligence views, 220 anonymous-executable SECURITY DEFINER functions across the project, 195 anonymous-access policy findings and other warnings. The eight event-approval RPCs were separately verified to deny anonymous EXECUTE. These broader findings require a domain-by-domain security review and must not be treated as resolved by this Event Management migration.

This remains a targeted integration audit, not a full security certification.

## 8. Gate decision

**Current gate: BLOCKED for the new product integration.**

F-03 and F-04 are remediated. F-05 is remediated for the eight event-approval RPCs. F-02 (paired organiser venue selection in the existing event-create backend), F-06 and F-13 through F-18 (ticket purchase, payment, inventory, refund and sales integrity), plus F-19 (multi-user test fixtures), F-09 (company workspace/event ownership integration), F-10/F-11/F-20 (wizard source, record-class and confirmed-location reconciliation) remain blockers. F-01 persistent partnership request/approval is implemented; F-12 direct client order/ticket writes are blocked. F-07 and F-08 still require permission and event-list contract reconciliation. The existing event-creation wizard remains protected and must not be redesigned as part of these fixes.
