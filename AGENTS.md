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
