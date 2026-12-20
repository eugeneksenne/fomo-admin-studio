---
title: "Persistent Venue Partnership Backend Contract"
version: "1.0.0"
status: "Partnership request/approval backend deployed; event creation integration pending"
project: "findlyts"
created: "2026-12-20"
last_updated: "2026-12-20"
---

# Persistent Venue Partnership — Backend Contract

## 1. Purpose and implementation boundary

Define the backend model that lets an Event Organiser request a lasting relationship with one canonical venue/branch, receive explicit approval from its verified venue owner, and create future Venue Events at that venue.

This contract reconciles the live Supabase schema observed on 2026-12-20. The persistent partnership request/approval schema and RPCs are deployed; event creation, reassignment and publication integration remain pending.

**Protected boundary:** the existing six-step Create Event wizard is complete. Do not redesign, reorder, replace or add screens to it. Backend changes must support the current wizard fields and steps. Any RPC/client contract update must preserve the existing UX and be separately reviewed.

## 2. Verified current backend

The live project already has:
- `public.venues` as the canonical venue/branch catalogue.
- `public.venue_claims` and approved claims as the canonical ownership-verification source.
- `public.staff` assignments with venue/event scope, active state, invitation state and permission arrays.
- `public.creator_accounts` and `public.creator_role_verifications` for individual Creator Studio roles.
- `public.companies` and `public.company_memberships` for organisation identities and membership permissions.
- `public.events.organizer_id` and `created_by` as user identities.
- `public.event_venue_approval_requests`, proposal versions and audit history for **event-specific** venue approval.
- `creator_create_event(...)`, `creator_update_event(...)`, `creator_event_capabilities(...)` and `event_publication_gates(...)`.

The existing `event_venue_approval_requests` model is tied to one event and one venue. It is not a standing organiser-to-venue partnership and must not be repurposed or renamed to imply that it is.

### 2.1 Current integration blockers

1. `creator_create_event(...)` rejects a non-null `p_venue_id` unless `creator_owns_venue(p_venue_id)` is true. That helper checks an approved venue claim or an active venue staff assignment with `manage_venue`/`create_events`. It does not recognise a separate organiser partnership.
2. `event_publication_gates(...)` currently treats a linked venue as owner-authorised, event-specifically approved, or awaiting event-specific approval. It does not recognise a persistent partnership.
3. The live `events.event_type` column and Android `EventDraft.eventType` represent a legacy free-text descriptive subtype (examples: “Club night”, “Concert”, “Festival”). The canonical taxonomy defines a separate event record class: Venue Event, Public Event or Tour Stop. No separate `record_class` field exists in the live table or current Android draft. Do not repurpose `event_type`, infer record class from `venue_id`, or change the client payload until the canonical field mapping is approved.
4. `events.organizer_id` and `created_by` reference user identities. The event permission function does not currently include company membership permissions, even though `company_memberships` and `cs12_company_permissions(company_id)` exist.
5. The existing event update RPC does not accept a canonical `venue_id` parameter or confirmed latitude/longitude. The exact existing wizard save sequence must be mapped before choosing a safe venue/place-assignment RPC contract.
6. The Android client trace is confirmed in `android/app/src/main/java/app/organicmaps/home/creatorstudio/data/SupabaseCreatorStudioSource.kt`: `createEvent` calls `creator_create_event` with `p_venue_id` and free-text `p_event_type`; it omits the `EventDraft.latitude/longitude` values. The live create RPC has no coordinate arguments and does not persist the existing `events.latitude/longitude` columns. `updateEvent` calls `creator_update_event` without venue ID or coordinates. The update RPC therefore cannot relink a canonical venue or update a confirmed Public Event pin.
7. The Android app already has company onboarding and workspace selection (`CreatorOrganiserScreens.kt`, `CreatorStudioViewModel.activeCompanyId`). However, the event creation path does not pass `activeCompanyId`: `publishEvent` calls `repo.publishEvent(retryDraft)`, the repository calls `source.createEvent(retryDraft)`, and the source RPC payload has no company principal. The selected company workspace therefore does not currently establish company ownership for created events.
8. The current `creator_event_capabilities` implementation resolves individual event owner and staff permissions; it does not grant event capabilities through `company_memberships`. The current `event_publication_gates` checks individual creator role verification, not the selected company's verification state. Company ownership, member access and company approval are therefore not wired end-to-end into event creation/publication.
9. The Android ViewModel currently declares `WIZARD_STEPS = 9`, while the approved product direction in this workstream protects the existing six-step creation specification. This is a spec/code discrepancy to record and resolve separately; do not change the wizard UI or its steps as part of venue partnership backend work.

## 3. Product and authorization decisions

### 3.1 Partnership scope

- One partnership targets exactly one canonical `venues.id` (one venue/branch).
- No automatic chain-wide or brand-wide access.
- One organiser principal is either an individual FOMO user or a company. Exactly one principal type is populated.
- The requester is a currently authorised user acting for that principal.
- A partnership is a standing permission to associate that organiser principal's future Venue Events with the exact venue, subject to event-level publishing checks.
- Partnership does not transfer venue ownership or grant venue editing, lobby editing, opening-hours editing, media editing, payout or financial-account access.
- Partnership does not grant ticket order, buyer, attendee, payment, refund or revenue access.

### 3.2 Public Event versus Venue Event

The canonical taxonomy defines a separate event **record class**. It must not be conflated with the legacy `events.event_type` descriptive subtype, category, subcategory, event format or public/private visibility.

- Proposed stable record-class keys are `venue_event`, `public_event` and `tour_stop`; confirm these IDs against the canonical taxonomy registry before migration.
- **Venue Event:** must target a canonical venue/branch and have an active partnership with that exact venue, or be created by a verified venue owner / explicitly authorised venue operator under the existing ownership model.
- **Public Event:** must target an eligible canonical public-place location under the Public Event location contract. It does not require a venue partnership. A physical location alone must not force a Venue Event partnership.
- **Tour Stop:** remains a distinct record class linked to its parent tour/creator identity. Its host location and venue permissions must follow the canonical Tour Stop contract; it must not be silently reclassified as Venue Event or Public Event.
- Event visibility remains independently controlled by the existing `visibility` field (`public`, `private`, `invite_only`).
- Preserve the existing free-text `p_event_type` payload and historical values. Reconcile/map it to the approved event-format field separately; never overwrite it with record-class values.
- Do not infer record class from `venue_id`, and do not add a duplicate `event_mode` field. Add a distinct `record_class` field only after the canonical field mapping and location semantics are approved.

### 3.2.1 Six-step wizard field mapping — preserve the existing UX

The existing six-step specification already defines the required user-facing choice; this is a data-contract reconciliation, not a request to redesign the wizard.

| Existing six-step input | Canonical meaning | Current Android/live mapping | Required backend mapping |
|---|---|---|---|
| Screen 1 — Event Type: Venue Event / Public Event | Event record class | Android `EventDraft.eventType` is currently free text and is sent as `p_event_type`; live `events.event_type` stores that legacy text | Map the existing selector to a separate `record_class` value. Preserve legacy `event_type` values; do not overwrite them. |
| Screen 2 — Venue Event location | Canonical venue/branch | `venue_id` is sent for create; update RPC has no venue ID | Persist canonical `venue_id`; validate partnership/owner authority for Venue Event. |
| Screen 2 — Public Event location | Public place name, address, confirmed map coordinates | `venue_name` and `location_address` can be sent; `EventDraft.latitude/longitude` are omitted by Android and the create RPC | Persist confirmed latitude/longitude, place name/address and timezone. Do not require commercial venue partnership. |
| Review & Publish — visibility | Public/private/invite-only audience visibility | Live `visibility` field | Keep independent from `record_class`. |

This mapping is the implementation target. Before changing Android or SQL, reconcile the current nine-step Android source against the protected six-step Admin Studio UX contract. Do not add screens, change the six-step sequence, or silently reinterpret existing free-text `event_type` data.

### 3.3 Who can approve a partnership

- The venue must have an approved `venue_claims` record and a currently authorised venue owner.
- Only the verified owner who holds the approved canonical venue claim may approve or decline in the initial release.
- Venue staff/managers cannot approve partnerships in the initial release. Any future delegation requires a separate explicit owner-granted permission and product approval; generic `manage_venue` or `create_events` must never silently grant partnership approval.
- A pending, rejected, disputed or unverified venue claim cannot approve a partnership.
- The organiser/requester cannot approve their own request.
- Admin override is a separate, auditable staff action; it must not impersonate the venue owner.

### 3.4 Who can request

Individual principal:
- Active organiser profile and current organiser capability.
- Authenticated user is the organiser principal or an explicitly authorised workspace member.
- Account is not suspended/banned and contact/identity requirements are satisfied.

Company principal:
- Company exists and has the required approved/active verification state.
- Requesting user has an active company membership with `create_events`/ `manage_events` permission, or is an owner/administrator.
- The company is the partnership principal; the individual requester is retained as the actor.

Do not treat `profiles.account_type`, a client role flag or a submitted verification as proof of approval. Use the server-authoritative role verification and company membership/capability records.

## 4. Recommended data model

Use separate request, active relationship and audit records. This preserves declined/withdrawn history and prevents a request state from being confused with a granted permission.

### 4.1 `event_venue_partnership_requests`

Recommended columns:
- `id uuid primary key`.
- `venue_id uuid not null references public.venues(id)`.
- `organiser_user_id uuid null references auth.users(id)`.
- `organiser_company_id uuid null references public.companies(id)`.
- `requested_by_user_id uuid not null references auth.users(id)`.
- `purpose text not null`, `message text`, optional official portfolio URL.
- `status text not null` with a database CHECK for the approved request lifecycle values.
- `idempotency_key text not null` scoped to requester/principal.
- `submitted_at`, `decided_at`, `expires_at`, `created_at`, `updated_at`.
- `decision_actor_user_id uuid`, `decision_reason text`.
- Exactly one of `organiser_user_id` and `organiser_company_id` must be non-null.

Request lifecycle: `pending`, `more_info_requested`, `approved`, `declined`, `withdrawn`, `expired`, `cancelled`. Reconcile exact names with the project's existing status conventions before migration.

A new request after decline creates a new request row; never overwrite the prior decision history.

### 4.2 `event_venue_partnerships`

Recommended columns:
- `id uuid primary key`.
- `venue_id uuid not null references public.venues(id)`.
- `organiser_user_id uuid null references auth.users(id)`.
- `organiser_company_id uuid null references public.companies(id)`.
- `approved_request_id uuid not null unique references event_venue_partnership_requests(id)`.
- `status text not null`: `active`, `suspended`, `revoked`, `expired`.
- `granted_by_user_id uuid not null references auth.users(id)`.
- `granted_at`, `expires_at`, `revoked_by_user_id`, `revoked_at`, `revocation_reason`, `created_at`, `updated_at`.
- Exactly one organiser principal column is populated.
- Partial unique indexes prevent more than one active relationship for the same user+venue or company+venue.

The active relationship is created/activated in the same transaction as the approved request transition. If relationship creation fails, the request must not appear approved/connected.

### 4.3 `event_venue_partnership_audit`

Append-only audit events:
- Partnership/request IDs.
- Venue ID and organiser principal.
- Actor user ID and actor role/scope.
- Action, timestamp, reason and structured metadata.
- No direct client INSERT/UPDATE/DELETE. Writes occur only through audited server-side RPCs.

### 4.4 Company event ownership

The live event table currently identifies organisers by user ID. The Android app already presents company onboarding and a workspace switcher, but the event creation RPC path does not transmit the selected `activeCompanyId`. Company-owned event creation is therefore not currently implemented end-to-end.

To support the Organisation profile type without pretending a representative personally owns every company event:

- Add nullable `organizer_company_id uuid references public.companies(id)` to `events`.
- Keep `created_by` as the actual authenticated user who created the event.
- Keep `organizer_id` as the individual actor/organiser identity for existing compatibility; define its meaning for company-owned events explicitly in the migration.
- Carry the selected company ID from the active workspace through ViewModel → repository → source → server RPC. The server must re-check active membership and company verification; never trust a client-selected company ID without authorization.
- Company-owned event access is granted through active `company_memberships` and `cs12_company_permissions(company_id)`, not by making every company member an event owner.
- Extend `creator_event_capabilities` to derive company member capabilities from the event's company principal. Owners/administrators get the existing company capability policy; other members receive only their explicit permissions.
- Company publication must require approved company verification plus the relevant organiser/creator requirements. A draft company or pending company verification cannot publish merely because the user has an approved personal role.
- Financial, ticket, refund and analytics capabilities require the corresponding company permissions; membership alone must not grant financial access.
- Backfill/compatibility rules must preserve every existing event's current owner and capabilities.

Do not implement company event ownership until the company context is explicitly carried end-to-end and its permissions are tested. Do not infer the company from an arbitrary membership if the user belongs to multiple companies.

## 5. Server-side RPC contract

Use SECURITY DEFINER RPCs with fixed search paths, fully qualified object references, explicit `auth.uid()` checks, least-privilege EXECUTE grants and transaction-safe transitions.

Recommended operations:
1. `event_venue_partnership_request_create(...)` — validates the organiser principal, request capability, exact canonical venue, idempotency and duplicate pending/active requests.
2. `event_venue_partnership_request_mine(...)` — returns only the caller's own or authorised company requests.
3. `event_venue_partnership_request_inbox(venue_id,...)` — returns requests only to the verified owner of that exact venue.
4. `event_venue_partnership_request_detail(request_id)` — applies the same principal/approver scope.
5. `event_venue_partnership_request_decide(request_id, decision, reason)` — serialises concurrent decisions; rechecks the current approved owner claim at commit time; atomically transitions request and grants relationship.
6. `event_venue_partnership_request_withdraw(request_id)` — requester can withdraw only their own pending request.
7. `event_venue_partnership_revoke(partnership_id, reason)` — verified owner or separately authorised admin action; revokes effective access immediately.
8. `event_venue_partnerships_mine(...)` — returns active and historical connections scoped to the user's organiser/company principals.
9. `creator_can_use_venue_for_event(organiser principal, venue_id)` — internal authorization helper; checks active partnership, principal membership and existing verified-owner/staff routes without granting venue ownership.

The exact function names may be adjusted to match repository conventions before migration; behaviour and security guarantees are normative.

Do not expose raw request/relationship tables for client writes. Revoke PUBLIC/anon EXECUTE from protected RPCs and grant only to the required role(s). Pin SECURITY DEFINER search paths and test effective grants.

## 5.1 Notification integration

The live project already has `public.notifications` and the `creator_inbox(p_limit)` RPC. Reuse this notification store and inbox projection; do not create a second notification engine or a parallel inbox table.

Required in-app notification events:
- New partnership request: notify the verified venue owner.
- Approved/declined/more-information decision: notify the requesting organiser user; for a company principal, also notify only active company members who hold owner/administrator or relevant event-management permission.
- Request withdrawal/expiry and partnership revocation: notify the affected organiser principal and venue owner as appropriate.

Use a dedicated notification kind such as `venue_partnership_request` for actionable owner inbox entries and `venue_partnership_status` for organiser status updates. Payloads contain only stable request/partnership IDs, venue ID, safe organiser display identity and status. Do not include private contact data, evidence or buyer information.

Extend `creator_inbox` so `venue_partnership_request` is marked `needs_response=true` only while the request is pending. Notification insertion must happen in the same transaction as the committed request/decision transition or through an idempotent outbox. Push delivery remains the Notifications service's responsibility; in-app request state is authoritative if delivery fails.

## 6. Event creation and publication integration

### 6.1 Existing wizard compatibility

- Keep every existing six-step screen, field, order and interaction unchanged.
- Map the actual mobile wizard RPC sequence before implementation.
- Preserve the existing `creator_create_event(...)` signature for existing clients where possible.
- If an RPC v2 or a dedicated venue-assignment RPC is required, add it compatibly and migrate the client call without redesigning the wizard.
- Never rely on a client-side venue picker as authorization.

### 6.2 Draft creation and venue selection

For a new Venue Event:
- Server requires `record_class='venue_event'` using the approved canonical key.
- Server requires a canonical venue/branch ID.
- Server verifies the event organiser principal has an active partnership for that exact venue, or is a verified venue owner / explicitly authorised venue operator under the existing ownership route.
- A pending request is not sufficient.
- Changing the venue on a draft rechecks the new venue relationship.
- The event creator remains the event creator; the venue owner does not become event owner.

For a Public Event:
- Server requires `record_class='public_event'` using the approved canonical key.
- Server requires an eligible canonical public-place location under the Public Event location contract.
- Persist the organiser-confirmed latitude/longitude, public-facing place name/address and resolved IANA timezone. Device GPS is assistance only; the user-confirmed event pin is authoritative.
- A commercial venue partnership is not required solely because a physical location is associated with the event.
- The app must not silently convert Public Event to Venue Event based on location selection.
- Current Android/create/update RPCs do not yet persist confirmed coordinates; add this only in the reviewed record-class/location contract migration.

For a Tour Stop:
- Server requires `record_class='tour_stop'` and a valid parent tour/creator relationship.
- Venue/public-place location and any venue permission are evaluated under the canonical Tour Stop rules; do not silently coerce the record class.

### 6.3 Publication gate

Update `event_publication_gates(event_id)` so:
- Venue Event passes its venue gate only when an active partnership exists for the event's organiser principal and exact `venue_id`, or a verified owner/explicitly authorised venue operator is the organiser principal.
- Public Event does not require a venue partnership; its existing event-completeness and organiser verification gates still apply.
- Legacy rows with no `record_class` retain the current event-specific approval/owner compatibility behaviour until explicitly classified. Preserve their existing `event_type` descriptive values.
- Do not infer Venue/Public type from the presence/absence of `venue_id`; preserve existing descriptive text until the migration/backfill plan is approved.
- The existing `event_venue_approval_requests` workflow remains available for legacy events and explicitly supported one-off approval cases, but it must not demand a second approval for a Venue Event already covered by an active standing partnership unless a separate product rule is approved.
- Recheck partnership status on every publish/republish operation. A stale client cache cannot authorise publication.

### 6.4 Revocation and existing events

- Revocation immediately blocks new venue-dependent event creation and new venue reassignment at that venue.
- Do not silently delete, unpublish, cancel or refund an existing published event.
- Existing published events follow a documented dispute/continuity policy and retain historical records.
- If a revoked relationship affects an upcoming event, show an explicit resolution state to the organiser and venue owner; do not invent an automatic refund or cancellation.
- Historical event and ticket access remains governed by the event's existing ownership/capability and legal retention rules, not by the venue partnership alone.

## 7. Permission matrix

| Action | Organiser principal | Verified venue owner | Venue staff/manager | Unrelated user |
|---|---|---|---|---|
| Create connection request | Yes, own authorised principal | No self-approval | No self-approval | No |
| View request | Own principal | Own claimed venue | No in initial release | No |
| Approve/decline | No | Yes | No in initial release | No |
| Use venue for new Venue Event | Active partnership | Own venue route | Only if separately granted event-creation scope | No |
| Edit venue profile/lobby | No | Yes | Only existing venue-management grant | No |
| View organiser orders/buyers | Event capability only | No by partnership | No by partnership | No |
| View venue's other events/customer data | No | Existing venue permissions only | Existing scoped permissions only | No |
| Revoke partnership | No, except withdraw pending request | Yes | No in initial release | No |

## 8. RLS, security and concurrency requirements

- Enable RLS on both request and relationship tables.
- No direct client INSERT/UPDATE/DELETE on relationship or audit records.
- SELECT is limited to the requesting organiser principal, active company members with relevant permission and the verified owner of the exact venue.
- Check venue claim status and approver authority at decision time, not only when loading the inbox.
- Ensure the organiser principal is exactly one user or company; enforce with CHECK constraints.
- Enforce one active relationship per organiser principal and venue.
- Use idempotency keys for request creation.
- Lock the request row and relationship key during approve/decline/revoke to prevent concurrent conflicting transitions.
- Approval must atomically create/activate the partnership and append audit history.
- Revocation must immediately affect the internal venue-use authorization helper.
- Revoke PUBLIC/anon EXECUTE; authenticated access only for user RPCs.
- Pin SECURITY DEFINER search_path and fully qualify referenced relations/functions.
- Do not log private contact data, evidence documents or buyer information in audit metadata.
- Keep company membership, venue ownership, partnership and event capabilities as distinct permissions.

## 9. Migration and rollout sequence

1. **PENDING:** Reconcile the protected wizard sequence and field mapping against the canonical Event Management master, taxonomy and actual Android client. The record class must reach the backend without changing the existing wizard UX.
2. **PENDING:** Confirm exact company context selection and company-member permissions before enabling company-owned event creation.
3. **DONE:** Create request, relationship and append-only audit tables with CHECK/FK/index constraints.
4. **DONE:** Enforce verified venue-owner-only approval for the initial release; manager delegation is excluded.
5. **DONE:** Add server-side request/list/detail/decision/withdraw/revoke RPCs, notifications and least-privilege grants.
6. **DONE:** Add internal `creator_can_use_venue_for_event` authorization helper, with individual/company principal isolation.
7. **PENDING:** Update event creation and venue assignment backend to accept an active partnership without treating it as venue ownership.
8. **PENDING:** Update `event_publication_gates(event_id)` for Venue Event versus Public Event/Tour Stop while preserving legacy unclassified event behaviour.
9. **PENDING:** Add `organizer_company_id` and company event capability support only after the company workspace context is defined and tested.
10. **PARTIAL:** Partnership schema/RPCs are deployed. Client call integration and removal of the legacy event-specific path must wait for compatibility telemetry and end-to-end tests.
12. **DONE:** Deploy `events.official_links` and align `creator_create_event` / `creator_update_event` with the Android `p_official_links` argument; authenticated-only grants verified.
11. **PENDING:** Run all tests in §10, including real multi-user organiser/owner flows, before enabling the organiser Venue Connections UI.

Do not backfill legacy `event_type` or ownership values from guesses. Produce a reviewable classification report first.

## 10. Required regression and end-to-end tests

- Individual organiser can request a specific venue; a different organiser cannot read that request.
- Company member without event-management permission cannot request on behalf of a company.
- Company owner/administrator or explicitly permitted member can request for that company.
- Unclaimed, pending, rejected or disputed venue claim cannot approve a partnership.
- Verified owner can approve only their own venue/branch.
- Generic `manage_venue` staff permission alone cannot approve partnerships.
- Venue staff/managers cannot approve partnerships in the initial release.
- Requester cannot approve their own request.
- Duplicate pending request is idempotent; a declined request remains in history and a permitted resubmission creates a new request.
- Concurrent approve/decline commits exactly one decision.
- Approval creates one active relationship and one audit event atomically.
- Failed relationship creation leaves the request unapproved/unconnected.
- Active relationship permits Venue Event creation at the exact branch without granting venue edit/ownership rights.
- Partnership for Branch A does not authorise Branch B.
- Public Event at a confirmed physical location does not require a partnership.
- Private/public visibility does not alter the Venue Event partnership requirement.
- Venue/Public event type is stored and validated using the canonical controlled values; descriptive event subtype is mapped to an approved category/subcategory field without losing existing data.
- Pending, suspended, expired or revoked partnership cannot authorise new Venue Events.
- Revocation does not silently delete, cancel or refund existing events.
- Venue owner receives no organiser order, buyer, attendee, refund or revenue access from partnership alone.
- Event owner and company-member capabilities are isolated by principal and event.
- Legacy null event_type records preserve current behaviour until classified.
- Existing six-step wizard UI remains unchanged; existing creation/editing flows pass end-to-end tests.

## 11. Implementation status and remaining gate

**Persistent partnership data model and request/approval RPCs: deployed to live Supabase on 2026-12-20.**

Migration: `20261220131313_persistent_venue_partnerships.sql`
Repository: `eugeneksenne/findlyts_official`
Regression assertions: `supabase/tests/20261220131313_persistent_venue_partnerships.sql`

Implemented live:
- Request, partnership and append-only audit tables with principal, status, foreign-key, uniqueness and history constraints.
- RLS enabled and direct client table access revoked; clients use scoped RPCs only.
- Individual organiser requests require approved `event_organiser` role verification.
- Company requests require an approved company, active membership and explicit `create_events` or `manage_events` permission.
- Only the verified owner of the exact venue/branch may approve, decline or revoke. Venue staff/managers cannot decide partnership requests in this release.
- Idempotent request creation, request inbox/mine/detail, decision, withdrawal, partnership listing and revocation RPCs.
- Approval, decline, withdrawal and revocation audit records and in-app notifications.
- `creator_inbox` recognises pending venue partnership requests as requiring a response.
- Internal `creator_can_use_venue_for_event(venue_id, company_id)` helper recognises an active exact-venue partnership without granting venue ownership.
- `events.official_links` is present and both event create/update RPCs accept the Android `p_official_links` argument; HTTPS/platform validation is deployed and anon execution is denied.

Verified:
- The migration applied successfully to the live project.
- The committed read-only regression assertions passed.
- Protected RPCs have authenticated-only execution grants; internal owner helpers are not executable by client roles.
- Partnership tables are not directly exposed to authenticated clients.

**Still blocked — this is not completed event creation integration:**
- Official event links were reconciled, but this does not prove the full create/edit RPC succeeds for all current client payloads; authenticated end-to-end create/edit tests are still required.
- Existing `creator_create_event` still needs to call the new venue-use helper for a Venue Event.
- Draft venue reassignment and publication gates still need the same principal/venue authorization check.
- The actual Android company workspace context is not yet carried into the event create RPC. Company partnership requests are supported, but company-owned event creation is not thereby enabled.
- Capture and reconcile the actual Android wizard create/edit RPC payload and the canonical Venue/Public controlled event type before changing event creation logic.
- End-to-end multi-user tests with real organiser and venue-owner accounts remain outstanding. The live project currently has one approved individual organiser but zero OTP-verified approved venue-owner claims and zero approved companies, so do not fabricate production ownership data to create a test fixture; use a disposable Supabase branch/test project.

Keep manager delegation out of the initial release; any later delegation requires a separate product decision. Do not alter the existing six-step wizard screens, fields, order or behaviour to compensate for backend gaps.
