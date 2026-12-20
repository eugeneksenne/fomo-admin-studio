---
title: "Event Organiser Venue Partnerships and Connections"
version: "1.0.0"
status: "Product specification"
platforms:
  - Android
  - iOS
created: "2026-12-20"
last_updated: "2026-12-20"
---

# Event Organiser Venue Partnerships and Connections

## 1. Purpose and governing principles

Define how an Event Organiser requests permission to host a Venue Event at a venue, how the verified venue owner reviews and approves or declines that request, and how the resulting relationship is managed and revoked.

A venue partnership is an explicit, scoped relationship between an Event Organiser profile and one canonical physical venue/branch. It is not a venue claim, transfer of ownership, or blanket access to the venue's Creator Studio.

Binding rules:
- The venue must have an approved venue-owner claim and an active, authorised venue owner/manager who can decide partnership requests.
- The organiser must have an active organiser profile and permission to request a venue connection.
- The venue owner must explicitly approve the request. No automatic pairing occurs because an organiser selected a venue, created an event draft or has previously hosted there.
- Venue pairing does not make the organiser the venue owner and does not grant chain-wide access.
- Venue pairing does not automatically grant the venue owner access to the organiser's ticket orders, buyer identities, attendee records, financial data or reports.
- Public Events do not require a venue partnership. Venue Events require an approved partnership or another explicitly authorised venue-owner relationship.
- Existing six-step event creation wizard remains unchanged. The partnership flow is a prerequisite/connected management capability outside that wizard.

## 2. Entry points

Event Organiser:
- Event Management → Venue Connections.
- A venue selection or missing-venue route that offers Request venue connection.
- An event-specific workspace where the event is a Venue Event and its connection state needs attention.

Venue Owner:
- Creator Studio → Venue Connections / Partnership Requests.
- A notification/deep link for a new request, subject to existing notification permissions.

Do not mix venue partnership requests with venue ownership claims. Each has its own status, reviewer, permissions and audit history.

## 3. Organiser journey — find and request a venue

### 3.1 Eligibility and search

Before starting:
- Confirm the authenticated account has an active organiser profile.
- Confirm it has request-connection capability.
- Require a selected canonical venue/branch.
- Display only eligible venue records that can receive a partnership request; explain if a venue is unclaimed, disputed, suspended or otherwise unavailable.

Search must use the existing canonical venue catalogue and shared geography/pack search behaviour. Do not create a new venue record merely to request a connection.

### 3.2 Venue detail and request intent

Show:
- Canonical venue name and branch.
- Full public address/locality.
- Venue image where available.
- Public verification state.
- Claim/connection eligibility state in plain language.

The organiser selects **Request connection** and provides:
- A short introduction/reason for the request.
- Proposed relationship purpose (for example, host events at this venue).
- Optional official organiser/event portfolio link.
- Optional proposed contact person or planning context, only if necessary.

Do not request ticket buyer data or sensitive documents as part of a normal pairing request.

Before submission, show the venue identity and request details. Require explicit confirmation that the organiser is requesting a relationship with this exact venue/branch.

### 3.3 Submit and pending state

- Submit to the backend with an idempotency key.
- Prevent duplicate active requests between the same organiser and venue unless the prior request is closed or an authorised resubmission path exists.
- Show a request reference and **Pending venue approval** only after backend acknowledgement.
- Notify authorised venue owner/manager users through supported channels.
- Do not show the venue as connected until approval is persisted and the resulting relationship is active.
- The organiser may withdraw a pending request; withdrawal must be audited.

## 4. Venue owner review and decision

### 4.1 Request inbox

Show a dedicated Partnership Requests list in the venue owner's Creator Studio workspace.

Each request card includes:
- Organiser display name and profile image/logo.
- Organiser type and concise public description.
- Public website/social links where provided.
- Request date.
- Requested venue/branch.
- Organiser's stated purpose.
- Current request state.

Do not expose the organiser's private account email/phone unless an approved contact-sharing rule permits it.

### 4.2 Request detail

The venue owner can inspect the organiser's public profile, request explanation and the exact venue/branch scope.

Available decisions:
- **Approve connection**
- **Decline request**
- **Request more information** only if a defined message/reply mechanism is supported.

Approval requires an explicit confirmation explaining:
- Which organiser is being connected.
- Which exact venue/branch is included.
- What the connection permits.
- What it does not permit (ownership transfer, unrelated venue administration, buyer/order/financial data access unless separately granted).

Decline requires a reason selection or optional safe explanation. Do not expose internal abuse/risk signals.

### 4.3 Who may decide

Only the verified venue owner who holds the approved canonical venue claim may approve/decline. Generic venue staff or managers cannot approve a partnership in the initial release. Any future delegation requires a separate explicit owner-granted permission and product approval.

- A pending or rejected venue claim cannot approve requests.
- A venue member without partnership-management permission cannot decide.
- Organiser role cannot approve its own request.
- Admin staff may intervene only through a separately governed moderation/override permission with a reason and audit record; ordinary staff access must not silently impersonate the venue owner.

## 5. Relationship states and transitions

Keep the request workflow separate from the active relationship/access grant.

Suggested request states (reconcile exact enum names with live schema):
- Draft
- Pending
- More information requested
- Approved
- Declined
- Withdrawn
- Expired
- Cancelled

Suggested relationship states:
- Not connected
- Active
- Suspended
- Revoked
- Expired

Rules:
- Pending → Approved only by an authorised venue decision-maker or audited admin override.
- Pending → Declined by an authorised decision-maker.
- Pending → Withdrawn by the requesting organiser.
- More information requested → Pending after the organiser responds.
- Approved must atomically create or activate the scoped relationship.
- If relationship creation fails, the request must not be displayed as successfully connected; safely retry/reconcile idempotently.
- Revocation or suspension must disable effective permissions server-side.
- Preserve all previous requests and decisions. Do not overwrite a declined request to make it appear approved.
- A new request after decline must follow a policy-controlled resubmission path and preserve history.

## 6. Scope of the partnership

Default grant is intentionally narrow:
- The organiser may select the connected venue/branch for Venue Events.
- The organiser may create and manage their own events associated with that venue, subject to event-level permissions and FOMO publishing rules.
- The organiser may see the connection status and the public venue information needed to prepare an event.

The connection does not grant:
- Ownership or transfer of the canonical venue.
- Ability to edit venue identity, address, public contacts, opening hours, media, venue lobby or other venue-owner-managed information.
- Access to venue financial accounts, payout settings, bank details or payment credentials.
- Access to other organisers' events, ticket orders, buyer identities or attendee lists.
- Access to all branches of a brand or venue group.
- Admin Studio access or platform-staff permissions.
- Automatic endorsement or public display of the organiser as an official venue partner beyond the product's explicit approved relationship label.

If future product decisions introduce additional capabilities, each must be an explicit separately permissioned grant with a defined owner, scope, consent and audit trail.

## 7. Ticketing, attendee and buyer-data permissions

Venue pairing and event operational access are separate.

Default:
- The Event Organiser who owns/manages the event can access event ticket sales, orders, attendees and reports only according to the event's ticketing contract and their event permissions.
- The venue owner does not automatically gain access to ticket sales, order details, buyer identity/contact information, payment data, refunds or revenue reports for an organiser's event.
- The organiser does not gain access to the venue's other event or customer data.

If the venue owner needs operational attendee information for a specific event, require a separate event-scoped permission grant:
1. The organiser (or other authorised event owner) selects the exact event and the exact permission requested.
2. The request describes purpose and data categories.
3. The event owner grants or declines.
4. The backend enforces the grant for that event only, with least privilege and an expiry/review option where appropriate.
5. Access is revocable and audited.

Possible permission categories must be independently defined before implementation, for example:
- View aggregate attendance count.
- View attendee/check-in status without contact details.
- Perform check-in operations.
- View limited attendee identity fields when operationally necessary.

Do not expose buyer contact details, payment instruments, order financial detail or refund controls by default. Do not implement these permission categories until the actual data model, legal basis, consent/notice, RLS and UI contract are approved.

## 8. Venue Connections screens

### 8.1 Organiser — Venue Connections overview

Show:
- Connected venues.
- Pending requests.
- Requests needing organiser action.
- Declined/expired history where useful.
- **Find a venue** action.

Each connection card shows venue/branch name, locality, connection state and available event-use permission. Selecting it opens the connection detail.

Empty state: explain that connecting with a venue lets the organiser request to host Venue Events there; it does not confer ownership.

### 8.2 Organiser — connection detail

Show:
- Venue identity and branch.
- Relationship status and approval date where applicable.
- Granted scope and restrictions.
- Related events created by this organiser at this venue, if authorised.
- Pending request timeline and owner messages where supported.
- Withdraw pending request, respond to information request, or request a new connection only when allowed.

### 8.3 Venue owner — partnership request inbox

Provide separate Pending, Approved and Declined/history views. Each list has real loading, empty and error states. Do not show fabricated requests.

### 8.4 Venue owner — request detail

Show organiser profile, request reason, exact venue scope, relevant history and explicit Approve/Decline actions. Confirm decisions and show success only after backend acknowledgement.

## 9. Event Management integration

- Venue Connections is a destination from the Event Management landing screen; it is not part of the six-step wizard.
- When an organiser requests a Venue Event at a venue without an active connection, the product must explain that owner approval is required and provide the Request connection route.
- A pending request does not allow the organiser to publish a Venue Event at that venue.
- After approval, the venue becomes selectable for that organiser's Venue Events, subject to server permission checks.
- A Public Event does not require venue pairing and continues through the existing Public Event location flow.
- The existing event creation wizard's fields, screen order and behaviour are not changed by this document. The application connects the already-existing venue selection/validation to the relationship service outside the wizard.
- If the relationship is revoked after an event has been published, do not silently delete or cancel the event. Apply the documented event lifecycle and owner dispute policy; block only new actions that require the revoked relationship and preserve lawful access to historical event records.
- Existing events at a venue are not automatically reassigned to another organiser or venue.

## 10. Notifications and communication

Notify the venue's authorised decision-makers when a new request arrives. Notify the organiser when:
- Request is approved.
- Request is declined.
- More information is requested.
- Request expires or is withdrawn/closed.

Use existing notification preferences, delivery and rate-limit contracts. In-app status remains authoritative if push/email delivery fails. Do not include private buyer data or sensitive evidence in notifications.

## 11. Security, privacy and audit

- Enforce request creation, review, approval, relationship scope and revocation server-side.
- Verify venue claim and active membership at decision time, not only when the inbox is loaded.
- Prevent self-approval and cross-tenant access.
- Use RLS/authorisation tests for organiser A, organiser B, venue owner, venue manager without approval rights, unrelated venue owner, event attendee and admin reviewer.
- Keep public organiser profile data separate from private account/contact data.
- Record request creation, edits, messages, decisions, relationship grant, permission changes, suspension and revocation with actor, timestamp, scope and reason.
- Never accept client-supplied approval state, role or relationship scope as authoritative.
- Rate-limit repeated requests and abusive messaging.
- Ensure caches and realtime subscriptions stop exposing protected data after permission revocation.

## 12. Backend implementation contract

This is a behavioural specification, not a database migration.

Before implementation:
1. Inspect the live Supabase schema, migrations, RLS, venue claim/membership entities, organiser profile entities, event relationships and notification services.
2. Reuse existing canonical venue, organiser and venue membership identities; do not create a parallel venue or claim system.
3. Confirm whether partnership requests and active organiser-to-venue relationships already exist.
4. Define the exact permission matrix and ensure venue claim state, partnership request state, active relationship and event-level data access are distinct.
5. Confirm transaction/idempotency behaviour for approval and permission grant.
6. Test revocation, concurrent owner decisions, duplicate requests, organiser account suspension and venue claim transfer.
7. Do not invent schema names, status enums, RPCs, Edge Functions or endpoints from this UX specification.

## 13. Failure and recovery behaviour

- Venue is unclaimed or disputed: explain that owner verification must be completed before partnership approval is possible; do not send a request to an unverified claimant.
- Venue search unavailable: preserve search and filters; show retry.
- Duplicate active request: return the existing request and its status.
- Owner no longer authorised: reject the decision and refresh the inbox.
- Request withdrawn while owner is viewing: refresh and prevent stale approval.
- Concurrent approve/decline: only one valid transition may commit; the other actor sees the updated state.
- Approval grant failure: leave connection inactive and show a recoverable state; never show success prematurely.
- Notification delivery failure: preserve authoritative in-app status.
- Relationship revoked: remove effective access immediately and refresh affected workspaces.
- Event exists after relationship revocation: preserve event history and follow the explicit event lifecycle policy; do not silently delete/cancel/refund.

## 14. Acceptance criteria

1. Only an active organiser profile with request permission can request a venue connection.
2. Requests target one canonical venue/branch.
3. Venue owner claim approval and active owner membership are required before the venue can approve a request.
4. Selecting a venue or submitting a request never creates an active connection.
5. The owner sees a request inbox and sufficient public organiser details to make a decision.
6. Only an authorised venue owner/manager can approve or decline.
7. Approval is explicit, confirmed, server-authorised and audited.
8. Duplicate active requests are prevented idempotently.
9. Pending/declined/withdrawn/expired requests do not enable Venue Event publishing.
10. An approved relationship grants only the documented venue/branch scope.
11. Venue pairing does not grant venue ownership or venue editing rights.
12. Venue pairing does not grant buyer, order, payment, refund, attendee or revenue access by default.
13. Any additional event attendee permission is a separate event-scoped grant with least privilege and audit.
14. Public Events remain independent of venue pairing.
15. Revocation removes effective access without silently deleting or cancelling existing events.
16. Both organiser and venue-owner screens have loading, empty, error, pending and recovery states.
17. RLS and backend tests prove isolation across organisers, venues, owners and events.
18. The existing six-step event creation wizard is not changed.
19. Implementation status is verified against live schema, RLS, server actions, notifications and end-to-end tests; specification presence alone is not implementation proof.
