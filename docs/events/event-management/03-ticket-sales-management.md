---
title: "FOMO — Ticket Sales Management"
version: "1.0.0"
status: "Product specification — backend contract verification required"
platforms:
  - Android
  - iOS
created: "2026-12-20"
last_updated: "2026-12-20"
---

# FOMO — Ticket Sales Management
## Organiser-facing sales and ticket operations specification

**Purpose:** Give an authorised organiser a reliable view of ticket sales and ticket-related activity for every event they are permitted to manage, with a focused sales workspace for each individual event.

**Boundary:** This is a new management module surrounding the existing Event Creation flow. It does not redesign, extend, reorder or replace any of the existing six event-creation steps.

## 1. Product scope and navigation

Ticket Sales is a first-class section inside each event's operational workspace. The universal Ticket Sales overview is a secondary aggregate shortcut.

Entry points:
1. **Primary route — My Events → select a published/live event → Ticket Sales:** opens sales directly within the selected event's management workspace, already filtered to that event.
2. **Secondary route — Event Management → Ticket Sales:** aggregate sales across all events the signed-in organiser is authorised to manage. Selecting an event from this aggregate view opens that event's same operational workspace.
3. **Direct shortcut — Event card / event overview → Manage Tickets:** opens the same event-scoped Ticket Sales section without requiring the organiser to search for the event again.

The aggregate and event-specific views must use one shared ticket-sales experience, one set of metric definitions and the same permission checks. Event-specific sales are the primary workflow. Changing the selected event must never broaden access. The organiser should remain in the event context when moving between Overview, Ticket Sales, Attendees, Reports and Event Details.

The module is separate from:
- Event creation and editing.
- Venue linking and venue-owner pairing.
- Public event discovery.
- Admin Studio ticketing oversight.
- Door scanning/check-in, unless a separately verified scanner contract is integrated.

## 2. Universal Ticket Sales overview (secondary aggregate route)

### 2.1 Header and scope

- Title: **Ticket Sales**.
- Default scope: **All events I can manage**.
- Provide event filter and date-range filter only when backed by supported query capabilities.
- Clearly show the active scope and timezone basis for date grouping.
- Events with no connected FOMO ticket-order source must be labelled **Sales data unavailable** or **External ticketing**; never silently show zero sales.

### 2.2 Summary metrics

Show only metrics returned by an authorised, verified source:
- Confirmed tickets sold.
- Remaining sellable inventory, only where a reliable inventory contract exists.
- Gross captured sales.
- Refunds/chargebacks, separately itemised when available.
- Net settled/paid-out amount only when a settlement ledger provides it.
- Upcoming events with ticket sales activity.

Metric definitions:
- **Confirmed tickets sold:** count of ticket units attached to confirmed/paid orders and successfully issued under the verified ticketing contract. Pending, failed, expired, cancelled and fully refunded units are excluded from the active sold count. Partial refunds must follow the ticket-unit state recorded by the authoritative system.
- **Gross captured sales:** successful captured ticket charges before refunds, fees, taxes or adjustments, using the payment provider's authoritative amount and currency.
- **Refunds:** successfully completed refunds, not refund requests.
- **Net settled:** display only from authoritative settlement/reconciliation data. Do not calculate it by subtracting guessed fees from gross sales.
- **Remaining inventory:** display only when ticket capacity and inventory reservation/release semantics are verified. Do not infer it from a manually entered event capacity.

Never combine different currencies into one total. Group by currency or require an explicit currency filter and show the conversion source/time if conversion is later supported.

### 2.3 Event sales list

Each event row/card shows, where available:
- Event poster and title.
- Venue/place and event-local date.
- Authoritative event status.
- Confirmed tickets sold.
- Gross captured sales and currency.
- Ticket inventory remaining, if verified.
- Sales-data connection label and last successful refresh time.

Selecting an event opens its event-specific Ticket Sales view. Do not show sample figures, placeholder charts or invented sales states.

### 2.4 Sales activity

A sales trend chart may be shown only when the backend provides timestamped order/payment facts with a defined timezone and aggregation contract. Otherwise show a clear unavailable state rather than a decorative chart.

The organiser can inspect a time-bounded sales activity list with:
- Order reference (safe public/organiser-facing identifier).
- Purchase timestamp.
- Ticket category.
- Quantity.
- Order/payment status as supplied by the authoritative contract.
- Amount and currency, where authorised.
- Refund state, where authorised.

Do not expose payment-card data, provider secrets, full payment credentials or unnecessary buyer personal data.

## 3. Event-specific Ticket Sales (primary route)

The event-specific screen is scoped to one stable event ID and revalidates access on entry and every protected operation.

### 3.1 Event header

Show:
- Event title and poster.
- Venue/place.
- Event-local date/time and timezone.
- Authoritative event lifecycle status.
- Clear back navigation to the originating event management context.

### 3.2 Sales summary

Show the same metric definitions as the universal overview, restricted to this event:
- Confirmed tickets sold.
- Remaining inventory, when supported.
- Gross captured sales.
- Successful refunds and chargebacks, when supported.
- Net settled amount, only when settlement data exists.

The UI must distinguish:
- No tickets configured.
- Ticket sales not started.
- No confirmed sales.
- Sales data unavailable/not connected.
- Loading or temporary data-source error.

These states are not interchangeable. A missing integration must never be represented as zero sales.

### 3.3 Ticket category breakdown

For each configured ticket type/category, show:
- Existing category name from the event/ticket contract.
- Unit price and currency, if applicable.
- Confirmed units sold.
- Remaining inventory, if authoritative.
- Sales window/status, only if provided by the backend.
- Gross captured amount, if reliably attributable.

Do not create or rename ticket categories in this module. Ticket category configuration remains governed by the existing ticket/pricing contract. This screen reports and manages supported sales operations only.

### 3.4 Orders and transactions

Provide a paginated, searchable order list when the backend supports it. Filters may include date, ticket category and authoritative order/payment/refund state.

Order detail may expose:
- Organiser-safe order reference.
- Purchase date/time.
- Ticket line items and quantities.
- Payment amount/currency and status.
- Ticket issuance status.
- Refund/chargeback state and amounts.
- Minimal buyer details required for legitimate event operations, subject to role and privacy policy.

Buyer contact details must be masked by default where practical and revealed only to users with an explicit event-level capability and a legitimate operational need. Never expose full card data or authentication/payment secrets.

### 3.5 Attendees and issued tickets

If the verified ticket contract supports issued credentials, provide an attendee/ticket list linked to order records. Show only supported fields such as ticket-holder display name, ticket category, ticket status and check-in status.

Check-in status is read-only here unless a separately authorised and verified scanning contract is connected. Do not add QR generation, credential validation, scanning or offline check-in behavior to this specification by implication.

## 4. Supported organiser actions

Actions appear only when the server confirms the organiser's capability, event lifecycle and ticketing provider support them.

Potential actions:
- View order details.
- Export an authorised sales report.
- Resend ticket delivery/confirmation, only when a verified delivery operation exists.
- Request or initiate a refund, only when an approved refund workflow exists.
- Cancel an order/ticket, only when the authoritative contract supports it and defines inventory restoration, attendee notification and audit behavior.

Do not expose:
- Manual edits to paid order amounts.
- Manual changes to payment status.
- Direct inventory manipulation outside the authoritative ticketing workflow.
- Arbitrary ticket issuance or QR regeneration.
- Refund promises when only a refund request is supported.
- Actions for external-provider orders unless the provider explicitly supplies and authorises that operation.

Every mutation must be idempotent where applicable, server-authorised, audited and confirmed by the authoritative backend before success is shown. Pending operations must not be represented as completed.

## 5. External ticket providers and non-native events

An external ticket URL or referral handoff is not a FOMO ticket order.

For events using an external provider:
- Show **External ticketing** and the provider name only when verified.
- Link to the provider's authorised event/order management surface where available.
- Do not claim to know tickets sold, inventory, revenue, attendee identities or refunds unless the provider contract explicitly exposes those facts and grants permission to use them.
- Do not attribute external orders to FOMO or include them in FOMO-native sales totals without verified order-level attribution and reconciliation.
- A public event URL, redirect or referral click is not proof of a ticket sale.

For organiser-direct or informational ticket destinations, show the configured destination type and link only. Do not present ticket-sales analytics that the system cannot observe.

## 6. Permissions and venue-owner visibility

- An organiser may view sales only for events they own or are explicitly authorised to manage.
- Venue pairing does not automatically grant the venue owner access to all organiser order or buyer data.
- Venue owners may see event-level sales summaries only when an explicit event/venue permission grants that access.
- Detailed order and buyer data require a separate least-privilege capability; venue ownership alone is insufficient.
- Revoked organiser access immediately removes access to protected sales and order details.
- Event transfer must update access according to the authoritative transfer process and retain historical audit attribution.
- All access checks are enforced server-side and at the database/API boundary, not only by hiding UI controls.

## 7. Data freshness, reliability and error handling

- Display the last successful refresh time when supplied by the data source.
- Distinguish live/Realtime updates from periodic or cached data.
- Cached values must be visibly marked stale when freshness limits are exceeded.
- Do not optimistic-update paid sales totals, payment state, refunds or inventory.
- Reconcile order/payment changes against the authoritative provider before updating totals.
- Handle pagination, duplicate delivery/webhook events, out-of-order events and retry safely.
- A failed query must show an error and retry path, not an empty-sales state.
- If one event's data source fails, preserve other events' successfully loaded data and identify the affected event.

## 8. Backend and integration contract gate

This document is a product/UX contract, not proof that FOMO-native ticketing or order tables already exist.

**Live integration warning (2026-12-20):** the current production backend is not ready to connect this module. The live audit in [06 — Live Backend Integration Audit](06-live-backend-integration-audit.md) records these blocking facts:
- The Android purchase source calls `fomo_ticket_purchase_quote` and `fomo_create_ticket_order`, but those RPCs and their purchase/issuance migrations are absent from the live database.
- Direct client order/ticket writes have now been blocked by migration `20261220130737_event_ticket_order_write_guard_and_buyer_read.sql`; organiser and buyer order reads remain separately scoped. All order writes must use server-priced, idempotent purchase/payment/refund/return RPCs.
- The current Android organiser order model does not expose payment status, so pending and paid orders cannot be safely distinguished in the current UI.
- The existing `creator_refund_order` operation voids tickets and marks an order refunded but does not move money through Paystack or credit the buyer wallet. It must not be presented as a completed financial refund.
- The repository inventory-hold migration reserves units through `quantity_sold`, which the Android tier UI labels “Sold”, and its stale-hold release function has no live scheduled job. Reserved and paid/sold units must be separated before inventory is reported.
- The live provider-event function does not validate provider amount/currency against the expected order before ledger credit.

Until these issues are remediated and regression-tested, Ticket Sales must remain unavailable/not connected for live financial reporting. Do not show sample data, zero totals, optimistic paid states, or a successful refund confirmation.

Before marking any screen or operation Connected, inspect and document:
1. Existing ticket-category/configuration contract.
2. Ticket inventory and capacity semantics, including reservation holds and release rules.
3. Order and order-line identity, state machine and idempotency rules.
4. Payment provider transaction states, capture/settlement semantics and webhook verification.
5. Ticket issuance/credential relationship to confirmed order lines.
6. Refund, cancellation, chargeback and partial-refund behavior.
7. Settlement, platform fees, organiser payout and reconciliation records.
8. Event ownership, co-organiser and event-level permission model.
9. RLS policies, grants, RPCs, triggers, views and server-side authorization.
10. Realtime or refresh strategy, pagination/indexes and retention rules.
11. Buyer privacy, data minimisation, export permissions and audit requirements.
12. Any Android/mobile ticket display, validation, scanning or .fmo consumer dependencies.

Create a field-level mapping from the verified live schema and service contracts to every displayed metric and action. Do not guess table names, columns, enums, endpoints or payment states. Do not run migrations, change RLS/grants/functions/triggers, or perform privileged production writes without the existing database/security review and explicit owner approval.

If a required contract is absent, finish the UX and document the exact missing contract. Mark the relevant capability **Awaiting backend contract** or **Unavailable**. Do not fabricate fixture data in production UI.

## 9. Visual and accessibility requirements

- Follow the approved FOMO Premium Dark mobile design system.
- Keep metrics compact and readable; prioritise the sold count and event identity.
- Use restrained charts only when real data supports them.
- Use tabular numerals for amounts and counts.
- Always display currency; never assume ZAR for a global product.
- Status must use text as well as colour.
- Support screen readers, font scaling, accessible chart summaries, touch targets, safe areas and reduced motion.
- Provide clear loading, empty, unavailable, stale, permission-denied and error states.

## 10. Acceptance criteria

1. Ticket Sales is directly accessible from the selected published/live event's operational workspace and is the primary sales-management route.
2. The event card/event overview Manage Tickets action opens the same module scoped to that event without requiring a second event search.
3. The universal Ticket Sales overview remains available as a secondary aggregate route.
4. Global totals include only events the organiser is authorised to manage.
5. Event-specific views never leak another event's sales or orders.
6. Every displayed metric has a documented authoritative source and precise definition.
7. Missing ticket/order integration is never displayed as zero sales.
8. Paid/confirmed, pending, failed, cancelled, refunded and partially refunded states are not conflated.
9. Ticket category breakdown uses existing category records and does not modify event creation.
10. External provider handoffs are never represented as FOMO orders or confirmed sales.
11. Buyer and payment data follow least-privilege and data-minimisation rules.
12. Refund, cancellation, resend and export actions appear only when their real backend contracts and permissions exist.
13. No success is shown before authoritative server confirmation.
14. Loading, empty, stale, unavailable, permission and error states are distinct.
15. No event-creation wizard screens, fields, order or behavior are changed by this module.
16. Production connection is blocked until the backend/security integration gate is complete.
