# Creator Studio Oversight and Venue Claims

Creator Studio is a FOMO product surface; Admin Studio is internal governance. Creator Studio roles never imply platform-staff access.

## Venue-owner flow
Welcome → Search → Select or Add → Verification Review → Creator Studio. Venue-owner navigation: Home, Events, Venues, Flash Drops, More. Search selects a venue pack first; selected pack is shown in header. Creator Studio search shares the dark premium design but pack is preselected and all-pack chips are hidden.

Venue-owner claims may be completed remotely through separate ownership verification. They are not subject to Community Map's proximity rule.

## Admin duties
Review claims; verify authority using approved evidence; record decision/history; resolve competing claims; suspend/revoke privileges only under policy with reason/audit. Claim state is separate from canonical venue verification. A public business can be verified while unclaimed. Staff may publish independently verified events at unclaimed venues; this does not imply ownership, endorsement or partnership.

## Creator distinctions
DJ option is for tours/events, not mixes. DJ/music artist login may link social accounts using secure OAuth/approved flows; never collect social passwords.

## Flash Drops
Not claimable in-app; users must go to the venue to claim. Preserve this rule; do not invent remote redemption.

## Full venue-owner claim contract

The end-to-end screen flow, claim states, contact masking, three-attempt / 12-hour cooldown, OTP security, ownership evidence, competing claims, scoped owner permissions, reviewer governance, backend/RLS requirements and acceptance criteria are specified in [Venue Owner Claim — End-to-End Product and Implementation Specification](venue-owner-claim-workflow.md).

That document is the detailed implementation contract for the venue-owner claim path. The summary above remains the high-level Creator Studio entry/navigation rule. Do not mark the flow implemented until its acceptance criteria are verified against the live application and backend.
