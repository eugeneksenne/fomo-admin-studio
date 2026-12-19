---
title: "Create Event — Screen 5: Flash Drop"
version: "1.3.0"
last_updated: "2026-12-19"
---

# Screen 5 — Flash Drop

**Step:** 5 of 6  
**Purpose:** Optionally attach one physical-venue promotion to the event. This screen is mandatory in the wizard sequence but the promotion itself is optional.

## 1. Entry and toggle

Show **Add Flash Drop** with ON/OFF toggle and concise explanation.

OFF:
- No Flash Drop is created or attached.
- Preserve any previously saved Flash Drop draft if the organiser toggles OFF, but mark it detached/disabled for this event draft; ask before permanently deleting it.
- Continue is available.

ON:
- Reveal Create New, Select a Template and Create from Scratch.
- The organiser must save one complete promotion before continuing.
- The initial event wizard supports one attached Flash Drop. Additional drops can be created later from Event Management.

## 2. Eligibility and association

- Flash Drop creation is available only to authorised Venue Owners and Event Organisers.
- The promotion must be associated with a physical venue.
- For a Venue Event, inherit the event's canonical venue; do not allow a conflicting venue selection in the Flash Drop editor.
- For a Public Event, use the confirmed physical event location/venue record. If it cannot be associated with a valid venue/location record, Flash Drop must remain unavailable until the location is resolved.
- An event-linked Flash Drop may be saved as a draft alongside the event draft, but it must not become public before the parent event is successfully published.
- On publication, publish or schedule the Flash Drop only after the event publication succeeds.
- Standalone Flash Drops remain supported through the separate Flash Drop creation/management entry point, not by bypassing this event wizard's venue requirement.

## 3. Flash Drop content fields

The core organiser-facing content is intentionally simple:
- **Image / Artwork** — promotional image.
- **Title** — offer title.
- **Subtitle** — supporting offer detail.
- **Price** — promotional price or an explicit Free label.
- **Offer Time (optional)** — time window during which the offer applies, e.g. 20:00–22:00. This is not an event start/end time and is not an expiry/countdown timer.

Do not add a mandatory expiry date, countdown, redemption code, quantity claim counter, reservation or voucher field to this editor. Any campaign scheduling/status controls required by the backend are operational metadata, not extra consumer-facing offer fields.

## 4. Create New / Create from Scratch

Both actions open the same blank editor. After save, return to Screen 5 with the completed Flash Drop preview. "Create New" is the prominent action; "Create from Scratch" is a secondary entry point only if the template choice is also present. Avoid presenting duplicate actions that open identical empty editors without explaining the distinction.

## 5. Template gallery

Template gallery is expandable and content-managed. Initial templates:
1. Ladies Night.
2. Happy Hour.
3. VIP Table.
4. Beer Special.
5. Cider Special.
6. Free Cocktail.
7. Drink Special.
8. Bottle Special.
9. Food Special.
10. Combo Special.
11. Entry Special.
12. Limited Offer.
13. Birthday Special.
14. Student Special.
15. Weekend Special.
16. Custom Offer.

Filters: All Templates, Nightlife, Drinks, VIP, Food, Offers. Use two columns when space permits; adapt to one column on narrow layouts. Template preview precedes editor. All template content and layout remain editable. Templates are centrally managed and versioned in an admin-managed content library; clients consume published templates and must handle unavailable/retired templates gracefully.

## 6. Flash Drop editor — visual customisation

The editor must include a live preview and a focused editing toolbar. Organisers can:
- Change the artwork.
- Add one or more text layers.
- Edit title and subtitle text.
- Drag text layers to reposition them directly on the artwork.
- Select a text layer to edit it.
- Change font family/type from the approved available font list.
- Change font style/weight where supported (e.g. regular/bold).
- Change font colour using an accessible colour picker with readable contrast guidance.
- Change font size using a slider and numeric/current-size feedback.
- Align text and bring text layers forward/backward where layer ordering exists.
- Undo/redo the most recent editor actions.
- Reset to the selected template's original layout with confirmation.
- Preview the final artwork at the actual promotional-card aspect ratio.

Text layers must stay inside the safe content area and must not cover mandatory card elements. The editor must work with touch gestures on Android and iOS; provide accessible non-drag alternatives for position adjustments. Preserve text-layer content, font settings, colour, size and coordinates in the draft. Do not promise arbitrary fonts beyond the supported bundled/approved font catalogue.

## 7. Preview card

Show actual saved artwork, title, subtitle, price/free label and optional offer-time window. Show venue association. Distance may be displayed only when valid location data exists. Use the established Flash Drop card design: promotional badge top-left, notification bell top-right where applicable, price prominent, distance plate bottom-right when supported. No countdown timer, neon glow or purple outline.

## 8. Claim and redemption model — explicit exclusions

Flash Drops are venue-visit promotions:
- Users visit the venue to claim the offer.
- No in-app Claim/Redeem button.
- No reservation flow.
- No voucher issuance.
- No QR-based redemption.
- No redemption-code workflow.
- No in-app claim counter or claimed-count inventory.
- Quantity, if ever used internally, is informational and must not imply a claim reservation.
- Route/directions takes the user to the physical venue.

These exclusions apply to event-linked and standalone Flash Drops unless the product owner explicitly changes the product model in a future version.

## 9. Responsible promotions

For alcohol-related templates/offers:
- Apply local legal age restrictions and marketing rules.
- Do not target minors.
- Display eligibility/offer conditions clearly in the subtitle or supported offer text.
- Validate the event/venue age restriction and offer eligibility together.
- Do not automatically infer that a "Free Cocktail" promotion is eligible for all ages.

## 10. Validation and navigation

- If OFF, Continue → Screen 6.
- If ON, require image, title, subtitle and a valid price/free state.
- Offer Time is optional; if supplied, validate a start/end time window and allow overnight ranges only when explicitly supported.
- Venue association must be valid and inherited/confirmed.
- Save returns to Screen 5.
- Edit reopens the same editor with all saved layers/settings.
- Remove asks for confirmation.
- Publish parent event first; only then publish/schedule the linked Flash Drop.

## 11. Acceptance checks

- Flash Drop remains Screen 5, separate from Review.
- OFF allows progression without creating a promotion.
- ON requires a completed promotion.
- Initial wizard attaches no more than one promotion.
- Template and scratch paths open the same fully capable editor.
- Text can be added, dragged, restyled, recoloured and resized.
- Offer Time is optional and means offer-valid time window, not expiry.
- Promotion is tied to the event's physical venue.
- No claim, QR, voucher, reservation or countdown functionality appears.
- A linked Flash Drop never becomes public before the parent event is published.

## Reconciled requirements

- Preserve the supplied template categories: Ladies Night, Happy Hour, VIP Table, Beer Special, Cider Special, Free Cocktail, Drink Special, Bottle Special, Food Special, Combo Special, Entry Special, Limited Offer, Birthday Special, Student Special, Weekend Special and Custom Offer.
- Gallery selection opens a preview/customisation stage before the editor. Templates are editable and centrally managed/versioned.
- The editor must support artwork replacement; title/subtitle and additional text layers; direct drag positioning; font family/type, style/weight, colour and size; alignment; layer order where supported; undo/redo; confirmed reset; safe-area constraints; accessible nudge alternatives; and save/cancel states.
- Canonical consumer-facing content is image, title, subtitle, price/free state and optional Offer Time. Offer Time describes when the offer applies (for example 20:00–22:00), not event time, expiry or a countdown.
- Do not add validity/expiry, claim quantity, redemption conditions, claim counters, reservation, voucher, QR or redemption-code functionality.
- A maximum of one Flash Drop may be attached in the initial event wizard. Additional promotions are managed later through Event Management.
- Event-linked Flash Drop inherits the event's confirmed physical venue and cannot be published before its parent event is successfully published.
