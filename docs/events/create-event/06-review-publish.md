---
title: "Create Event — Screen 6: Review and Publish"
version: "1.3.0"
last_updated: "2026-12-19"
---

# Screen 6 — Review & Publish

**Step:** 6 of 6  
**Purpose:** Present a faithful, editable summary and safely publish the event.

## 1. Layout

- Shared header and completed progress states.
- Event poster/hero preview with event name, type, category, date/time, venue/place and starting price/free-entry state.
- Grouped summary cards for Basics, Location, Event Details, Tickets & Pricing, Flash Drop, Visibility and Notifications.
- Each group has a clear Edit action routing to the owning step.
- Sticky Publish Event primary action and Save as Draft secondary action.

## 2. Summary requirements

**Basics:** name, Venue/Public Event type, poster, date, start/end and timezone.  
**Location:** venue/place name, address, map-confirmed location.  
**Details:** category, short and full descriptions, age restriction, dress code, music genres, amenities, additional information.  
**Tickets:** admission mode, enabled ticket types, prices/currency, availability, table capacity separately.  
**Flash Drop:** enabled/Not Added state; if enabled show artwork, title, subtitle, price/free label and optional offer-time window.  
**Visibility:** Public or Private selection.  
**Notifications:** organiser's notification preference, clearly stating that delivery remains subject to platform permissions and recipient preferences.

Never show empty placeholder values as if they were configured.

## 3. Edit shortcuts

Each summary card's Edit action routes directly to its corresponding step. Returning from edit must return to Screen 6, preserve all other values and refresh only the changed summary. If a change invalidates a dependent field (e.g. location changes timezone), mark that field for reconfirmation.

## 4. Visibility

- Default to Public only if that is the established account/product default; otherwise require explicit selection.
- Public events are discoverable according to existing FOMO discovery rules.
- Private events are not included in public discovery and must use the existing authorised access model.
- Do not invent invite links, guest lists or access-control features in this screen.

## 5. Notifications

Allow organiser to opt in/out of eligible event publication notifications if supported. Do not guarantee delivery. Respect OS permissions, in-app preferences, recipient opt-outs, rate limits and backend notification eligibility. Publishing must not fail solely because push permission is denied.

## 6. Publish validation

Run client-side and server-side validation:
- Name, event type and organiser permission.
- Poster/media state.
- Category and required descriptions.
- Valid date/time and IANA timezone.
- Confirmed venue/location and coordinates.
- Age restriction and applicable legal constraints.
- Valid admission mode and ticket inventory.
- Flash Drop complete if enabled, physical venue association valid.
- Visibility choice and publishing permission.
- Duplicate/idempotency protection.

Show a grouped error summary with direct Edit links. Do not discard data.

## 7. Publish transaction and failure behaviour

1. User taps Publish Event.
2. Lock the action and show progress.
3. Submit with a stable idempotency key.
4. Backend validates permissions, data and dependencies.
5. Create/publish event.
6. Only after confirmed event publication, publish or schedule the attached Flash Drop.
7. Return success only after backend confirms the resulting state.
8. Navigate to the published event detail or event management page.

If event publication succeeds but Flash Drop publication fails, do not create a duplicate event on retry. Show the event as published and the Flash Drop as requiring retry/action; provide a safe retry of the Flash Drop only. If event publication fails, keep the draft and all media/ticket/editor state intact.

## 8. Save as Draft

Save all wizard data without publishing. Confirm only after backend acknowledgement. Drafts remain private to authorised organisers and never appear in public discovery.

## 9. Success state

Show event name, published status, date/time and venue, plus actions to view event and manage event. If Flash Drop is scheduled, show its scheduled state; do not label it Active before its start condition is met.

## 10. Acceptance checks

- All six steps are accurately summarised.
- Every section has a working edit shortcut.
- Event can publish without Flash Drop.
- Public/Private visibility is respected.
- Duplicate publish is prevented.
- Event and Flash Drop publication are ordered safely.
- Partial failure can be retried without duplicate event creation.
- Draft save never publishes.

## Reconciled requirements

- Review includes the actual event poster, name, event type, category, short description, date/time/timezone, confirmed location, event details, admission mode/tickets, optional Flash Drop, visibility and supported notification preference.
- Every section has a working Edit shortcut to its owning step; return to Review after edits and preserve all unrelated values.
- Show only configured optional values. Do not show obsolete Flash Drop validity/expiry, claim quantity or redemption conditions.
- Publish validation must include role/venue permissions, media completion, required event details, confirmed physical location/timezone, admission configuration and Flash Drop venue association.
- Publish is idempotent. If event publication succeeds but Flash Drop publication fails, retain the published event and offer a safe Flash Drop-only retry.
- Analytics track workflow outcomes without collecting free-text descriptions, precise private addresses or sensitive user content.
