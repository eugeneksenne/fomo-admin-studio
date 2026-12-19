---
title: "Create Event — Senior UX/UI Design Review and Screen Blueprint"
version: "1.3.0"
last_updated: "2026-12-19"
status: "Design direction and implementation blueprint"
---

# Create Event — Senior UX/UI Design Review

**Applies to:** Android and iOS  
**Parent:** [Complete Create Event UX & Functional Requirements](../../create-event-ux-functional-specification.md)  
**Screen contracts:** The six version-matched documents in this folder  
**Design direction:** Premium Dark FOMO

## 1. Senior design assessment

The six-step structure is sound and should remain. The principal design risk is not missing screens; it is making the flow feel like six long forms. The interface should read as a guided publishing experience with a clear visual hierarchy, compact summaries and progressive disclosure.

### Decisions for the design/build agent

1. Keep exactly six top-level steps. Do not add a separate poster, ticket, template or confirmation step.
2. Use one clear page title, a compact step indicator and a single primary action per screen.
3. Keep the form content in one vertical scroll region. Keep the bottom action area sticky and safe-area aware.
4. Show optional controls only when relevant; do not expose every advanced setting at once.
5. Use cards to group related information, not to wrap every individual field.
6. Use real saved data in previews. Never use placeholder posters, fake upload progress or fabricated venue/ticket states.
7. All six screens share the same layout grid, spacing, field heights, button styles, corner radii and error treatment.
8. The Flash Drop editor is a focused sub-flow launched from Screen 5, not a seventh wizard step.
9. Do not add a second navigation bar, bottom app navigation or unrelated discovery UI inside the wizard.
10. On narrow phones, prioritise a single column. On wider devices, constrain content width; do not stretch fields across the full tablet canvas.

## 2. Shared visual system and shell

### 2.1 Screen frame

- Background: near-black / deep charcoal.
- Content surface: subtly lighter charcoal, differentiated by tone rather than bright borders.
- Primary text: warm white. Secondary text: muted neutral grey.
- Purple: reserved for primary actions, selected controls, active progress and meaningful focus states.
- Avoid neon, glow, decorative gradients, bright purple card outlines and unnecessary icon decoration.
- Use consistent typography roles: page title, section heading, field label, body/helper text, metadata and validation message.
- Use the app's established FOMO typography tokens. Do not introduce a new font family solely for this flow.

### 2.2 Header and progress

Header:
- Back control at leading edge.
- Current screen title.
- Save Draft action at trailing edge.
- Header remains visually stable across steps.

Progress:
- Show compact "Step X of 6" text plus a six-segment progress indicator.
- Completed segments use the active accent and a check state; current is clearly highlighted; upcoming is muted.
- Do not make six full-width labels compete with the form on small screens.
- Progress is informational, not a substitute for screen titles.

### 2.3 Content and actions

- One scrollable content column with grouped sections.
- Sticky bottom action area separated subtly from scrolling content.
- Primary action full width; secondary action appears as a text/quiet button only when needed.
- Respect system bars, keyboard insets, gesture navigation and iOS home indicator.
- When the keyboard opens, the active field and validation message remain visible; the sticky action must not cover text entry.
- Disable primary action only for a known blocking reason and show the reason beside the relevant field or section.

### 2.4 Components

Use shared components for: text field, multiline field, single-select option, multi-select chip, upload tile, image preview, venue result, ticket card, summary card, inline error, empty state, loading state, confirmation dialog, sticky action footer and step progress.

Do not create visually different versions of the same control on different screens without a functional reason.

## 3. Screen 1 — Event Basics

### Layout order

1. Header and progress: "Create Event", Step 1 of 6.
2. Event name field (full width).
3. Event type selector.
4. Event poster upload / preview.
5. Event date.
6. Start and end time controls.
7. Continue footer.

### Visual and interaction direction

- Event name is the first and most visually prominent field.
- Event type uses two large selectable rows/cards: Venue Event and Public Event. Venue Owners see only Venue Event; do not show a disabled Public Event option.
- Poster is a prominent portrait tile with a 2:3 crop guide. Before upload, show a neutral add-media affordance; after upload, show the actual image with Replace and Remove actions.
- Date uses a native date picker. Start and end time sit together as a paired control on wider phones and stack on narrow widths.
- If the end time is on another day, show an explicit end-date label such as "Ends the following day"; never leave overnight interpretation implicit.
- Show timezone helper text: "Confirmed after location is selected".
- Do not put venue search, category, organiser identity or a long event description on this screen. Those are not part of the agreed lean first step; category and descriptions belong to Screen 3.
- Do not show optional fields that compete with the required basics.

### States

- Empty: name, type, poster and date/time controls are visibly ready for input.
- Poster uploading: progress tied to actual upload state; allow safe cancellation if supported.
- Poster upload failed: inline error and Retry / Replace; do not mark complete.
- Invalid name/date/time: inline message and retained input.
- Overnight: explicit next-day label and resulting date.
- Save pending/offline: distinguish local unsynced changes from server-confirmed draft.

## 4. Screen 2 — Location

### Venue Event

- Venue Owner: show only venues the current account is authorised to manage. Preselect the only eligible venue; if multiple, show a searchable list.
- Event Organiser: provide search over canonical FOMO venues. Results show image, venue name and locality/address.
- Selected venue becomes a compact confirmation card with Change action.
- Never create a duplicate venue from this step.

### Public Event

- Only Event Organisers can access this path.
- Show Place / Venue Name and Address search as the main inputs.
- Device location is an optional assist, clearly labelled as current device location; never imply it is the event venue automatically.
- After address resolution, show a map preview and one movable/correctable pin where supported.
- Require an explicit "Confirm event location" action.
- If coordinates cannot be resolved, keep the screen in an editable error state; do not invent a pin.

### Timezone

- After confirmed location, show a compact timezone row (e.g. SAST · UTC+02:00).
- If changing location changes timezone interpretation, explain the impact and require reconfirmation of event date/time.

### States

- Venue search loading, no results, network error and selected result.
- Permission denied for location assistance: manual address search remains fully usable.
- Address unresolved / ambiguous: offer correction and do not allow confirmation.
- Map loading/failure: preserve address; allow retry. Do not claim pin confirmation without map/location service acknowledgement.
- Permission mismatch: show a blocking message if server rejects venue access.

## 5. Screen 3 — Event Details

### Layout order

1. Category selector.
2. Short description.
3. Age restriction.
4. Dress code.
5. Music genres.
6. Full event description.
7. Amenities.
8. Additional information.

### Visual and interaction direction

- Use compact grouped sections with section headings and one-line helper text only where it reduces uncertainty.
- Category is a single-select list/chip group sourced from configurable taxonomy.
- Short description is a compact multiline field; full description is a separate larger field with 1,000-character counter.
- Age restriction is a single-select segmented/list control. Make selected text explicit; colour alone is insufficient.
- Dress code is a compact single-select control. Selecting Custom reveals a text field inline.
- Music genres use wrapping chips, not large image cards for every genre. Show "0 of 3 selected"; at three, remaining choices are visibly unavailable with a short explanation.
- Amenities use wrapping multi-select chips.
- Additional information is collapsed behind a clear "Add additional information" disclosure until expanded.
- Avoid repeating event name, venue or schedule on this screen.

### States

- Empty optional sections remain visually quiet.
- Custom dress code reveals its field and validates it.
- Genre limit reached provides clear feedback without hiding choices.
- Character limits show remaining/used count and never silently truncate text.
- Configurable category/genre data loading and failure states must be handled.

## 6. Screen 4 — Tickets & Pricing

### Layout order

1. Admission mode: Ticketed / Free Entry.
2. Ticket summary (when configured).
3. Ticket cards.
4. Add Ticket Type action.
5. Compact inventory/price summary.
6. Continue footer.

### Visual and interaction direction

- Admission mode is selected before ticket configuration.
- Ticketed mode shows enabled ticket cards and a prominent Add Ticket Type action.
- Free Entry mode shows a focused Complimentary / Free Entry configuration; do not show paid ticket fields or use a zero-price paid-ticket workaround.
- Each ticket card prioritises type/name, price, available quantity and sales window. Secondary details (inclusions, entry conditions, per-customer limits) appear in the editor.
- Add/Edit opens a focused editor surface with clearly labelled fields and Save / Cancel actions. On phones use a full-screen sheet/page if needed; avoid cramped dialogs.
- Table Booking displays number of tables and seats per table separately from ordinary admission inventory.
- Currency is explicit beside price; default ZAR for South African event markets.
- Disabled ticket categories remain available to edit/reactivate in the draft but are excluded from attendee-facing active totals.

### States

- No tickets yet: concise empty state and Add Ticket Type.
- Ticket editor open, validation errors, save pending and save failure.
- Ticketed mode with no valid active ticket: blocking message.
- Free Entry incomplete: identify the missing capacity/conditions required by the existing contract.
- Inventory summary never adds table seats to ordinary ticket quantities.

## 7. Screen 5 — Flash Drop

### Default OFF state

- Title "Flash Drop" and a concise explanation that adding an offer is optional.
- A clear Add Flash Drop toggle.
- When OFF, show a quiet optional-state explanation and Continue. Do not show a large empty template gallery.

### ON state

Reveal the creation choices progressively:
1. Create New (primary).
2. Select a Template (secondary route to gallery).
3. Create from Scratch should not appear as a duplicate blank-editor action if it opens exactly the same editor as Create New. Use one clear blank-editor action.

### Template gallery

- Two columns when card width permits; one column on narrow layouts.
- Artwork is the main content; template name and category are secondary.
- Filters are compact horizontal chips and remain horizontally scrollable.
- Selecting a template opens a preview/customisation path; do not silently create a saved promotion from a tap.
- Templates are editable and centrally managed/versioned.

### Saved Flash Drop preview

- Show actual artwork, title, subtitle, price/free state and optional offer-time window.
- Show the inherited/confirmed venue association.
- Edit and Remove are explicit actions; Remove requires confirmation.
- Do not show countdown, claim count, QR, voucher, reservation or redemption code.
- Offer Time is an optional applicable time window (e.g. 20:00–22:00), not event schedule or expiry.

### Flash Drop editor

The editor is a dedicated focused workspace:
- Artwork canvas at the real promotional-card aspect ratio.
- Safe-area guides shown while editing; never persist guides into exported artwork.
- Text layers are selectable and draggable directly on canvas.
- Add Text creates a new editable layer and opens text input/keyboard.
- Title and subtitle are editable layers; maintain semantic fields for card metadata.
- A selected layer exposes a contextual toolbar: Font, Style/Weight, Colour, Size, Alignment, Layer Order and Delete.
- Font selector shows only approved/bundled fonts. Style options reflect supported weights.
- Colour picker includes a small curated palette plus custom colour if supported; show contrast warning against the artwork where legibility is poor.
- Size slider shows current numeric value and supports fine adjustments.
- Dragging has touch-safe handles/selection outline; offer accessible nudge controls as an alternative to drag.
- Undo and Redo reflect actual editor history. Reset restores the chosen template layout only after confirmation.
- Text must remain within safe bounds; prevent overlap with protected price/venue metadata.
- Save returns to Screen 5 with the saved preview. Cancel prompts only if unsaved changes exist.

### Editor states

- Artwork loading / failed / retry.
- No layer selected / selected layer.
- Text entry / keyboard visible.
- Font catalogue loading or unavailable.
- Undo/redo enabled and disabled states.
- Unsaved changes confirmation.
- Save in progress / save success / save failure.
- Touch drag and accessible position-adjustment states.
- Small-screen toolbar must remain reachable without covering the active canvas selection.

## 8. Screen 6 — Review & Publish

### Layout order

1. Event hero preview (actual poster, name, type and date).
2. Basics summary.
3. Location summary.
4. Event Details summary.
5. Tickets & Pricing summary.
6. Flash Drop summary (or "Not Added").
7. Visibility selector.
8. Notification preference, only where supported.
9. Validation summary if required.
10. Sticky Publish Event and Save as Draft actions.

### Visual and interaction direction

- Summary cards are compact, readable and ordered exactly like the wizard.
- Each section has one Edit action routing to its owning step; return to Review after edit.
- Show only configured values. Never render "Not set" rows for optional fields.
- Venue/address and event-local timezone must be visible.
- Ticket summary separates admission tickets from table inventory.
- Flash Drop summary shows actual saved artwork and content, or a simple Not Added state.
- Public/Private is a clear explicit choice. Do not invent invite links or guest-list controls.
- Publish is the single dominant action. Save as Draft is quieter but discoverable.
- Validation errors appear in a concise grouped list with direct Edit links. Do not rely on a toast for blocking errors.

### Publish feedback

- During publish, lock duplicate taps and show a clear progress state.
- Success is shown only after backend confirmation.
- If event succeeds but Flash Drop publication fails, show the event as published and the Flash Drop as requiring retry; retry must not create another event.
- If event publication fails, retain the entire draft and return actionable error details.

## 9. Responsive behaviour

### Compact phones

- Single-column form.
- Full-width primary action.
- Paired controls stack when labels or touch targets would become cramped.
- Template gallery uses one column if two columns compromise artwork readability.
- Editor canvas scales to available width; editing controls remain reachable.

### Standard phones

- Single-column form with paired date/time controls where they fit.
- Two-column template gallery.
- Sticky footer with safe-area inset.

### Tablets / large screens

- Constrain form/editor content to a comfortable maximum width.
- Use a two-column layout only for naturally paired groups (e.g. date/time, ticket editor sections); keep reading order logical.
- Do not turn the wizard into a dashboard.

## 10. Accessibility and interaction quality

- Minimum platform-appropriate touch targets; no tiny drag handles as the only way to move text.
- All fields, selected states, progress, upload status and validation messages have accessible names/announcements.
- Support system font scaling without clipping.
- Maintain logical focus order and restore focus after returning from an editor.
- Do not communicate state through colour alone.
- Respect reduced motion and platform accessibility settings.
- Provide keyboard-safe scrolling and visible focus indicators.
- All destructive actions require confirmation; ordinary navigation does not.

## 11. Cross-screen consistency and product corrections

The v1.1 source documents contain a few legacy descriptions that must not be carried into UI mocks or implementation:
- Use **Event Basics** for Screen 1, not "Event Identity".
- Use **Location** for Screen 2, not "Date & Location"; date/time belongs on Screen 1.
- Category and short description belong on Screen 3, not Screen 1.
- The six-step progress labels must match the six current screen documents.
- Flash Drop core content is image, title, subtitle, price/free state and optional offer-time window. Do not reintroduce expiry, quantity claim, redemption conditions or in-app claim flows.
- Use the latest Screen 4 decision: Ticketed or explicit Free Entry; no separate RSVP flow.
- Do not show organiser identity as an editable arbitrary profile choice.

If any older parent-document paragraph conflicts with the screen-level contracts and this review, raise it for reconciliation rather than implementing both behaviours.

## 12. Definition of design-ready

A screen is design-ready only when its design includes:
- Default state.
- Populated state.
- Empty state where applicable.
- Loading state where asynchronous data is involved.
- Validation and error states.
- Disabled/ineligible state where role or permission applies.
- Keyboard-open state for text-entry screens.
- Save/persistence feedback.
- Back-navigation and resume behaviour.
- Small-phone and larger-screen layout.
- Accessibility labels, focus order and non-colour state cues.

A Flash Drop editor design is not complete until text can be added, selected, moved by drag and accessible alternatives, restyled, recoloured, resized, reordered where supported, undone/redone, reset and saved.

## 13. Handoff requirements

The design/build handoff must include:
1. One annotated high-fidelity screen for each of the six wizard steps.
2. Flash Drop template gallery and template preview.
3. Flash Drop editor with no selection, selected text layer, font picker, colour picker and size controls.
4. Ticket editor for a paid ticket, Table Booking and Free Entry.
5. Review screen with Flash Drop enabled and disabled variants.
6. Key error, loading, empty and success states.
7. Component inventory and design tokens.
8. Interaction prototype demonstrating navigation, draft save, edit shortcuts and editor interactions.
9. Notes for Android/iOS platform differences.
10. A traceability checklist mapping every design element to the relevant screen spec and acceptance criteria.

Do not begin application implementation from static mockups alone. The design must be reconciled with the screen contracts and live backend capabilities first.


## 14. v1.3.0 reconciliation additions

The complete owner brief is accepted as an expanded requirements source, subject to the latest product decisions recorded in the Product Decision Register.

Design additions:
- Poster upload, real preview, non-destructive crop, replace/remove, progress, retry and failure states; expose Create Poster only if an approved tool exists.
- Read-only authenticated organiser identity context; never design arbitrary profile impersonation.
- Screen 3 category and short-description controls, with a configurable category taxonomy.
- Ticket editor variants for Early Bird, General Admission, VIP, Table Booking and Custom, plus a distinct Free Entry mode. Keep advanced settings conditional on live backend support.
- Template gallery with preview-before-edit, template category filters and centrally managed/versioned content.
- Flash Drop editor states for artwork loading/failure, selected/unselected text layer, text input/keyboard, font picker, colour picker, size adjustment, undo/redo, reset confirmation, unsaved changes and save failure.
- Review validation summary with direct edit links and a distinct partial-success state if event publication succeeds but Flash Drop publication fails.
- Draft recovery, keyboard-safe layouts, screen-reader announcements, scalable text and accessible non-drag movement controls.
- Analytics coverage as specified in shared-rules.md; never expose sensitive user content in event analytics.

Do not restore superseded field ownership or prohibited Flash Drop redemption/expiry behaviours.
