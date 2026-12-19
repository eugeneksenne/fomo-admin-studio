---
title: "Create Event — Screen 4: Tickets and Pricing"
version: "1.3.0"
last_updated: "2026-12-19"
---

# Screen 4 — Tickets & Pricing

**Step:** 4 of 6  
**Purpose:** Configure admission in a clear way for paid and free events.

## 1. Admission mode

At the top, require one admission mode:
- **Ticketed** — one or more enabled ticket categories are required.
- **Free Entry** — no paid ticket sales; configure a Complimentary / Free Entry admission record with any applicable capacity and entry conditions.

Do not introduce a separate RSVP/reservation workflow in this release. Do not describe a complimentary ticket as a paid ticket with a zero-price workaround.

## 2. Ticket list

Display each enabled ticket as a dark card:
- Name and ticket type.
- Short description.
- Price and currency.
- Quantity/capacity.
- Sales start/end.
- Status.
- Edit and enable/disable controls.

Disabled categories are retained in the draft but excluded from attendee-facing availability and the review's active ticket summary.

## 3. Supported ticket types

### Early Bird
Name, description, price, currency, quantity, sales start/end, per-customer limit, entry conditions.

### General Admission
Name, description, price, currency, quantity, sales period, per-customer limit, entry conditions.

### VIP
Name, description, price, currency, quantity, sales period, inclusions, per-customer limit, entry conditions.

### Table Booking
Table/package name, price, currency, number of tables, seats per table/capacity, inclusions, booking conditions and sales period. Table inventory is not interchangeable with general admission ticket quantity. Capacity calculations must prevent overselling seats/tables.

### Complimentary
Free ticket/admission type, quantity or capacity, claim/issue period, eligibility, entry conditions and optional approval/access code if supported by the existing ticketing contract. Do not add in-app Flash Drop claim functionality here.

### Custom
Organiser-defined name, description, price, currency, quantity/capacity, sales period and entry conditions.

## 4. Ticket editor

- Add Ticket Type opens a focused editor.
- Validate price >= 0; currency follows event market (ZAR default for South African events).
- Quantity must be a positive integer where inventory is limited; support an explicitly unlimited capacity only if the backend contract supports it.
- Sales end must be later than sales start.
- Sales windows must be compatible with event start/end.
- Maximum tickets per customer must be positive and no greater than available quantity where applicable.
- Transfer permissions are exposed only if supported by the existing ticketing implementation.
- Save returns to ticket list and updates summary immediately from local draft state.

## 5. Summary

Show:
- Admission mode.
- Active ticket categories.
- Starting price (or Free Entry).
- Total admission inventory where meaningful.
- Table count and seat capacity separately.
- Overall sales window.

Never add table seats to ordinary admission ticket inventory.

## 6. Validation

- Ticketed mode requires at least one valid enabled paid ticket.
- Free Entry mode requires an explicit free admission configuration.
- No negative price, invalid quantity, overlapping/invalid sales periods or invalid table capacity.
- Do not allow a draft with no admission mode to publish.

## 7. Navigation

Continue → Screen 5: Flash Drop. Save Draft persists all ticket records and admission mode.

## 8. Acceptance checks

- Ticketed and Free Entry events both work.
- Complimentary/Free Entry is a first-class mode, not an accidental zero-price ticket.
- Multiple ticket types can be created, edited and disabled.
- Table capacity is modelled and summarised separately.
- Currency and sales windows are clear.
- No unsupported RSVP or payment behaviour is implied.

## Reconciled requirements

- Supported ticket types: Early Bird, General Admission, VIP, Table Booking and Custom.
- Free Entry is a distinct admission mode with a supported free-admission/capacity configuration. Do not model it as a Complimentary paid-ticket category with price zero.
- Ticket editors may expose sales periods, quantity/capacity, maximum per customer, inclusions, entry conditions and transfer settings only when supported by the existing backend contract.
- Access codes, approval gates and transfer controls are not assumed capabilities; do not display them unless the live ticketing implementation supports them.
- Table count and seats per table remain separate from ordinary admission inventory. Prevent over-selling using the authoritative capacity contract.
- Tickets and an event-linked Flash Drop are separate and may coexist.
