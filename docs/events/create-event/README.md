---
title: "Create Event and Event Management Specifications"
version: "1.4.0"
last_updated: "2026-12-19"
---

# FOMO — Event Management and Create Event

**Specification set:** v1.4.0  
**Parent document:** [Complete Create Event UX & Functional Requirements](../create-event-ux-functional-specification.md)

This specification set defines the organiser's Event Management hub, event-specific management entry point and the six-screen Create Event wizard.

## Organiser navigation architecture

1. [Event Management landing screen](../event-management/01-event-management-landing.md) — My Events dashboard.
2. [Create Event wizard](#fixed-six-screen-creation-journey) — opened only by selecting Create New Event.
3. [Event Management Detail](../event-management/02-event-management-detail.md) — event-specific controls and information.

## Fixed six-screen creation journey

1. [Event Basics](01-event-basics.md)
2. [Location](02-location.md)
3. [Event Details](03-event-details.md)
4. [Tickets & Pricing](04-tickets-pricing.md)
5. [Flash Drop](05-flash-drop.md)
6. [Review & Publish](06-review-publish.md)

## Design review and supporting decisions

- [Senior UX/UI design review and screen blueprint](senior-ux-ui-design-review.md)
- [Product Decisions](product-decisions.md)
- [Shared UX and implementation rules](shared-rules.md)

## Non-negotiable product rules

- Event Management is the organiser's landing screen; do not open the creation wizard automatically.
- Create New Event opens Screen 1 — Event Basics.
- Upcoming, Live and Drafts are separate data-driven collections with independent empty/loading/error states.
- Drafts must never appear as published events.
- Event cards open Event Management Detail; available actions depend on lifecycle status and server permissions.
- Cancellation and draft deletion are separate confirmed operations.
- Exactly six top-level wizard steps.
- Flash Drop is optional and always Screen 5.
- Review & Publish is always Screen 6.
- Screen 1 contains event name, event type, poster/media, event date and start/end time.
- Screen 2 handles the location appropriate to the selected event type and account role.
- Venue Owners can create Venue Events only.
- Event Organisers can create Venue Events or Public Events.
- The initial wizard attaches at most one Flash Drop; event management can manage additional drops.
- Flash Drops are physical venue promotions. Users visit the venue to claim; there is no in-app claim, reservation, voucher, QR redemption or redemption-code flow.
- Do not invent database fields or migrations from UX documents. Reconcile with live contracts first.

## v1.4.0 reconciliation

The organiser dashboard and event detail entry point are outside the six-step wizard. The six existing screen contracts and their product decisions remain in force. The landing dashboard must use real organiser-authorised event data and server-authoritative lifecycle state.
