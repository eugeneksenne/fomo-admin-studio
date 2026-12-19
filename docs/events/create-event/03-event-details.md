---
title: "Create Event — Screen 3: Event Details"
version: "1.3.0"
last_updated: "2026-12-19"
---

# Screen 3 — Event Details

**Step:** 3 of 6  
**Purpose:** Describe the event experience and the information attendees need.

## 1. Layout

Shared header/progress, scrollable grouped sections, sticky Continue. Use concise section labels and progressive disclosure for optional fields.

## 2. Category

Required single selection. Initial categories: Nightlife, Food, Prep, Travel, Other. Category list must be remotely/configurably extensible; do not hard-code the taxonomy into persistence logic.

## 3. Short description

- Required for publishing.
- Used in event preview/discovery cards.
- Short text with live character counter and backend-aligned maximum.
- Do not confuse this with the full event description.

## 4. Age restriction

Required single selection:
- All Ages.
- 18+.
- 21+.
- 25+.

The available choices must be filtered or validated against applicable local law and the event's country. Alcohol-related promotion eligibility must not permit underage targeting.

## 5. Dress code

Optional single selection:
- Any Dress Code.
- Smart Casual.
- Casual.
- Formal.
- All Black.
- Elegant.
- Themed.
- Custom.

Custom reveals a text field; selecting another option clears or preserves the custom value according to explicit UX confirmation.

## 6. Music genres

- Multi-select, maximum three.
- Initial values: House, Hip Hop, Afrobeats, Techno, Amapiano, R&B, Dancehall, Commercial, Deep House, Other.
- At three selections, unselected choices remain visible but disabled with explanatory helper text.
- Image-backed cards only where imagery improves recognition; avoid heavy image tiles for every genre.

## 7. Full event description

- Multi-line field.
- Maximum 1,000 characters.
- Character counter.
- Supports atmosphere, entertainment, performers, activities, programme and special experiences.
- Plain text in v1; do not imply rich-text formatting unless explicitly implemented.

## 8. Amenities

Optional multi-select chips: Bar, Food, Parking, Air Conditioning, Wi-Fi, VIP Area, Dance Floor, Outdoor Area, Smoking Area, Security, More. Store only selected supported values. Amenities describe facilities available at the event/location.

## 9. Additional information

Optional multi-line field for ID requirements, entry policy, re-entry policy, security, accessibility and other attendee instructions. Keep this separate from the marketing description.

## 10. Validation and navigation

- Category, short description and age restriction required for publish.
- Full description maximum 1,000 characters.
- Music genres maximum three.
- Optional dress code, amenities and additional information may remain empty.
- Continue → Screen 4: Tickets & Pricing.
- Save Draft persists all values.

## 11. Acceptance checks

- Category and age restriction are required.
- Three-genre limit is enforced in UI and server validation.
- Character limit is enforced without truncating user text silently.
- Optional fields can remain empty.
- Review displays the exact saved values.

## Reconciled requirements

- Screen 3 owns the configurable event category and short description as well as age restriction, dress code, music genres, full description, amenities and additional information.
- Preserve the distinction between short discovery-card summary and full event description.
- Category taxonomy must be remotely/configurably extensible; do not hard-code persistence around the initial Nightlife, Food, Prep, Travel and Other values.
- Optional sections remain optional; required publishing fields and limits must be validated without silently truncating user input.
