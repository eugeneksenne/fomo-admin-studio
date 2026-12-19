---
title: "Create Event — Screen 1: Event Basics"
version: "1.3.0"
last_updated: "2026-12-19"
---

# Screen 1 — Event Basics

**Step:** 1 of 6  
**Screen title:** Create Event  
**Purpose:** Capture the minimum identity and schedule information needed to begin an event draft.

## 1. Screen layout (top to bottom)

1. Shared wizard header and six-step progress.
2. Event Name.
3. Event Type selector.
4. Event Poster / Photo.
5. Event Date.
6. Start Time and End Time.
7. Optional short summary (if retained in this step; otherwise Screen 3).
8. Sticky Continue action.

Do not place venue selection on this screen. Location is Screen 2.

## 2. Event Name

- Required single-line text field.
- Placeholder: "Enter event name".
- Trim leading/trailing whitespace.
- Enforce a documented maximum length from the event contract.
- Show live character count near the limit.
- Reject whitespace-only names.
- Preserve typed content when leaving and returning.

## 3. Event Type

Display two clear selectable options:
- **Venue Event**
- **Public Event**

Role rules:
- Venue Owner sees Venue Event only. Do not show Public Event as a disabled choice.
- Event Organiser sees both choices.
- The selected type is required and must be visually and accessibly identifiable.
- Changing type after entering Screen 2 must trigger a confirmation if it would discard or reinterpret location data.

## 4. Event poster / photo

- Prominent portrait upload area; recommended 2:3 ratio.
- Actions: Add Photo/Poster, Create Poster (only if the existing approved poster-creation tool is available), Replace, Remove.
- Show a real preview after successful upload.
- Crop with a non-destructive derivative; preserve the original.
- Show upload progress, retry and understandable error states.
- Do not fabricate an uploaded image or mark upload complete before storage confirms.
- Poster is required for publishing unless an explicit product policy later permits a no-poster event; a missing poster is a blocking publish validation error in this version.

## 5. Event date and time

Required:
- Event date.
- Start time.
- End time.

Behaviour:
- Native date and time pickers.
- End-time selection supports next-day rollover; explicitly display the end date when overnight.
- Multi-day events are supported by selecting an end date when it differs from the start date.
- Do not assume an end time earlier than start means invalid; offer "Ends next day" and make the resulting date visible.
- The selected location on Screen 2 determines the event timezone. Until then, display a clear "Timezone confirmed on Location step" helper; do not silently use device timezone as the event timezone.
- Store local date/time inputs together with the resolved IANA timezone once location is selected.

## 6. Validation

Continue is enabled only when:
- Event name is valid.
- Event type is selected and permitted for the account.
- Poster upload has completed (or, if poster is optional in draft state, user may continue but cannot publish).
- Event date, start and end are valid.

If validation fails, anchor the error to the field, announce it to screen readers and preserve every value.

## 7. Navigation

- Continue → Screen 2: Location.
- Back → exit confirmation only if this is a new unsaved draft; otherwise return to the previous host screen.
- Save Draft → persist current state without publishing.
- Re-entry restores this screen exactly.

## 8. Acceptance checks

- Venue Owner cannot create Public Event.
- Event Organiser can select Venue Event or Public Event.
- Name, event type, poster and date/time are captured on Screen 1.
- Overnight end date is explicit and correct.
- No location is accidentally inferred from device GPS on this screen.
- Continue and Save Draft never publish the event.

## Reconciled requirements

- Keep this screen intentionally lean: event name, permitted event type, poster/photo, event date, start time and end time.
- Show the authenticated organiser identity as read-only context where it helps establish who is publishing. Do not offer arbitrary personal/business profile switching.
- Poster actions: Add, preview, Replace and Remove; non-destructive crop; actual upload progress and retry. Create Poster appears only when the approved poster tool is available.
- Category and short description are intentionally owned by Screen 3, not this screen.
- Date/time values are local to the event location once Screen 2 resolves the IANA timezone. Preserve the selected local date/time and require reconfirmation only when a location change changes its interpretation.
