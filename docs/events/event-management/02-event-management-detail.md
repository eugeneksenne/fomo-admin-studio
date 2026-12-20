---
title: "FOMO — Event Management Detail Screen"
version: "1.1.0"
status: "Product specification"
platforms:
  - Android
  - iOS
created: "2026-12-19"
last_updated: "2026-12-20"
---

# FOMO — Event Management
## Event-specific operational workspace specification

**Purpose:** Provide one complete management workspace for an individual event. When an organiser opens a published or live event, they can inspect its details and access its ticket sales, attendees, reports and permitted management actions directly from that event.

**Primary principle:** The event is the centre of its own management experience. Ticket Sales is a section within the event workspace, not a separate destination the organiser must leave the event to find.

## 1. Entry and shared behaviour

- Opened when an organiser taps an event card or its Manage action in My Events.
- Load the selected event by stable event ID and verify current server-side access.
- All sections remain scoped to this event ID. Switching sections must never broaden access to other events.
- Show event title, poster, venue/place, date/time and authoritative lifecycle status in a persistent event header or compact summary.
- Provide clear back navigation to My Events, restoring the prior selected tab and scroll position where practical.
- This workspace is not part of the six-step Create Event wizard.
- The existing event creation and editing experiences remain the source of truth for event creation/editing. Do not recreate their forms here.
- Actions, sections and editable fields are derived from the actual event lifecycle, ticketing contract and permission contract.

## 2. Workspace navigation

For published/upcoming and live events, provide the following sections where the underlying data and permissions are available:

1. **Overview** — event summary, lifecycle state and concise operational snapshot.
2. **Ticket Sales** — sales totals, ticket-category performance, orders and payment/refund states. This is the primary event-specific sales entry point and opens the shared Ticket Sales Management experience already filtered to this event.
3. **Attendees** — authorised attendee/ticket-holder list and ticket/check-in status where supported.
4. **Reports** — event-specific sales and operational reports where supported by real data.
5. **Event Details** — read-only event information and an action to open the existing event-editing experience when edits are permitted.
6. **Flash Drops** — manage attached Flash Drops using the existing Flash Drop contract, only where available.

Do not show empty or disconnected tabs as if they are functional. If a section is not supported for this event or current role, either omit it or show a clear unavailable explanation where the user needs to understand why it is absent.

The universal Ticket Sales overview remains available as a secondary Event Management destination. It aggregates only events the organiser can access. It does not replace or duplicate the event-specific Ticket Sales section.

## 3. Event header and Overview

Show:
- Event poster or neutral fallback.
- Event name.
- Venue/place name and location.
- Event-local date/time and confirmed timezone.
- Authoritative event lifecycle status.
- Visibility where relevant.
- Ticket/admission configuration summary where available.
- Flash Drop summary when attached.

For published/upcoming and live events, the Overview may show a compact operational snapshot:
- Confirmed tickets sold.
- Remaining sellable inventory, only when inventory semantics are verified.
- Gross captured sales and currency.
- Recent sales activity, only when timestamped authoritative data is available.
- Upcoming event reminders or operational notices only when connected to real services.

Each metric must open the relevant section (for example, tapping tickets sold opens Ticket Sales). Do not invent activity numbers, ticket sales, revenue or attendee metrics. Show a metric only when a real authorised data source supplies it. Missing sales integration must be labelled unavailable/not connected, never zero.

## 4. Draft event workspace

For an unpublished draft:
- **Continue Editing** resumes the existing six-step wizard at the saved step.
- **Preview Draft** opens an organiser-only preview clearly labelled Unpublished Draft.
- **Delete Draft** is a confirmed destructive action.
- Do not show Ticket Sales, Attendees or Reports as active operational sections for a draft that has not been published or has no ticket orders.
- If the draft has no operational data, explain that sales and attendee management become available when the event is published and the relevant ticketing services are connected.

Deleting a draft must not publish it or affect any published event. If draft deletion fails, retain the draft and show a retryable error.

## 5. Published upcoming event workspace

For a published event that has not yet become Live, provide the available workspace sections and authorised actions:
- Overview.
- Ticket Sales.
- Attendees, if ticket issuance/attendee records exist.
- Reports, if reporting data exists.
- Event Details.
- Manage Flash Drops, if attached and supported.
- Edit Event, through the existing event-editing experience and only for permitted fields.
- View Event.
- Cancel Event.

Ticket Sales opens the event-scoped sales experience using this event's stable ID. Do not route the organiser to the aggregate dashboard and require them to find the event again.

Cancel Event requires a confirmation explaining that the event will be cancelled and what attendees may see/receive, based on supported product behaviour. Cancellation is a lifecycle transition, not deletion. Do not promise refunds or notifications unless the relevant services confirm them.

## 6. Live event workspace

For a Live event, retain the same event-centred navigation and provide:
- Overview with live status and verified operational metrics.
- Ticket Sales, including supported sales monitoring and order/payment status.
- Attendees and ticket status, where supported.
- Reports, where real data is available.
- Event Details with permitted information and edit actions only.
- Manage Flash Drops, where supported.
- View Live Event.

Do not imply all event fields remain editable after the event goes Live. If a requested edit is blocked, explain the restriction and preserve existing values. Ticket inventory, pricing or sales controls may be changed only if the ticketing backend explicitly permits the operation at the current lifecycle stage.

## 7. Completed and cancelled event workspaces

For Completed events:
- Retain the event header and authoritative Completed status.
- Provide historical Overview, Ticket Sales, Attendees and Reports only where the relevant records and permissions exist.
- Make sales and order history read-only unless an explicitly supported post-event operation exists.
- Do not offer actions that reopen sales or alter historical ticket/order facts.

For Cancelled events:
- Retain the event header and authoritative Cancelled status.
- Show cancellation information and relevant historical Ticket Sales, attendee, refund and report records where supported and authorised.
- Clearly distinguish cancelled orders, completed refunds, pending refund requests and any unresolved payment states.
- Do not imply cancellation automatically refunded tickets.
- Do not offer actions that conflict with the authoritative lifecycle.

## 8. Ticket Sales integration

- Ticket Sales is a first-class section inside the event-specific workspace for published/upcoming and live events, and a historical section for completed/cancelled events when data exists.
- Open the shared Ticket Sales Management module scoped to this stable event ID.
- Keep the organiser inside the selected event context, with clear navigation back to its Overview.
- The same Ticket Sales module may also be opened from the universal Ticket Sales aggregate view; both entry points use identical metric definitions and permissions.
- If no verified order/sales source exists, explain that ticket sales data is not connected. Do not show zero or illustrative figures.
- External ticket-provider links are not FOMO ticket orders. Show provider sales only when an authorised, verified provider contract exposes them.
- See [Ticket Sales Management](03-ticket-sales-management.md) for the complete data, action, privacy and backend integration contract.

## 9. Confirmations, errors and permissions

- Destructive or irreversible actions require a confirmation surface.
- Cancel Event and Delete Draft must have distinct copy and distinct backend operations.
- Revalidate permission and lifecycle state on the server when an action is submitted and when protected sections are loaded.
- Disable duplicate submission while a request is pending.
- Show success only after server acknowledgement.
- On failure, retain the current section and show actionable retry/error feedback.
- If access has been revoked, stop displaying protected details, sales, orders and attendee data; return the organiser to a safe state.
- Venue pairing does not by itself grant the venue owner access to organiser order or buyer data. Event-level permissions remain explicit.

## 10. Visual and accessibility requirements

- Follow the approved FOMO Premium Dark design system and supplied mocks.
- Keep the event identity and lifecycle status clear while navigating between sections.
- Use a compact, understandable section navigation appropriate to phone widths; do not cram every action into the event header.
- Keep Overview concise and make key metrics tappable routes to their detailed sections.
- Do not overload any one section with unrelated actions.
- Use clear text labels and icons; do not rely on colour alone.
- Support screen readers, font scaling, keyboard/safe-area behaviour and touch targets.

## 11. Implementation boundary

This document defines UX behaviour, not backend schema. Before implementation inspect existing event, ticket, Flash Drop, analytics and permission contracts. Do not create speculative fields, endpoints or status transitions. The existing six-step event creation flow and its specifications must remain unchanged by this management workspace.

## 12. Acceptance criteria

1. Correct event details load for the selected event ID.
2. Server permissions are rechecked before showing protected sections and submitting actions.
3. Published/upcoming and live events open a single event-centred operational workspace.
4. Ticket Sales is directly accessible from inside the selected event without returning to a global dashboard or searching for the event again.
5. Attendees and Reports are accessible from the event only when real data sources and permissions exist.
6. Event Details routes edits into the existing event-editing experience; it does not create a second editor.
7. Drafts can resume, preview as unpublished and be deleted with confirmation; unsupported operational sections are not presented as active.
8. Completed and cancelled events expose only appropriate historical/read-only information and supported actions.
9. Cancellation is not implemented as deletion and does not imply automatic refunds.
10. Ticket metrics are shown only from verified sources; missing integration is not represented as zero sales.
11. The universal Ticket Sales overview remains a secondary aggregate route and uses the same event-scoped module and metric definitions.
12. Returning to My Events restores the prior tab and scroll position where practical.
13. Errors preserve data and do not falsely report success.
14. No event-creation wizard screens, fields, order or behavior are changed by this workspace.
