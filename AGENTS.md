# Agent Instructions

Read README, master spec, system boundaries, Structure Gate and the relevant feature specs before implementation.

## Hard rules
- This is a separate web Admin Studio, not the mobile app or Creator Studio.
- Mobile remains native Kotlin/Jetpack Compose. Do not introduce React Native, Expo or SwiftUI.
- Inspect the existing FOMO Supabase project and mobile contracts before proposing migrations.
- Never create duplicate canonical venue/event/user records if the backend already owns them.
- No production migrations without explicit approval, reviewed SQL, staging validation and rollback plan.
- Never expose service-role keys, bot tokens, passwords or private channel IDs to browser/source control/logs.
- Every privileged operation needs server-side capability checks, database enforcement and audit.
- Never use OSM/Overpass for venue discovery.
- Never modify protected .mwm map assets without explicit approval. .fmo is the app data layer; preserve the existing sync contract.
- Needle 3 is LLM/text reasoning/enrichment. Mirage is vision understanding (image analysis, object detection, segmentation, structured extraction; stated model size 22 MB). Verify artifacts, runtime and licences.
- AI output is untrusted; no direct model-to-production publishing.
- Do not fabricate venue/event facts, official posters, ticket URLs, prices or provider capabilities.
- Webtickets referral/API/affiliate/checkout support is not confirmed.
- Platform staff permissions are separate from Creator Studio roles.
- Do not silently change mobile-facing contracts.
- No dead controls, fake live metrics or unverified integration claims.

Specification-first workflow: complete Structure Gate, backend inventory, ERD, capability matrix, API contracts, security plan and implementation proposal; obtain owner approval before full implementation. Record assumptions and unresolved decisions instead of guessing.

## Mandatory Database Structure Gate

Before implementing any venue data explorer, venue CRUD, pack membership write, enrichment write, geography editing or publishing:
- Read docs/database/README.md and every linked database specification.
- Re-inspect the live Supabase schema; the checked-in inventory is a dated snapshot only.
- Trace all relevant migrations, triggers, functions/RPCs, views, constraints, indexes, grants, RLS policies, Realtime publication and storage policies.
- Trace Android, Creator Studio, business/claim, worker and .fmo package consumers before changing a field or relationship.
- Produce a field-level compatibility map, ERD/logical relationship map, proposed migration, rollback plan, and test matrix.
- Do not implement until the database gate is DESIGN READY and the owner approves the exact migration/implementation plan.
- Existing public.venues UUIDs are canonical and must be preserved. Do not invent a venue_pack_memberships table as if it already exists; inspect current pack guard and package contracts first.
- No service-role key in browser code. Privileged actions require server-side capabilities, database enforcement and audit.
