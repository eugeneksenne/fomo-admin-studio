---
title: "FOMO — Create Event: Complete UX Design & Functional Requirements"
version: "1.4.0"
status: "Product specification"
platforms:
  - Android
  - iOS
created: "2026-12-19"
last_updated: "2026-12-19"
---

# FOMO — Create Event
## Complete UX Design & Functional Requirements

**Product:** FOMO  
**Feature:** Create Event  
**Platforms:** Android and iOS  
**Design direction:** Premium Dark FOMO  
**Document type:** Full UX/UI product specification  
**Version:** 1.4.0  
**Status:** Product specification  
**Last updated:** 19 December 2026

## Version history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-12-19 | Initial consolidated six-screen Create Event specification. |\n| 1.1.0 | 2026-12-19 | Finalised product decisions and added six screen-level implementation specifications, role gating, Event Basics date/time capture, physical Public Event location rules, Free Entry, and Flash Drop editor/venue-visit behaviour. |\n| 1.2.0 | 2026-12-19 | Added senior UX/UI design review, screen-by-screen visual hierarchy, component placement, interaction states, responsive behaviour, editor interaction blueprint and legacy-conflict corrections. |\n| 1.3.0 | 2026-12-19 | Reconciled the complete owner brief; incorporated poster, organiser, ticket, template, persistence, accessibility, analytics and acceptance requirements while retaining the latest agreed field ownership and Flash Drop exclusions. |

## 1. Product overview

The FOMO Create Event experience allows users, venues and event organisers to create, configure and publish events through a six-screen guided process. The experience must be intuitive, visually premium, easy to navigate and consistent with the FOMO design system.

The creation process includes event identity, date and location, event details, tickets and pricing, optional Flash Drop creation, and final review and publishing. Flash Drop is a dedicated optional screen within the event creation process. It must remain separate from the Review & Publish screen.

### 1.1 Six-screen creation flow

| Step | Screen | Purpose |
|---|---|---|
| 1 | Event Identity | Establish event identity and organiser |
| 2 | Date & Location | Configure event date, time and venue |
| 3 | Event Details | Configure event information and experience |
| 4 | Tickets & Pricing | Configure admission and ticket categories |
| 5 | Flash Drop | Create an optional promotional offer |
| 6 | Review & Publish | Review and publish the event |

### 1.2 Core UX principles

- Premium dark visual design.
- Progressive information collection.
- Simple and intuitive navigation.
- Clear distinction between required and optional fields.
- Consistent controls and interaction patterns.
- Preserve information when navigating backwards.
- Support saving events as drafts.
- Allow organisers to edit previous sections.
- Avoid unnecessary visual clutter.
- Support Android and iOS native interactions.

## 2. Shared design system

### 2.1 Visual direction

All six screens must follow FOMO's premium dark design language.

**Background**
- Deep charcoal and near-black.
- Avoid pure white backgrounds.
- Use subtle tonal differences between sections.

**Typography**
- Warm white primary text.
- Muted grey secondary text.
- Clear hierarchy between headings, labels and descriptions.
- SF Pro-inspired typography.

**Accent colour**

Purple is reserved for primary buttons, active selections, progress indicators, active toggles and important interactive states.

**Cards**
- Dark charcoal surfaces.
- Rounded corners.
- Subtle separation from the background.
- No unnecessary purple outline borders.
- No neon glow.

**Photography**
- High-quality nightlife and lifestyle photography.
- Portrait event posters.
- Full-image promotional cards.
- Dark editorial photography treatment.

### 2.2 Shared header

Every screen must contain:
- Back arrow on the left.
- Screen title in the centre.
- Save Draft action on the right.

### 2.3 Progress indicator

Display all six creation steps:
1. Event Identity
2. Date & Location
3. Event Details
4. Tickets & Pricing
5. Flash Drop
6. Review & Publish

Progress states:
- Completed: purple circle with checkmark.
- Current: purple circle with step number.
- Upcoming: muted grey circle.
- Progress connecting line changes according to completion.

### 2.4 Buttons

**Primary button**
- Full-width purple.
- Rounded corners.
- Clear action label.
- Used for Continue and Publish Event.

**Secondary button**
- Dark surface or neutral text.
- Used for secondary actions.

### 2.5 Safe areas

All screens must respect:
- Android status bar.
- iOS Dynamic Island and notch.
- Bottom navigation and home-indicator safe areas.
- Device-specific screen dimensions.

Primary actions must remain accessible without being obscured by system navigation.

## 3. Screen 1 — Event Basics

**Purpose:** Capture event identity, type, poster and schedule. Location selection is handled on Screen 2.

### 3.1 Header
- Back arrow.
- Create Event.
- Save Draft.
- Progress: Step 1 of 6.

### 3.2 Event name
Required single-line field. Placeholder: "Enter event name...". Trim whitespace, enforce backend-aligned maximum length and show inline validation.

### 3.3 Event type
Required single selection:
- Venue Event.
- Public Event.

Venue Owners may create Venue Events only. Event Organisers may create Venue Events or Public Events. Enforce these permissions in both UI and backend.

### 3.4 Event poster / photo
Prominent portrait upload area, recommended 2:3 ratio. Actions: Add Poster, Create Poster (only if the approved poster tool exists), Replace and Remove. Show a real preview after upload, support non-destructive cropping, preserve the original, and show upload progress/errors. A poster is required before publishing.

### 3.5 Event date and time
Required:
- Event Date.
- Start Time.
- End Time.

Support overnight and multi-day events. When end time falls on a later date, explicitly display the end date. Screen 2 resolves the location timezone; do not silently use device timezone before that step.

### 3.6 Event category
Single selection: Nightlife, Food, Prep, Travel, Other. The category list must be extensible.

### 3.7 Short description
Short event summary used in previews/discovery cards. Required for publishing; show character counter and backend-aligned maximum.

### 3.8 Organiser
Show the authenticated authorised organiser identity (profile/business avatar, name and account type). Only allow selection among profiles the current account is authorised to represent. Do not allow arbitrary organiser impersonation.

### 3.9 Primary action
**Continue** → Screen 2 — Location.

### 3.10 Validation
- Event name valid.
- Event type selected and permitted.
- Poster uploaded for publish readiness.
- Event date/start/end valid.
- Category selected.
- Organiser identity authorised.

Preserve all values when validation fails. Save Draft never publishes.

## 4. Screen 2 — Location

**Purpose:** Confirm the physical event venue/place, address, coordinates and timezone. Date and time are captured on Screen 1.

### 4.1 Header
- Back arrow.
- Create Event.
- Save Draft.
- Progress: Step 2 of 6.

### 4.2 Venue Event — Venue Owner
Show only canonical FOMO venues the authenticated Venue Owner is authorised to manage. Preselect when exactly one eligible venue exists; otherwise allow selection from the authorised list. The owner may switch only to another authorised venue.

### 4.3 Venue Event — Event Organiser
Search and select from FOMO's existing venue database. Show venue image, name and full address. Bind the event to the canonical venue record. If the venue is missing, use the established venue request/add-location flow; do not silently create an unverified venue.

### 4.4 Public Event — Event Organiser
Capture the public-facing physical place name and address. Provide address search and manual correction. Device GPS may assist but must never be assumed to be the event venue. Resolve coordinates from the selected/entered address and require the organiser to confirm the map pin. Online-only events are not supported in this version.

### 4.5 Map preview
Show the confirmed venue/place pin and address. Allow map inspection and pin correction where supported. Keep venue name, address and coordinates synchronised. Do not show travel estimates unless supported routing data is available.

### 4.6 Timezone
Resolve the IANA timezone from the confirmed physical location and display a human-readable label, e.g. SAST (UTC+02:00). If the location changes, re-evaluate timezone and explain any effect on the event's local date/time. Store event instants and timezone according to the backend contract.

### 4.7 Primary action
**Continue** → Screen 3 — Event Details.

### 4.8 Validation
- Venue Event: canonical venue selected and confirmed.
- Public Event: place name, address, resolved coordinates and confirmed map pin.
- Valid IANA timezone resolved.
- Account and venue permissions verified server-side.

Preserve all entered information on errors.

## 5. Screen 3 — Event Details

**Purpose:** Capture the experience, atmosphere and important information attendees should know before attending.

### 5.1 Header
- Back arrow.
- Create Event.
- Save Draft.
- Progress: Step 3 of 6.

### 5.2 Age restriction

Selectable options:
- All Ages.
- 18+.
- 21+.
- 25+.

Requirements:
- Single selection.
- Clear selected state.
- Apply relevant country and legal restrictions.

### 5.3 Dress code

Optional selection. Suggested options:
- Any Dress Code.
- Smart Casual.
- Casual.
- Formal.
- All Black.
- Elegant.
- Themed.
- Custom.

Allow organisers to specify a custom dress code.

### 5.4 Music genres

Helper text: "Select up to 3 genres."

Suggested genres:
- House.
- Hip Hop.
- Afrobeats.
- Techno.
- Amapiano.
- R&B.
- Dancehall.
- Commercial.
- Deep House.
- Other.

Requirements:
- Multiple selection.
- Maximum of three.
- Image-backed genre cards where appropriate.
- Expandable genre selection.

### 5.5 Event description

Multi-line text input. Placeholder: "Tell people what to expect..."

Maximum length: 1,000 characters.

The organiser can describe:
- Event atmosphere.
- Entertainment.
- Performers.
- Activities.
- Event programme.
- Special experiences.

### 5.6 Amenities

Optional multi-select chips.

Suggested amenities:
- Bar.
- Food.
- Parking.
- Air Conditioning.
- Wi-Fi.
- VIP Area.
- Dance Floor.
- Outdoor Area.
- Smoking Area.
- Security.
- More.

Amenities describe facilities and services available at the event or venue.

### 5.7 Additional information

Helper text: "Add any extra details (e.g. bring ID, entry policy, etc.)."

Allow organisers to add:
- ID requirements.
- Entry policy.
- Re-entry policy.
- Security information.
- Accessibility information.
- Other important instructions.

### 5.8 Primary action

**Continue** navigates to Screen 4 — Tickets & Pricing.

### 5.9 Validation

- Age restriction must be selected.
- Maximum three music genres.
- Description must respect character limits.
- Optional fields may remain empty.

## 6. Screen 4 — Tickets & Pricing

**Purpose:** Allow organisers to configure event admission, ticket categories, prices and availability.

### 6.1 Header
- Back arrow.
- Create Event.
- Save Draft.
- Progress: Step 4 of 6.

### 6.2 Ticket categories

Display ticket categories as individual dark cards. Each ticket card should show:
- Ticket name.
- Description.
- Price.
- Quantity available.
- Sales period.
- Edit action.
- Enable/disable control.

### 6.3 Default ticket types

**A. Early Bird** — discounted early-access ticket.
- Ticket name.
- Price.
- Available quantity.
- Sales start.
- Sales end.
- Maximum tickets per customer.

**B. General Admission** — standard event entry.
- Ticket price.
- Available quantity.
- Sales period.
- Entry conditions.

**C. VIP** — premium event access.
- Ticket price.
- Available quantity.
- VIP inclusions.
- Entry conditions.
- Sales period.

**D. Table Booking** — reserved table booking.
- Table name.
- Table price.
- Number of available tables.
- Seat capacity.
- Included benefits.
- Booking conditions.

Table bookings must have a capacity model distinct from ordinary admission tickets.

**E. Complimentary** — free event ticket.
- Ticket name.
- Quantity.
- Claim period.
- Eligibility.
- Optional approval or access code.

**F. Custom Ticket** — allow organisers to create their own ticket category.

### 6.4 Add ticket type

Display **+ Add Ticket Type**. Allow organisers to add multiple ticket categories.

### 6.5 Ticket configuration

Each ticket supports:
- Ticket name.
- Description.
- Price.
- Currency.
- Available quantity.
- Sales start date and time.
- Sales end date and time.
- Maximum tickets per customer.
- Ticket transfer permissions.
- Entry conditions.
- Ticket status.

Currency should follow the event market, with ZAR as the default for South African events.

### 6.6 Ticket summary

Display:
- Total ticket inventory.
- Starting ticket price.
- Sales period.

Clearly distinguish admission tickets, table bookings and available seats.

### 6.7 Primary action

**Continue** navigates to Screen 5 — Flash Drop.

### 6.8 Validation

- At least one valid ticket type for ticketed events.
- Explicit free-entry configuration for free events.
- Price cannot be negative.
- Quantity must be valid.
- Sales end must be after sales start.
- Table inventory and capacity must be valid.

## 7. Screen 5 — Flash Drop

**Purpose:** Provide organisers with a dedicated opportunity to create an optional promotional Flash Drop associated with their event.

**Critical requirement:** Flash Drop is a separate screen. It must not be merged into Review & Publish.

### 7.1 Header
- Back arrow.
- Flash Drop.
- Save Draft.
- Progress: Step 5 of 6.

### 7.2 Add Flash Drop toggle

At the top of the screen display **Add Flash Drop** with helper text: "Create a limited-time offer for your audience."

Provide an ON/OFF toggle.

**When OFF**
- Hide or disable Flash Drop creation options.
- Display a short explanation that Flash Drop is optional.
- Allow the organiser to continue.
- Save the OFF state.
- Do not create a Flash Drop.

**When ON**

Reveal the Flash Drop creation options:
1. Create New.
2. Select a Template.
3. Create from Scratch.

### 7.3 Create New

Display a prominent **+ Create New** button. This opens a blank Flash Drop editor.

The organiser can create a promotional offer with:
- Flash Drop title.
- Promotional artwork.
- Description.
- Offer details.
- Price.
- Free-offer option.
- Venue association.
- Event association.
- Offer validity.
- Availability.
- Redemption conditions.

After creating the Flash Drop, return to Screen 5 with the new Flash Drop preview.

### 7.4 Select a Template

Section heading: **Or Select a Template**. Helper text: "Choose from our professionally designed templates."

Display an image-based template gallery.

**Required template categories**
1. Ladies Night.
2. Happy Hour.
3. VIP Table.
4. Beer Special.
5. Cider Special.
6. Free Cocktail.

**Additional templates**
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

The template library must support future expansion.

### 7.5 Template gallery

Use a two-column image-card layout where screen dimensions permit.

Each template card contains:
- Full promotional artwork.
- Template name.
- Category label.
- Selection indicator.

Suggested category filters:
- All Templates.
- Nightlife.
- Drinks.
- VIP.
- Food.
- Offers.

**Template interaction**
1. Organiser selects a template.
2. Template preview opens.
3. Organiser selects Customise Template.
4. Flash Drop editor opens with the template loaded.
5. Organiser edits the content.
6. Organiser saves the Flash Drop.
7. Return to Screen 5.

Templates must remain fully editable.

### 7.6 Create from Scratch

Display a separate **Create from Scratch** action. This opens the Flash Drop editor without a predefined template.

### 7.7 Flash Drop editor

| Field | Description |
|---|---|
| Title | Promotion name |
| Artwork | Promotional image |
| Description | Offer details |
| Price | Promotional price |
| Free Offer | Free promotional option |
| Venue | Associated venue |
| Validity | Start and expiry |
| Quantity | Limited availability |
| Conditions | Redemption rules |

### 7.8 Flash Drop preview

After creation, show:
- Promotional artwork.
- Flash Drop title.
- Offer details.
- Price or free-offer label.
- Venue.
- Validity period.
- Edit action.
- Remove action.

Allow organisers to replace the selected template or customise the existing design.

### 7.9 Flash Drop visual requirements

Flash Drops must follow FOMO's established promotional design:
- Full promotional artwork.
- Promotional badge at top-left.
- Notification bell at top-right where applicable.
- Price instead of time.
- Distance plate at bottom-right when valid location data exists.
- No countdown timers.
- No neon glow.
- No purple outline borders.
- Premium nightlife photography.
- Purple reserved for selected controls and active states.

### 7.10 Primary action

**Continue** navigates to Screen 6 — Review & Publish.

If Flash Drop is ON but no promotion has been configured, require the organiser to complete it or turn Flash Drop OFF before continuing.

## 8. Screen 6 — Review & Publish

**Purpose:** Provide a complete overview of the event and allow organisers to verify all information before publishing.

### 8.1 Header
- Back arrow.
- Review & Publish.
- Save Draft.
- Progress: Step 6 of 6.

All previous steps display completed states.

### 8.2 Event poster preview

Display the event poster prominently. Show:
- Event artwork.
- Event name.
- Event category.
- Venue name.
- Location.
- Starting ticket price where applicable.

Use actual event data.

### 8.3 Date & time summary

Display:
- Event date.
- Start time.
- End time.
- Timezone where relevant.

Provide an edit shortcut.

### 8.4 Venue summary

Display:
- Venue name.
- Full venue address.

Provide an edit shortcut.

### 8.5 Event details summary

Display:
- Age restriction.
- Dress code.
- Music genres.
- Short description.
- Amenities.

Provide an edit shortcut.

### 8.6 Tickets & pricing summary

Display configured and enabled ticket types only:
- Early Bird.
- General Admission.
- VIP.
- Table Booking.
- Complimentary.
- Custom ticket types.

Display prices and availability where useful. Provide an edit shortcut.

### 8.7 Flash Drop summary

If Flash Drop is enabled:
- Display Enabled status.
- Display Flash Drop artwork.
- Display promotion name.
- Display offer description.
- Display promotional price or free-offer status.
- Display validity period.
- Provide an edit shortcut.

If Flash Drop is disabled, display **Flash Drop: Not Added**. The event must still be publishable.

### 8.8 Visibility & notifications

Display a settings card.

**Event visibility**
- Public Event.
- Private Event.

The selected visibility must be clear.

**Notifications**

Allow the organiser to configure whether eligible interested users or audiences should be notified. Respect notification permissions, user preferences and platform delivery restrictions.

### 8.9 Edit shortcuts

Every review section must have an edit shortcut. Organisers must be able to return to:
- Screen 1 — Event Identity.
- Screen 2 — Date & Location.
- Screen 3 — Event Details.
- Screen 4 — Tickets & Pricing.
- Screen 5 — Flash Drop.

Preserve all previously entered information.

### 8.10 Validation before publishing

Verify:
- Event name.
- Event category.
- Organiser.
- Poster/media.
- Confirmed date and time.
- Confirmed venue.
- Event details.
- Ticket configuration.
- Flash Drop configuration if enabled.
- Publishing permissions.

Display errors clearly and provide direct navigation to the relevant section.

### 8.11 Publish Event

Primary button: **Publish Event**.

On selection:
1. Validate all required information.
2. Show a loading state.
3. Prevent duplicate submissions.
4. Submit event data.
5. Publish the event.
6. Publish or schedule the Flash Drop if enabled and valid.
7. Confirm success only after backend confirmation.
8. Navigate to the published event or event management screen.

If publishing fails:
- Preserve all data.
- Display an understandable error.
- Allow retry.
- Prevent duplicate event creation.

### 8.12 Save as Draft

Secondary action: **Save as Draft**. Save the entire event configuration without publishing.

## 9. Flash Drop — Product requirements

### 9.1 Relationship with events

Flash Drops must be supported in two ways:

**A. Event-linked Flash Drop** — an organiser creates a Flash Drop while creating an event.

**B. Standalone Flash Drop** — an organiser creates a Flash Drop independently without first creating an event.

Flash Drops must be independently manageable.

### 9.2 Multiple Flash Drops

The product architecture should support multiple Flash Drops associated with one event.

Examples:
- Ladies Night Special.
- VIP Table Special.
- Free Cocktail Promotion.

The creation wizard attaches at most one Flash Drop. Additional promotions may be managed through Event Management.

### 9.3 Flash Drop statuses

- Draft.
- Scheduled.
- Active.
- Paused.
- Expired.
- Archived.

### 9.4 Flash Drop data structure

Suggested data fields:
- Flash Drop ID.
- Event ID (nullable).
- Organiser ID.
- Venue ID.
- Template ID (nullable).
- Title.
- Description.
- Artwork reference.
- Offer type.
- Price.
- Currency.
- Free-offer flag.
- Quantity available.
- Start date/time.
- End date/time.
- Redemption conditions.
- Status.
- Created timestamp.
- Updated timestamp.

### 9.5 Responsible promotion requirements

For alcoholic promotions such as Beer Special, Cider Special and Free Cocktail:
- Apply applicable local laws.
- Respect minimum legal drinking age.
- Display eligibility and redemption conditions.
- Do not target minors.
- Support responsible marketing requirements.

## 10. Navigation flow

```text
                  CREATE EVENT
                       |
                       v
               1. EVENT IDENTITY
                       |
                       v
              2. DATE & LOCATION
                       |
                       v
                3. EVENT DETAILS
                       |
                       v
              4. TICKETS & PRICING
                       |
                       v
                 5. FLASH DROP
                       |
                +------+------+
                |             |
              OFF             ON
                |             |
                |       CREATE NEW
                |             OR
                |       SELECT TEMPLATE
                |             |
                |       CUSTOMISE
                |             |
                +------+------+
                       |
                       v
             6. REVIEW & PUBLISH
                       |
                +------+------+
                |             |
            SAVE DRAFT     PUBLISH
                |             |
                v             v
             DRAFT         LIVE EVENT
```

## 11. Data persistence & draft management

The creation process must preserve:
- Event identity.
- Event poster.
- Event category.
- Organiser.
- Venue.
- Address and coordinates.
- Date and time.
- Timezone.
- Event details.
- Music genres.
- Amenities.
- Ticket categories.
- Ticket prices.
- Ticket availability.
- Flash Drop ON/OFF state.
- Flash Drop template.
- Flash Drop artwork and content.
- Visibility settings.
- Notification preferences.

**Draft behaviour**
- Save Draft available on all screens.
- Preserve information when navigating backwards.
- Restore saved drafts.
- Restore selected templates.
- Restore ticket configurations.
- Restore Flash Drop state.
- Never publish a draft automatically.

## 12. Accessibility & responsive design

Requirements:
- Accessible labels for every interactive element.
- Screen-reader support.
- Sufficient text contrast.
- Large touch targets.
- Support Dynamic Type.
- Support Android font scaling.
- Localised dates and times.
- Localised currencies.
- Responsive template gallery.
- Support portrait and landscape layouts.
- Prevent content from being obscured by system UI.

Purple must not be the only indicator of a selected or error state.

## 13. Analytics

Suggested analytics events:
- `event_creation_started`
- `event_identity_completed`
- `event_datetime_completed`
- `event_details_completed`
- `ticket_type_added`
- `ticket_type_updated`
- `flash_drop_toggled_on`
- `flash_drop_toggled_off`
- `flash_drop_create_new_selected`
- `flash_drop_template_selected`
- `flash_drop_customised`
- `event_review_opened`
- `event_draft_saved`
- `event_publish_attempted`
- `event_published`
- `event_publish_failed`

Avoid collecting sensitive personal information in analytics.

## 14. Acceptance criteria

The feature is considered ready when:
1. Users can complete all six screens.
2. Progress indicator correctly displays six steps.
3. Back navigation preserves information.
4. Draft saving preserves all configured data.
5. Events support overnight scheduling.
6. Venue and map information remain synchronised.
7. Music genres enforce a maximum of three selections.
8. Ticket categories can be added and edited.
9. Table bookings support separate capacity logic.
10. Flash Drop is a dedicated Screen 5.
11. Flash Drop has an ON/OFF toggle.
12. Flash Drop OFF allows the event to continue without a promotion.
13. Flash Drop ON reveals creation options.
14. Create New opens a blank Flash Drop editor.
15. Select Template opens the template gallery.
16. Required templates include Ladies Night, Happy Hour, VIP Table, Beer Special, Cider Special and Free Cocktail.
17. Templates can be customised.
18. Create from Scratch is supported.
19. An enabled Flash Drop cannot be published incomplete.
20. Review & Publish displays accurate event information.
21. Every review section has an edit shortcut.
22. Events can be published without Flash Drops.
23. Flash Drops are only published or scheduled when enabled and valid.
24. Duplicate event publishing is prevented.
25. Publishing failures do not destroy entered information.
26. The complete experience follows FOMO's premium dark design system.

## 15. Finalised product decisions (v1.1.0)

1. **Multiple Flash Drops during initial creation:** one attached Flash Drop maximum in the six-step wizard. Additional drops are managed through Event Management.
2. **Free events / RSVP:** Free Entry is supported through an explicit Complimentary/Free Entry admission mode. A separate RSVP/reservation workflow is not introduced in this version.
3. **Online events:** not supported in this version. Events require a physical venue/place.
4. **Visibility:** Public/Private is configured on Screen 6 — Review & Publish.
5. **Flash Drop activation:** an event-linked Flash Drop may be drafted with the event but cannot become public before the parent event is successfully published. It may then be Active or Scheduled.
6. **Template management:** templates are centrally managed and versioned in an admin-managed content library.
7. **Flash Drop event association:** one event-linked Flash Drop belongs to one event in this version. Standalone Flash Drops have no event association.
8. **Editing/pausing:** organisers may edit or pause through Event Management, subject to server-authoritative lifecycle rules.
9. **Redemption:** no in-app claim, QR, voucher, redemption-code or reservation flow. Users visit the physical venue to claim.
10. **Tickets plus promotion:** events may have ticket sales and a separate Flash Drop promotion simultaneously.

See [Product Decision Register](create-event/product-decisions.md) and the six implementation-ready screen specifications in [create-event/](create-event/).

## 16. Final product direction

The FOMO Create Event experience must feel like a premium event-publishing tool rather than a generic event submission form.

The six screens provide a structured and intuitive journey:
- **Screen 1:** Establish the event identity.
- **Screen 2:** Establish when and where the event happens.
- **Screen 3:** Describe the experience.
- **Screen 4:** Configure admission and ticket pricing.
- **Screen 5:** Optionally create a Flash Drop using a new design, an existing template or a custom design.
- **Screen 6:** Review everything and publish.

The Flash Drop system is an important promotional capability within FOMO. It must be independently configurable, visually distinct from ordinary event information and flexible enough to support different venue promotions.

**Final architectural requirement: Flash Drop is an optional dedicated fifth screen. Review & Publish is always the sixth and final screen.**\n\nScreen-level interaction, state, validation, role permissions and acceptance details are authoritative in the version-matched documents under `create-event/`.

---

## Implementation and contract coordination

This document defines the product UX and functional requirements. It does not authorise implementation assumptions that conflict with the live database or existing mobile contracts.

Before implementation:
- Reconcile event, organiser, venue, ticket and Flash Drop fields against the live schema and existing API contracts.
- Document any shared database-contract changes and coordinate them with the mobile app specification before implementation.
- Treat the finalised decisions in Section 15 as product requirements; verify all contract dependencies before implementation.
- Keep this version history updated whenever the requirements change. Increment the major version for incompatible product/contract changes, the minor version for backward-compatible feature additions, and the patch version for clarifications or corrections that do not change behaviour.
\n\n## 17. Senior UX/UI design authority (v1.2.0)\n\nThe [Senior UX/UI Design Review and Screen Blueprint](create-event/senior-ux-ui-design-review.md) is the required visual and interaction handoff for the six-screen experience. It defines layout order, hierarchy, component treatment, responsive behaviour, Flash Drop editor controls, error/loading/empty states and design-ready handoff requirements.\n\n### 17.1 Canonical six-step labels and field ownership\n\n| Step | Canonical screen | Field ownership |\n|---|---|---|\n| 1 | Event Basics | Event name, Venue/Public type, poster, event date, start time and end time. |\n| 2 | Location | Venue/place selection or entry, address, map pin confirmation and timezone. |\n| 3 | Event Details | Category, short description, age restriction, dress code, music genres, full description, amenities and additional information. |\n| 4 | Tickets & Pricing | Ticketed or explicit Free Entry mode, ticket categories, pricing and capacity. |\n| 5 | Flash Drop | Optional venue promotion and its editor/template sub-flow. |\n| 6 | Review & Publish | Accurate summary, edit shortcuts, visibility, eligible notification preference and publishing. |\n\nThese labels and field ownership supersede older references in this document to Screen 1 as Event Identity and Screen 2 as Date & Location. Event date/time is not collected on Screen 2. Category and short description are not collected on Screen 1.\n\n### 17.2 Flash Drop content and editor boundary\n\nThe organiser-facing Flash Drop content is image/artwork, title, subtitle, price or explicit Free state, and optional offer-time window. Offer Time means the time range when the offer applies (for example 20:00–22:00); it is not event time, expiry or a countdown. The editor supports adding and selecting text layers, direct drag positioning, approved font family/type and style, colour, size, alignment, layer order where supported, undo/redo and confirmed reset. Provide accessible position-adjustment alternatives to dragging.\n\nDo not reintroduce expiry date, quantity claim, redemption conditions, in-app claim, reservation, voucher, QR or redemption-code flows through older text in Sections 7 or 9. Flash Drops remain physical venue-visit promotions.\n\n### 17.3 Admission and interaction boundaries\n\nScreen 4 begins with Ticketed or explicit Free Entry. Do not add a separate RSVP/reservation workflow. Complimentary/Free Entry is a first-class admission configuration, not a zero-price workaround.\n\nThe Flash Drop editor is a sub-flow within Screen 5 and does not add a seventh top-level wizard step. The wizard attaches at most one Flash Drop.\n\n### 17.4 Conflict precedence\n\nFor visual hierarchy, screen composition, component placement, editor interaction, responsive behaviour and visual states, follow the v1.2.0 Senior UX/UI Design Review. For product behaviour and acceptance requirements, follow the latest screen-level specifications and Product Decision Register. Where legacy prose elsewhere in this v1.1-origin master document conflicts with those authoritative documents, do not implement both; use the canonical rules above and raise any unresolved backend contract issue before implementation.\n

## 15. v1.3.0 reconciliation and authority

The complete owner-provided Create Event brief is accepted as an expanded requirements source. Its useful requirements are incorporated into this master document and the screen-level contracts. Where it conflicts with later explicit product decisions, the later decision controls.

Preserved requirements include poster upload/crop/replace and optional approved poster creation; authenticated organiser identity; configurable category taxonomy; richer ticket categories and conditional advanced ticket settings; template preview and centrally managed templates; detailed review/edit shortcuts; draft recovery; accessibility; analytics; and testable acceptance criteria.

Controlling field ownership: Screen 1 captures event name, event type, poster and event date/start/end time. Screen 2 captures physical location, confirmed coordinates and timezone. Screen 3 captures category, short description and event details. Screen 4 captures Ticketed or explicit Free Entry admission. Screen 5 optionally creates one event-linked Flash Drop. Screen 6 owns visibility, notification preference, review and publication.

Flash Drop consumer-facing content remains image, title, subtitle, price/free state and optional offer-time window. The offer-time window is when the offer applies, not expiry. No in-app claim, quantity claim counter, reservation, voucher, QR or redemption-code workflow is permitted. The initial wizard attaches at most one drop; additional drops are managed later.


## 15. Event Management landing screen and organiser hub (v1.4.0)

Event Management is the organiser's central entry point for creating, monitoring and managing events. It must appear before the six-screen Create Event wizard. Opening Event Management must never automatically start a new event draft or open Screen 1.

### 15.1 Navigation architecture

1. **Event Management** — organiser landing dashboard.
2. **Create New Event** — opens Screen 1 — Event Basics and then the fixed six-step wizard.
3. **Manage Existing Events** — Upcoming, Live and Drafts collections within the landing dashboard.
4. **Event Management Detail** — event-specific information and permitted management actions.

The six wizard steps remain exactly six. The landing dashboard and event detail are outside the wizard and must not be counted as additional creation steps.

### 15.2 Landing screen requirements

- Header title: **My Events**.
- Subtitle: **Manage your events and promotions.**
- Show the authenticated organiser/business avatar and identity at the trailing side. A notification indicator is optional and must connect to a real notification source.
- Show a prominent **Create New Event** card near the top. Its action opens Screen 1 — Event Basics.
- Below the creation card, show **Manage Existing Events** with three mutually exclusive tabs: **Upcoming**, **Live** and **Drafts**.
- Render event cards from the signed-in organiser's authorised event data only. The sample titles and dates in illustrative mocks are not production content.
- Each event card shows portrait poster artwork, event name, venue/place name, event date and an explicit status. Include a clear **Manage** affordance; tapping the card also opens that event's Event Management Detail screen.
- Upcoming events sort by nearest upcoming event date/time (ascending).
- Live events must be visually distinct and surfaced in the Live tab based on server-authoritative event status and schedule rules.
- Drafts sort by last-edited timestamp (most recently edited first) and display a human-readable last-edited value.
- Each tab has its own empty state and contextual action. Upcoming/Live empty states may offer Create New Event; Drafts empty state may explain that unfinished events appear here.
- Provide loading, refresh, network-error/retry and permission-denied states. Never substitute hard-coded examples or fake live status for missing data.
- Drafts are never displayed as published Upcoming or Live events.

### 15.3 Event card actions and status permissions

Selecting an event opens Event Management Detail. The card itself should not expose a crowded row of destructive or secondary actions.

Upcoming event detail may expose, subject to role and backend permission:
- Edit event.
- Edit/manage tickets.
- Manage Flash Drops.
- View attendee-facing event.
- Cancel event.

Live event detail may expose, subject to role and backend permission:
- View live event.
- Manage tickets within permitted live-event rules.
- Manage Flash Drops.
- View activity/analytics when available.
- Edit only fields that the live event contract permits.

Draft detail may expose:
- Continue editing (resume the six-step wizard at the saved step).
- Preview draft, clearly marked as unpublished and organiser-only.
- Delete draft.

Cancellation and draft deletion are distinct operations. Both require a confirmation step that clearly explains the consequence. Cancellation must use the event cancellation lifecycle; it must not delete the event record. Draft deletion must never affect a published event. All permissions and lifecycle transitions must be enforced server-side.

### 15.4 Data and state rules

- Event status is server-authoritative; do not infer Live solely from the device clock or a locally cached date.
- Use the event's confirmed venue/place association and venue-local timezone when displaying schedule information.
- Handle events with missing posters using a neutral branded fallback, not fabricated artwork.
- Handle private events without exposing private details to unauthorised users.
- Refresh status and event data on entry/resume and after a management action, using the existing data contract.
- Use stable event IDs and idempotent actions. Show success only after the server confirms the change.
- Do not invent fields, APIs, database tables or status enums. Inspect the live event contract and map the UX states to supported values; document any contract gap separately.

### 15.5 Acceptance criteria

- Organiser opens Event Management without entering the creation wizard.
- Create New Event opens Screen 1 and starts/resumes the appropriate draft according to the existing draft contract.
- Upcoming, Live and Drafts show only authorised records in the correct collection.
- Sorting follows the rules above.
- Cards show real poster, title, venue/place, date and server-confirmed status.
- Card tap and Manage action open the same event's detail screen.
- Each tab has its own empty, loading and error states.
- Drafts cannot appear as published events.
- Destructive actions require confirmation and use distinct backend operations.
- Role permissions and status-specific action availability are enforced by the server.

