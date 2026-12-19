---
title: "Create Event — Screen 2: Location"
version: "1.3.0"
last_updated: "2026-12-19"
---

# Screen 2 — Location

**Step:** 2 of 6  
**Screen title:** Location  
**Purpose:** Associate the event with its physical venue/place and confirm the location used for maps, timezone and attendee information.

## 1. Shared shell

Show the shared header, progress state, scrollable content and sticky Continue action. Screen 2 adapts to Event Type and account role.

## 2. Venue Event — Venue Owner

- Show venues the authenticated Venue Owner is authorised to manage.
- If exactly one eligible venue exists, preselect it and show its image, name and full address.
- If multiple eligible venues exist, show a searchable selection list.
- Allow switching only among venues the account is authorised to manage.
- Use canonical FOMO venue records; do not create duplicate venue records from this screen.
- Venue ownership/permission must be checked server-side.

## 3. Venue Event — Event Organiser

- Search and select from the existing FOMO venue database.
- Each result shows venue image, name, address and locality.
- Selecting a result binds the event to the canonical venue record.
- If the intended venue is missing, provide the established venue request/add-location route; do not silently create or publish an unverified canonical venue.
- Confirm the selected venue and address before continuing.

## 4. Public Event — Event Organiser

- Capture public-facing venue/place name and full address.
- Offer device location assistance to detect the organiser's current coordinates, but do not assume the organiser is physically at the event venue.
- Provide address search and manual correction.
- Resolve coordinates from the entered/selected address and show the result on the map.
- Require organiser confirmation that the pin is at the actual event location.
- If the location cannot be resolved reliably, allow correction; do not invent coordinates.
- This is a public event at a physical place. Online-only events are not supported in this release.

## 5. Map preview and confirmation

- Display a map preview with one event-location pin.
- Provide map inspection and pin correction where the underlying location service supports it.
- Keep venue name, address and coordinates synchronised.
- Show a clear confirmed-location state, not just a selected search result.
- Route/directions access is a post-publication attendee capability; it is not a required creation action.
- Do not display distance/travel estimates unless a supported routing service returns them.

## 6. Timezone

- Resolve IANA timezone from the confirmed event coordinates/venue.
- Display a human-readable label such as SAST (UTC+02:00).
- Re-evaluate timezone if the location changes.
- If timezone cannot be resolved, block progression until resolved or an authorised fallback is supplied.
- Reinterpret the Screen 1 local date/time only after explaining any timezone change that would alter the event instant.

## 7. Validation

- Venue Event: canonical venue selected and confirmed.
- Public Event: venue/place name, address, resolved coordinates and pin confirmation.
- Valid timezone resolved.
- Account is authorised for selected event type and venue.
- If location changes after date/time entry, revalidate the event schedule.

## 8. Acceptance checks

- Venue Owner sees only authorised Venue Event venue choices.
- Event Organiser can create Venue Event or Public Event.
- Public Event captures venue name and address and confirms coordinates.
- Device GPS is never silently substituted for the event venue.
- Map, address, venue and timezone remain synchronised.
- Online-only events cannot be selected or published in this version.

## Reconciled requirements

- This screen owns physical location, canonical venue/place association, confirmed coordinates and event timezone only. Event date/start/end are captured on Screen 1.
- Public Event location is a physical place. Device GPS is an optional aid and must never be silently treated as the event venue.
- For Public Events, retain the entered place name and address, geocode the address, show the resolved map pin and require explicit confirmation.
- If an event-linked Flash Drop is enabled, it inherits this event's confirmed venue/location; the organiser cannot associate it with a different venue.
