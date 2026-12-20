---
title: "Event Management Specification Index"
version: "1.0.0"
status: "Product specification index"
created: "2026-12-20"
last_updated: "2026-12-20"
---

# Event Management — Specification Index

This folder defines the organiser onboarding and Event Management experience surrounding the existing six-step Create Event wizard.

## Recommended reading order

1. [Organiser Registration and Access](04-organiser-registration-and-access.md) — profile creation, returning login, access gates and profile management.
2. [Event Management Landing](01-event-management-landing.md) — My Events, navigation and entry points.
3. [Event Management Detail](02-event-management-detail.md) — the event-specific operational workspace.
4. [Ticket Sales Management](03-ticket-sales-management.md) — event-scoped sales as the primary route and the universal aggregate as secondary.
5. [Venue Partnerships and Connections](05-venue-partnerships-and-connections.md) — organiser requests, venue-owner approval, relationship scope and revocation.
6. [Live Backend Integration Audit](06-live-backend-integration-audit.md) — verified existing Supabase capabilities, integration gaps, security blockers and implementation sequence.
7. [Persistent Venue Partnership Backend Contract](07-persistent-venue-partnership-backend-contract.md) — proposed request/relationship/audit model, event-type gates, company ownership, permissions and migration plan.

## End-to-end relationship

- A user signs in through the existing FOMO authentication system.
- The user creates an Event Organiser profile and receives only the capabilities granted by the backend.
- An active organiser enters Event Management.
- The organiser can create Public Events using the existing flow, subject to permission and validation.
- A Venue Event requires an approved connection to the exact venue/branch, or another explicitly authorised venue relationship.
- The venue must have an approved venue-owner claim and an active authorised decision-maker before it can approve a partnership request.
- Once an event exists, the organiser opens it from My Events to access its operational workspace and event-specific Ticket Sales.

## Protected boundary: existing event creation

The six-step Create Event wizard is already built and remains the source of truth. These documents do not redesign, rewrite, reorder or replace its screens, fields or behaviour. New onboarding and partnership capabilities connect to the existing permission and venue-selection checks outside the wizard.

The canonical wizard specifications remain in [Create Event](../create-event/README.md).

## Implementation discipline

These documents define the target product behaviour; they do not prove implementation. Before coding, reconcile all flows against live Supabase schema, migrations, RLS, auth, event/ticket contracts, venue claims/memberships and notification services. Do not invent database fields, enums, APIs or permissions. Track acceptance criteria with implementation evidence.
