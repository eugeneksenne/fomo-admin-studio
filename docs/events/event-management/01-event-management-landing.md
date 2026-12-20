---
title: "FOMO — Event Management Landing Screen"
version: "1.0.0"
status: "Product specification"
platforms:
  - Android
  - iOS
created: "2026-12-19"
last_updated: "2026-12-20"
---

# FOMO — Event Management
## Landing Screen UX and Functional Specification

**Purpose:** The organiser's central place to find, create and manage all events they are authorised to manage. Selecting an event opens that event's complete operational workspace, where its details, ticket sales, attendees and reports are managed together.

## 1. Position in the navigation

Event Management is the organiser landing screen. It appears before the Create Event wizard.

- Opening Event Management does not create a draft and does not open the wizard.
- **Create New Event** opens Screen 1 — Event Basics.
- Selecting any event opens its event-specific Event Management workspace (the Event Management Detail screen), not a detached sales dashboard.
- For published/upcoming, live, completed and cancelled events, the event workspace is the primary place to inspect event information and all available operational data. Drafts open the draft-management state of the same workspace.
- The six-step creation wizard remains a separate flow and retains exactly six steps.
- Returning from Event Management Detail returns to the same tab and scroll position where practical.

## 2. Screen structure

### 2.1 Header

- Title: **My Events**.
- Subtitle: **Manage your events and promotions.**
- Authenticated organiser/business avatar at the trailing edge; tapping it follows the app's existing profile/account navigation.
- Optional notification indicator only when connected to a real notification count/source.
- Respect safe areas and compact phone widths.

### 2.2 Create New Event card

Place a prominent creation card near the top of the screen.

**Title:** Create New Event  
**Supporting text:** Bring your next event to FOMO.  
**Action:** Create New Event

Interaction:
1. Organiser taps the card/action.
2. App checks the current account's create-event permission.
3. If authorised, open Screen 1 — Event Basics.
4. Initialise or resume a draft only according to the existing draft lifecycle contract. Do not create duplicate drafts on repeated taps.
5. If not authorised, show a clear permission explanation and the supported next step; do not open a broken wizard.

The card is visually prominent but must not overwhelm the event list.

### 2.3 Event Management destinations

Event Management provides these destinations without changing the existing event-creation journey:
- **My Events** — the existing Upcoming, Live and Drafts event list described below.
- **Ticket Sales** — a secondary, aggregate overview across events the organiser is authorised to manage. The primary sales route is to open an event and select Ticket Sales inside that event's workspace. See [Ticket Sales Management](03-ticket-sales-management.md).
- **Venue Connections** — opens the organiser-to-venue partnership workflow. Organisers can request a connection with a specific venue/branch; only its verified, authorised venue owner/manager can approve it. A connection does not imply venue ownership or buyer-data access. See [Venue Partnerships and Connections](05-venue-partnerships-and-connections.md).

Ticket Sales may show only verified live sales data. If the ticket-order integration is unavailable for an event, show its connection state rather than zero sales.

## 2.4 Manage Existing Events

Section title: **Manage Existing Events**

Use a mutually exclusive segmented tab control:
- **Upcoming**
- **Live**
- **Drafts**

The selected tab is persistent while the organiser moves into an event detail screen and back, where practical. Each tab owns its own query/filter, sort order, loading state, empty state and recoverable error state.

## 3. Event list and card

### 3.1 Card content

Each event card is a single clear tap target and contains:

- Portrait poster thumbnail (use the actual event poster).
- Event title.
- Venue/place name.
- Event date; show time where it materially clarifies the schedule.
- Status label: Upcoming, Live or Draft.
- Clear **Manage** affordance.

If poster artwork is absent or unavailable, show a neutral branded fallback. Never fabricate a poster or show a fake upload state.

The card surface and Manage action open the same event's Event Management workspace, scoped to that event ID. Avoid a crowded row of secondary/destructive actions on the landing card. From there the organiser can move between the event's Overview, Ticket Sales, Attendees, Reports and Event Details sections according to lifecycle and permissions.

### 3.2 Upcoming tab

- Include authorised published events scheduled in the future according to server event state and the confirmed event-local timezone.
- Sort by nearest upcoming start date/time first.
- Show the event's venue/place and local date.
- Do not include drafts, cancelled events or completed events.
- If an event's status changes while the screen is open, refresh/reconcile it when returning to foreground or after a successful action.

### 3.3 Live tab

- Include events whose authoritative backend lifecycle state is Live.
- Do not infer Live status from the device clock alone.
- Use a restrained but immediately identifiable Live treatment: clear status text and a meaningful active indicator; no neon glow or gratuitous animation.
- Sort according to the existing event contract; if no ordering is defined, use most recently started first as a documented presentation fallback, without changing backend status.
- Only show activity metrics if the analytics/activity source is available.

### 3.4 Drafts tab

- Include unpublished event drafts owned by or explicitly accessible to the authenticated organiser.
- Sort most recently edited first.
- Display **Last edited** with a localised date/time.
- Display the saved step or concise progress only if the draft contract exposes it reliably.
- Draft card action opens Event Management Detail, where **Continue Editing** resumes the wizard at the saved step.
- A draft preview must be labelled **Unpublished draft** and must not be shareable as a public event.

## 4. Empty, loading and error states

Each tab has its own state.

**Upcoming empty state**
- Message: No upcoming events yet.
- Supporting text: Create an event to start building your next experience.
- Action: Create New Event.

**Live empty state**
- Message: No live events right now.
- Supporting text: Events appear here while they are live.
- Do not show a misleading create-live-event action.

**Drafts empty state**
- Message: No event drafts.
- Supporting text: Events you save before publishing will appear here.
- Action: Create New Event.

**Loading**
- Use skeleton cards matching the actual card geometry.
- Do not show sample event names, dates or poster artwork as if they were real records.

**Error**
- Explain that events could not be loaded.
- Provide Retry.
- Preserve the selected tab and avoid replacing the screen with an empty state.

**Permission / session error**
- Handle expired session and revoked organiser permissions explicitly.
- Do not leak event metadata after access is revoked.

## 5. Refresh and data behaviour

- Load only events the current authenticated organiser is authorised to access.
- Use stable event IDs and existing event/venue/media contracts.
- Refresh data on screen entry, pull-to-refresh where supported, app foreground/resume and after a management action.
- Keep cached data visually distinguishable if stale; do not represent stale cached status as confirmed Live.
- Event status comes from the server. Device-local time may support display only, not authoritative lifecycle classification.
- Venue/place display uses the canonical association or confirmed public-event location.
- Display dates and times in the event's confirmed timezone, with locale-aware formatting.
- Do not invent schema fields, status enums, endpoints or permission rules. Inspect the live implementation contract before building.

## 6. Visual design direction

Use the existing FOMO Premium Dark design system and supplied approved mocks as the visual source of truth.

- Near-black/deep charcoal background and tonal dark cards.
- Warm white event titles; muted grey venue/date metadata.
- Purple reserved for primary actions and meaningful selected states.
- Status labels must remain legible and must not rely on colour alone.
- Portrait poster thumbnail should be large enough to identify the event while keeping card rows compact.
- Clear spacing between Create New Event and Manage Existing Events.
- Keep My Events focused on event discovery and management. Venue Connections is a separate destination, not an extra event-card action. Universal Ticket Sales is a secondary aggregate route; event-specific sales are accessed inside each event's management workspace.
- Do not show ticket sales metrics on this landing screen unless a separately approved, verified summary is available.
- No decorative neon, glowing Live badge or purple outline around every card.
- On narrow phones, keep event title and status visible without truncation hiding essential information. Allow venue/date to wrap gracefully.
- On larger screens, constrain content width and avoid stretching poster cards excessively.

## 7. Accessibility

- Segmented tabs expose selected state to assistive technology.
- Event card has an accessible name containing event title, venue/place, date and status.
- Manage action is separately labelled where exposed.
- Status uses text plus visual treatment, not colour alone.
- Support font scaling, logical focus order, minimum touch targets and reduced motion.
- Loading and refresh outcomes are announced accessibly.

## 8. Acceptance criteria

1. Event Management opens as the organiser hub and does not automatically launch Create Event.
2. Create New Event opens Screen 1 — Event Basics.
3. The screen displays My Events, the agreed subtitle and authenticated organiser avatar.
4. Upcoming, Live and Drafts are separate tabs.
5. Each tab displays only authorised records and has independent empty/loading/error states.
6. Upcoming sorts by nearest future event; Drafts sort by last edited time.
7. Live records use server-authoritative status.
8. Cards show real poster/fallback, event title, venue/place, date and status.
9. Card tap and Manage open the correct Event Management Detail screen.
10. Drafts remain unpublished and cannot leak into Upcoming or Live.
11. No illustrative/mock data appears as real event data.
12. Screen preserves selected tab and scroll position on return where practical.
13. UI respects FOMO dark design system, approved mocks and accessibility requirements.
14. All data access and actions respect server-side organiser permissions.
15. Selecting a published or live event opens its event-specific operational workspace, where sales and other event operations are directly accessible.
16. The universal Ticket Sales destination remains an aggregate shortcut and does not replace event-specific management.
