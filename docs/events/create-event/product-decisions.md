---
title: "Create Event — Product Decision Register"
version: "1.1.0"
last_updated: "2026-12-19"
status: "Decisions for v1.1.0 baseline"
---

# Product Decision Register

This register closes the open questions from the v1.0.0 specification where prior owner direction exists, and explicitly records remaining implementation dependencies.

| # | Topic | Decision for v1.1.0 | Rationale / boundary |
|---|---|---|---|
| 1 | Multiple Flash Drops during initial creation | One Flash Drop maximum in the six-step wizard. Multiple linked drops may be managed after event creation. | Keeps initial flow simple while architecture supports multiple promotions. |
| 2 | Free events / RSVP | Free Entry is supported as an explicit admission mode using a Complimentary/Free Entry configuration. No separate RSVP/reservation system is introduced in this version. | A free event must not be forced to create a paid ticket. |
| 3 | Online events | Not supported in this version. Events require a physical venue/place. | Flash Drops and event location behaviour are physical-location based. |
| 4 | Visibility | Configure Public/Private on Review & Publish. | Visibility is a final publishing choice; private access must reuse existing access-control capabilities. |
| 5 | Flash Drop activation timing | Event-linked Flash Drop may be drafted with the event, but cannot become public before event publication. It may become Active or Scheduled only after event publication succeeds. | Prevents orphaned public promotions. |
| 6 | Template management | Templates are centrally managed and versioned in an admin-managed content library. Clients render published templates. | Allows controlled template expansion without app release dependency. |
| 7 | Flash Drop linked to multiple events | One parent event per event-linked Flash Drop in this version. Standalone Flash Drops have no event association. | Keeps lifecycle and venue/event context unambiguous. |
| 8 | Edit/pause active Flash Drop | Organiser may edit or pause through Flash Drop/Event Management subject to current permissions and backend status rules. Material changes may require revalidation. | Existing lifecycle includes Paused; UI must reflect server-authoritative status. |
| 9 | Redemption codes / QR | Not supported. No in-app claim, QR, voucher, redemption-code or reservation flow. Users visit the physical venue to claim. | Explicit existing product direction. |
| 10 | Tickets plus promotion | Yes. Event tickets/admission and a Flash Drop are separate concepts and may coexist. | Flash Drop is a promotion, not a ticket type. |

## Additional owner constraints carried into this version

- Venue Owners create Venue Events only.
- Event Organisers may create Venue Events or Public Events.
- Venue Events use the canonical FOMO venue database.
- Public Events require a public-facing physical place name/address and confirmed coordinates; device GPS is assistance only, not assumed venue location.
- Flash Drop core fields: image, title, subtitle, price/free state, and optional offer-time window (e.g. 20:00–22:00). Offer time is not event time or an expiry date.
- Flash Drop visual editor supports adding and dragging text layers, font family/type and style, font colour and size.
- Flash Drops are venue-visit offers; users go to the venue to claim. No in-app claim action or redemption workflow.
- Flash Drop linked to an event inherits the event's venue and cannot point to a different venue.

## Contract dependencies to verify before implementation

These are not permission to invent schema:
- Existing event type enum and role/permission rules.
- Existing canonical venue/location relations for Venue Event and Public Event.
- Ticket/admission contract for Free Entry and table capacity.
- Flash Drop core content fields and artwork/text-layer persistence.
- Template library publication/version model.
- Event/Flash Drop transaction, idempotency and partial-failure handling.
- Public/private visibility and private-event access enforcement.

Any unsupported contract item must be raised as a separate schema/API decision before implementation. Do not silently implement a UI-only fiction.
