---
title: "Create Event — Shared UX and Implementation Rules"
version: "1.4.0"
last_updated: "2026-12-19"
---

# Shared UX and Implementation Rules

## 1. Wizard shell

- Exactly six top-level steps: Event Basics, Location, Event Details, Tickets & Pricing, Flash Drop, Review & Publish.
- Persistent header: back, current screen title, Save Draft.
- Six-step progress indicator with completed/current/upcoming states.
- Sticky bottom action area with primary Continue / Publish action; respect Android and iOS safe areas and keyboard insets.
- Do not show the app's main bottom navigation inside the creation wizard.
- Keep content vertically scrollable; never shrink controls to fit a small screen.
- Back navigation restores the exact prior field values, scroll position where practical, and selected media/template state.

## 2. Visual system

- Premium dark FOMO surfaces: deep charcoal/near-black, tonal dark cards, warm white primary text, muted secondary text.
- Purple only for primary actions and meaningful selected/active states.
- No neon glow, gratuitous purple borders, excessive gradients or decorative clutter.
- Use a consistent spacing scale, typography hierarchy, card radius, icon weight and button height across all six screens.
- Poster and Flash Drop imagery must use real selected assets; never display fake uploaded/live states.
- Loading, empty, disabled, validation, upload failure, network failure and success states must be designed.

## 3. Role and permission gating

- Venue Owner: may create Venue Events only. Venue must be selected from venues the signed-in owner is authorised to manage. If multiple eligible venues exist, show a selector; if one exists, preselect it and allow change only to another authorised venue.
- Event Organiser: may create Venue Events and Public Events. Venue Event uses the canonical FOMO venue picker. Public Event captures the event's public-facing venue/place name and address; request device location permission only when useful, and allow manual address entry. Resolve/confirm coordinates; never silently treat device GPS as the venue's coordinates.
- Enforce permissions on the server as well as in UI. Hiding an option is not authorisation.
- Organiser identity is the authenticated authorised profile/business identity; do not let users publish as an arbitrary account.

## 4. Date/time rules

- Screen 1 captures event date, start time and end time.
- Support overnight and multi-day events. The end date must be explicit when it differs from the start date.
- Use venue/location-derived IANA timezone, retain it with event scheduling data, and store instants consistently according to the backend contract.
- Display venue-local time to organisers and attendees.
- Reject invalid ranges and explain whether the end time is on the following day.
- Localise date/time display without changing the stored instant.

## 5. Draft and state model

- Create a draft as early as the backend contract permits; use a stable draft ID/idempotency key so retries update the same draft.
- Autosave or explicit Save Draft must never publish.
- Save Draft is available on all six screens and during editor subflows.
- Persist all entered fields, media references/upload state, location, tickets, Flash Drop toggle, template/editor state, visibility and notification preference.
- If offline, retain recoverable local changes and clearly show that server sync is pending; do not claim a server draft was saved until confirmed.
- Resume returns to the last completed/in-progress step and restores data.
- Deleting a draft requires confirmation and must not delete already published events.

## 6. Validation and errors

- Validate fields inline and again on the server before publishing.
- Preserve all values on validation or network errors.
- Errors identify the field/section and provide a direct route to fix it.
- Disable duplicate submission while a request is in flight; use idempotency keys for create/publish.
- Do not optimistically claim an event or Flash Drop is published.
- Distinguish blocking errors from warnings.

## 7. Media

- Poster aspect ratio recommendation 2:3; accept supported image formats and size limits defined by media service.
- Keep original upload immutable; crop/transform as a derivative.
- Show upload progress, retry and removal confirmation.
- Accessibility: meaningful image alt/description metadata where supported; controls must have accessible names.

## 8. Accessibility and responsive behaviour

- Minimum accessible touch target per platform guidance.
- Screen-reader labels, roles, state announcements and logical focus order.
- Support Dynamic Type / Android font scaling.
- Do not communicate selection or errors by colour alone.
- Support portrait and landscape; on wider layouts constrain content width rather than stretching fields edge-to-edge.
- Keyboard must not cover the active field or primary action.
- Respect reduced-motion preferences.

## 9. Analytics

Track step views/completions, validation failures by field key, draft saves/resumes, ticket changes, Flash Drop choice/template/editor actions, review opens, publish attempts/success/failure. Do not send free-text descriptions, precise private addresses or other sensitive user content to analytics.

## 10. Technical boundary

These are UX and behaviour contracts, not schema authority. Before implementation inspect the actual repository, live Supabase schema, RLS, existing event/venue/ticket/Flash Drop APIs, media pipeline and mobile navigation. Reuse existing canonical entities and contracts. Any required contract change must be separately documented and reviewed before migration.
\n\n## 11. Screen-level design authority (v1.2.0)

- Follow [Senior UX/UI Design Review](senior-ux-ui-design-review.md) for layout, hierarchy, component placement, responsive behaviour and visual states.
- Screen 1 is Event Basics; Screen 2 is Location. Event date/time is captured on Screen 1; category and descriptions are captured on Screen 3.
- Use compact Step X of 6 progress, not six competing full-width labels on small phones.
- Flash Drop editor is a sub-flow inside Screen 5, never a seventh top-level step.
- The design review resolves legacy layout contradictions in older prose; product decisions and screen-level functional contracts remain binding.\n
## 12. Reconciled brief requirements (v1.3.0)

- Preserve poster upload, replacement, removal, non-destructive crop and actual upload/error states. Show Create Poster only when an approved poster-creation capability exists.
- Show the authenticated organiser identity and account type as context; do not allow arbitrary profile impersonation or an unapproved profile switch.
- Event category taxonomy is configurable and extensible; category and short description belong to Screen 3.
- Ticket types include Early Bird, General Admission, VIP, Table Booking and Custom. Complimentary is represented through the explicit Free Entry admission mode, not as a zero-price paid-ticket workaround.
- Ticket editor may expose quantity/capacity, sales windows, per-customer limits, inclusions, entry conditions and transfer controls only where supported by the existing ticketing contract. Table inventory and seats remain separate from admission inventory.
- Flash Drop template selection must offer a preview/customisation stage before saving. Templates are centrally managed and versioned.
- Analytics may track step views/completions, validation failures by field key, draft saves/resumes, ticket changes, Flash Drop/template/editor actions, review opens and publish outcomes. Never send free-text descriptions, precise private addresses or sensitive content to analytics.
- Keep draft state recoverable across navigation, app interruption and retry. Distinguish locally retained unsynced data from server-confirmed drafts.
- Use a concise validation summary with direct edit links on Review & Publish. A successful event publish and a failed Flash Drop publish must be represented as separate outcomes; retrying the Flash Drop must not duplicate the event.


## 13. Event Management organiser hub (v1.4.0)

- Event Management is the organiser landing screen and entry point; it precedes the creation wizard.
- The landing screen is titled **My Events**, with the subtitle **Manage your events and promotions.**
- A prominent **Create New Event** card opens Screen 1 — Event Basics.
- Existing events are grouped under Upcoming, Live and Drafts tabs. Each tab has independent loading, empty and error states.
- Upcoming sorts by nearest event date/time; Drafts sort by last-edited time. Live status is server-authoritative.
- Event cards use real organiser-authorised data and show poster/fallback, title, venue/place, date and status. Card tap and Manage open Event Management Detail.
- Event Management Detail owns event-specific controls. Available actions vary by event lifecycle and organiser permissions.
- Drafts remain unpublished and resume the wizard at the saved step. Draft preview must be clearly labelled unpublished.
- Cancel Event and Delete Draft are separate confirmed operations; cancellation must not be implemented as record deletion.
- The landing screen and detail screen are outside the six-step wizard. The wizard remains exactly six steps.
- Never hard-code illustrative events, infer Live status only from device time, or claim a server action succeeded before acknowledgement.
- Reuse the live event, venue, ticket, Flash Drop and permission contracts; UX specifications do not authorise speculative schema/API additions.
