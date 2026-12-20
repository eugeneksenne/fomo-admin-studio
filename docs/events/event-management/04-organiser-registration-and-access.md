---
title: "Event Organiser Registration, Profile and Access"
version: "1.0.0"
status: "Product specification"
platforms:
  - Android
  - iOS
created: "2026-12-20"
last_updated: "2026-12-20"
---

# Event Organiser Registration, Profile and Access

## 1. Purpose and boundaries

Define how a FOMO account becomes an Event Organiser, how the organiser profile is created and maintained, and how access to Event Management is granted and revoked.

This is an onboarding and account-capability flow. It is not the event-creation wizard, venue-owner claim workflow, venue partnership workflow or Admin Studio staff onboarding.

**Non-negotiable boundary:** the existing six-step Create Event wizard is complete and remains unchanged. This specification only governs the organiser's eligibility and access before the organiser opens that existing wizard.

## 2. Role and identity principles

- A person signs in using the existing FOMO authentication system. Organiser registration must not create a second login identity or separate password system.
- An authenticated account may create an Event Organiser profile.
- The organiser profile is a business/product profile linked to the authenticated account; it is not a replacement for the person's FOMO user profile.
- A user may be an individual organiser, represent an organisation, or act as an authorised representative. The selected profile type must be explicit.
- Registration does not grant venue ownership, venue-owner permissions, Admin Studio access or unrestricted publishing rights.
- One account may hold more than one explicitly authorised role where the existing role model supports it. Role switching must be clear; never silently elevate a role.
- Organiser profile completion, identity/contact verification, any required compliance review, event-create permission and event-publish permission are separate states.

## 3. Entry and eligibility

Entry points:
- Creator Studio → Event Organiser.
- Event Management destination when the authenticated account has not yet registered as an organiser.

If the user is not signed in, route through existing FOMO authentication and return to the intended organiser-registration step after successful sign-in.

Before opening registration, explain briefly that an organiser profile is required to create and manage events. Do not imply that registration guarantees publication or venue access.

## 4. Registration flow and screen requirements

### 4.1 Organiser type

Ask the user to choose:
- **Individual organiser** — the user organises events in their own capacity.
- **Organisation** — the profile represents a company, NPO, club, institution or other organisation.
- **Authorised representative** — the user manages events on behalf of an organisation or another event owner.

The choice determines which profile fields are required. It must not silently change later; profile type changes require an explicit edit and any affected verification must be re-evaluated.

### 4.2 Organiser profile details

Collect only information required to identify and contact the organiser.

Common required fields:
- Public organiser/display name.
- Organiser type.
- Primary contact person's full name.
- Contact email and/or phone according to the existing account/contact-verification policy.
- Country and operating region/locality.
- Short organiser description or bio, if required for the public organiser profile.

Organisation-specific fields, where applicable:
- Registered or trading organisation name.
- Organisation type/category.
- Public-facing organisation name if different.
- Registration number only where the applicable verification policy requires it; do not make it universally mandatory without a documented legal/product reason.
- Public website, if available.

Authorised-representative fields:
- Organisation/person represented.
- Representative's role/title.
- Basis of authority declaration.
- Supporting authority evidence only when required by risk or policy.

Do not collect identity numbers, residential addresses, bank details or unrelated personal information as generic registration fields. Any regulated verification must be a separate, justified, access-controlled process.

### 4.3 Public profile and social links

Allow optional public profile information:
- Profile image/logo.
- Website.
- Instagram, Facebook, TikTok, YouTube and other supported social links.
- Public contact channel(s).
- Description.

Validate URLs and normalise supported social links. Links are user-supplied profile data until independently verified. Do not display a verified badge solely because a user entered a URL.

For OAuth-based linking, use approved provider authorisation. Never ask for or store social account passwords.

### 4.4 Review and confirmation

Before submission, show a readable summary of:
- Organiser type and display name.
- Contact details and their verification state.
- Organisation/representative information where applicable.
- Public links and profile media.
- Declarations and any required evidence.

Require the user to confirm the profile information is accurate and that they are authorised to act in the selected capacity.

Submission must be idempotent. Repeated taps or network retries must not create duplicate organiser profiles.

## 5. Registration states and access gates

Keep these concepts distinct:
1. **Profile state:** not started, draft, submitted, active, needs information, suspended or closed.
2. **Contact verification:** unverified, pending, verified or failed/expired according to existing auth policy.
3. **Compliance/authority review:** not required, pending, approved, more information requested, rejected or expired where such review is required.
4. **Capabilities:** can access Event Management, can create drafts, can publish, can request venue partnerships, and any other explicit permission.

Do not implement one boolean such as is_organiser or is_verified as a substitute for these independent controls.

Recommended access behaviour:
- An authenticated user with no organiser profile sees the registration entry point.
- A saved draft can be resumed by its owner but does not grant organiser management capabilities.
- A submitted profile shows its actual review state and next action.
- An active organiser profile can access Event Management according to granted capabilities.
- Create New Event is shown/enabled only when the account has the relevant create permission.
- Publish is permitted only after the backend confirms all event-level requirements and organiser permissions.
- If the product policy permits low-risk individual organisers to publish without manual review, encode that as an explicit policy decision and server-side rule; do not infer it from profile completion.
- Suspended/closed profiles cannot perform protected organiser actions. Preserve safe read-only access to the status/help route where policy allows.

The profile being active does not guarantee a particular event will pass event-level validation or moderation.

## 6. Post-registration destination and navigation

After successful submission:
- Show a confirmation with the organiser profile name and truthful profile state.
- If active, open the Event Management landing screen.
- If pending review or further information is required, open the organiser status page with the next action; do not show a false success/active state.
- The Event Management landing screen is the organiser's central destination. It must not automatically open Create Event.
- Create New Event opens the existing Screen 1 — Event Basics only after the existing create permission check.

Event Management must support:
- My Events.
- Event-specific operational workspaces.
- Secondary aggregate Ticket Sales destination.
- Venue Connections destination for the separate partnership workflow.

## 7. Login and returning organiser

- Organisers use the normal FOMO sign-in flow.
- After sign-in, resolve the account's current organiser profile and permissions from the backend.
- If exactly one active organiser profile exists, open its Event Management landing screen when the user selects Creator Studio/Event Organiser.
- If multiple profiles are supported, show a clear profile/workspace switcher and never mix their events or permissions.
- If no active profile exists, show registration or the existing profile status.
- Expired sessions require re-authentication through the existing auth system.
- Profile access revocation must take effect server-side and invalidate or refresh relevant cached permissions.

## 8. Edit organiser profile

Provide an Edit Profile destination from the organiser workspace/account menu.

Editable fields:
- Display name, description, image/logo.
- Public website and social links.
- Public contact details.
- Operating region.
- Organisation details where policy permits.

Sensitive identity/authority fields and verified contact changes may require re-verification or review. Preserve previous values and audit important changes where needed.

Changing a public profile must not change ownership of existing events, venue claims, venue partnerships or ticket orders.

## 9. Security, privacy and abuse controls

- Use existing FOMO authentication; do not store a separate organiser password.
- Enforce all profile ownership, role and capability checks server-side.
- Do not trust client-supplied role, profile state, approval state or capability flags.
- Use verified contact channels for sensitive notifications.
- Restrict private evidence and reviewer notes to authorised reviewers.
- Do not expose private contact details in public organiser profile responses.
- Rate-limit registration, verification and profile mutation endpoints.
- Protect uploads with private processing, type/size validation and the platform's media security policy.
- Record consequential profile state, review and permission changes in an auditable history.
- Never grant Admin Studio permissions through organiser registration.

## 10. Backend and implementation contract

This document specifies behaviour, not a database migration or claim that an API already exists.

Before implementation:
1. Inspect the live Supabase auth model, user/profile tables, role/membership entities, RLS policies, functions and existing Creator Studio registration flows.
2. Reuse existing account/profile structures where they correctly satisfy this contract.
3. Map organiser profile, profile state, verification/review and capabilities as distinct concepts.
4. Confirm event ownership and organiser access relationships for events created by individuals, organisations and representatives.
5. Confirm how multiple organisers or authorised team members may access the same organiser workspace.
6. Test RLS and server-side checks against owner, another user, suspended organiser, reviewer and unauthorised account.
7. Do not invent schema names, enum values, endpoints or verification rules from this UX document.

## 11. Required states and error handling

- Existing profile found: open the existing profile; do not create a duplicate.
- Network failure: preserve entered values and allow safe retry.
- Invalid/duplicate public URL: identify the affected field and allow correction.
- Contact verification unavailable: show pending/unavailable truthfully; do not mark verified.
- Evidence upload failure: retain the draft and identify failed attachments.
- Submission retry: return the same profile/submission result using idempotency.
- Profile needs information: show exact required correction and secure upload route.
- Profile suspended: explain the permitted next step without exposing internal risk signals.
- Permission revoked: stop protected actions and refresh the workspace state.

## 12. Acceptance criteria

1. Registration requires an authenticated FOMO account and uses the existing authentication system.
2. The user explicitly selects Individual, Organisation or Authorised Representative.
3. The profile collects the relevant personal/organisation details, contact information and optional public social links.
4. Optional social links are not labelled verified without an independent verification signal.
5. Profile submission is idempotent and does not create duplicate organiser profiles.
6. Registration, contact verification, compliance review and capabilities remain distinct.
7. Registration does not grant venue ownership, Admin Studio access or unconditional publishing rights.
8. Active organisers can access the Event Management landing screen.
9. Create New Event opens the existing six-step wizard only after the server confirms create permission.
10. The existing six-step wizard's screens, fields, order and behaviour are not changed by this specification.
11. Organisers can sign in using normal FOMO authentication and return to the correct workspace.
12. Organiser profile edits do not transfer event ownership or venue permissions.
13. Suspended/revoked access is enforced server-side.
14. Public and private profile fields are correctly separated.
15. All loading, empty, validation, pending, failure and recovery states are specified and tested.
16. Implementation status is evidenced against live schema, RLS, API/function and end-to-end tests; a mock UI is not proof of completion.
