---
title: "Create Event Screen Specifications"
version: "1.3.0"
last_updated: "2026-12-19"
---

# Create Event — Screen-by-Screen UX Specifications

**Specification set:** v1.3.0  
**Parent document:** [Complete Create Event UX & Functional Requirements](../create-event-ux-functional-specification.md)

This folder contains implementation-focused specifications. Each screen document defines layout, controls, interaction states, validation, navigation, persistence and acceptance checks.

## Fixed six-screen journey

1. [Event Basics](01-event-basics.md)
2. [Location](02-location.md)
3. [Event Details](03-event-details.md)
4. [Tickets & Pricing](04-tickets-pricing.md)
5. [Flash Drop](05-flash-drop.md)
6. [Review & Publish](06-review-publish.md)

## Design review and supporting decisions

- [Senior UX/UI design review and screen blueprint](senior-ux-ui-design-review.md)

## Supporting decisions

- [Product Decisions](product-decisions.md)
- [Shared UX and implementation rules](shared-rules.md)

## Non-negotiable product rules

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

## v1.3.0 reconciliation

The owner's complete Create Event brief is incorporated as a source of additional requirements, with the latest explicit product decisions taking precedence where requirements conflict. The master specification, six screen contracts, shared rules, decision register and design review are the coordinated authority.

Preserved additions include poster upload/crop/replace and optional approved poster creation; authenticated organiser identity; configurable event categories; expanded ticket types and ticket configuration; template preview and centrally managed template categories; review summaries and edit shortcuts; draft restoration; accessibility; analytics; and acceptance coverage.

Conflicts resolved: date/time remain on Screen 1; category and short description remain on Screen 3; location remains on Screen 2; Free Entry is an explicit admission mode; Flash Drops have no expiry, claim quantity, voucher, reservation, QR or redemption-code workflow.