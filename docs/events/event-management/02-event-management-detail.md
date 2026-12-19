---
title: "FOMO — Event Management Detail Screen"
version: "1.0.0"
status: "Product specification"
platforms:
  - Android
  - iOS
created: "2026-12-19"
last_updated: "2026-12-19"
---

# FOMO — Event Management Detail
## Event-specific Management Screen Specification

**Purpose:** Provide one event-specific control centre reached from an event card on the Event Management landing screen.

## 1. Entry and shared behaviour

- Opened when an organiser taps an event card or its Manage action.
- Load the selected event by stable event ID and verify current server-side access.
- Show event title, poster, venue/place, date/time and authoritative lifecycle status.
- Provide a clear back action to My Events, restoring the prior selected tab and scroll position where practical.
- Do not treat this screen as part of the six-step Create Event wizard.
- Actions and editable fields must be derived from the actual event lifecycle and permission contract.

## 2. Event summary

Show:
- Event poster (or neutral fallback).
- Event name.
- Venue/place name and location.
- Event-local date and time.
- Status: Draft, Upcoming, Live, Cancelled or Completed only where those states exist in the backend contract.
- Visibility where relevant.
- Ticket/admission summary where available.
- Flash Drop summary when attached.

Do not invent activity numbers, ticket sales, revenue or attendee metrics. Show a metric only when a real authorised data source supplies it.

## 3. Draft management

For an unpublished draft, provide:
- **Continue Editing** — resumes the six-step wizard at the saved step.
- **Preview Draft** — organiser-only preview clearly labelled Unpublished Draft.
- **Delete Draft** — confirmed destructive action.

Deleting a draft must not publish it or affect any published event. If draft deletion fails, retain the draft and show a retryable error.

## 4. Upcoming event management

For a published upcoming event, provide actions only when authorised:
- Edit Event.
- Manage Tickets.
- Manage Flash Drops.
- View Event.
- Cancel Event.

Edit Event routes to the existing event-editing experience and must not silently create a second event. Ticket and Flash Drop management use their respective existing contracts.

Cancel Event requires a confirmation explaining that the event will be cancelled and what attendees may see/receive, based on supported product behaviour. Cancellation is a lifecycle transition, not deletion. Do not promise refunds or notifications unless the relevant services confirm them.

## 5. Live event management

For a Live event, provide only supported actions:
- View Live Event.
- Manage Tickets, limited to changes permitted after sales/admission begins.
- Manage Flash Drops.
- View Activity, only if a real activity/analytics source exists.
- Edit Permitted Information, exposing only fields the backend allows to change while Live.

Do not imply all event fields remain editable after the event goes Live. If a requested edit is blocked, explain the restriction and preserve existing values.

## 6. Cancelled or completed event states

If these lifecycle states exist:
- Show the authoritative status and event summary.
- Do not offer actions that conflict with the lifecycle.
- Allow View Event or historical activity only where supported.
- Do not present a cancelled event as upcoming/live.
- Do not offer draft deletion for a published event.

## 7. Confirmations, errors and permissions

- Destructive or irreversible actions require a confirmation surface.
- Cancel Event and Delete Draft must have distinct copy and distinct backend operations.
- Revalidate permission and lifecycle state on the server when an action is submitted.
- Disable duplicate submission while a request is pending.
- Show success only after server acknowledgement.
- On failure, retain the current screen and show actionable retry/error feedback.
- If access has been revoked, stop displaying protected details and return the organiser to a safe state.

## 8. Visual and accessibility requirements

- Follow the approved FOMO Premium Dark design system and supplied mocks.
- Keep the event summary visually clear and management actions grouped by purpose.
- Do not overload the screen with every action at once; use status-specific action groups.
- Use clear text labels and icons; do not rely on colour alone.
- Support screen readers, font scaling, keyboard/safe-area behaviour and touch targets.

## 9. Implementation boundary

This document defines UX behaviour, not backend schema. Before implementation inspect existing event, ticket, Flash Drop, analytics and permission contracts. Do not create speculative fields, endpoints or status transitions.

## 10. Acceptance criteria

1. Correct event details load for the selected event ID.
2. Server permissions are rechecked before showing protected controls and submitting actions.
3. Available actions match the event's authoritative lifecycle status.
4. Drafts can resume, preview as unpublished and be deleted with confirmation.
5. Upcoming events expose only supported upcoming-event actions.
6. Live events expose only permitted live-event actions.
7. Cancellation is not implemented as deletion.
8. Errors preserve data and do not falsely report success.
9. Returning to My Events restores the prior tab and scroll position where practical.
