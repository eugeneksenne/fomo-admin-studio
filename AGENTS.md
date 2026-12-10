# Agent Instructions — Findlyts Admin Studio

## Source of truth and priority
1. Read `docs/PRODUCT-BUILD-SPEC.md` and `docs/ui/admin-studio-ux-design.md` first. These are the current owner-approved implementation and UX authorities.
2. Read supporting domain docs only for the module being implemented.
3. If older docs conflict with the primary build spec, follow the primary build spec and report the conflict. Do not keep expanding the documentation set instead of building software.

## Product outcome
Build a real, full-stack global venue and event operations application in this repository. The two primary workflows are:
- Global venue discovery, enrichment, pack-specific review, deduplication and publishing.
- Global event discovery, manual/source-based creation, evidence review, location matching, duplicate detection and publishing.

South Africa is the first market; global geography and source coverage must be configurable. This is not a generic admin dashboard. Do not prioritise secondary modules ahead of the venue and event workflows.

## Implementation rules
- Inspect the actual repository, runtime, deployment and existing Supabase integration before choosing or changing frameworks.
- If the repo is still documentation-only, scaffold the application and commit working source. Do not deliver another proposal as the end result.
- Reuse the existing Findlyts Supabase project as the single canonical backend. Do not create a second production database or duplicate canonical venue/event entities.
- Reuse existing schema and server contracts where verified. Never guess table names, columns, enums or relationships.
- Build forms, client validation, geographic scoping, previews, evidence comparison, review queues, jobs and responsive UI even when a production write contract is not yet approved.
- Label each operation accurately: Connected, Preview, Awaiting backend contract or Blocked. Never claim a draft saved, a job ran or an event published unless the authoritative backend confirms it.
- Keep provider credentials and elevated keys server-side. Never expose service-role keys, bot tokens, passwords, private channel IDs or secrets in browser bundles, source control, logs or source maps.
- Every privileged operation must validate identity, capability, geographic/resource scope and input server-side; apply database enforcement and audit.
- AI output is untrusted. Needle 3 handles text/reasoning; Mirage handles vision. Neither directly changes canonical data or publishes.
- No OSM/Overpass for venue discovery. Respect source terms, permissions, rate limits and access controls.
- Preserve canonical venue IDs, existing event relationships and the existing .fmo/mobile sync contract. Preserve protected .mwm assets.
- No production migrations, table creation, grants, RLS/policy/function/trigger changes, staff provisioning or privileged writes without an exact reviewed plan and explicit owner approval.

## Database and security gate — scoped correctly
Before connecting a privileged production write, inspect current live schema, migrations, constraints, RLS, grants, functions, triggers, storage, Realtime, workers and Android/.fmo consumers. Prepare a field-level compatibility map, migration/rollback plan and tests for any required change. Reuse verified safe contracts first.

This gate does **not** block:
- App scaffold and design system.
- Authentication UI and safe session handling.
- Read-only queries already verified under RLS.
- Form design, local validation, geographic selectors, candidate previews and duplicate review.
- Field-level evidence/review UI.
- Job monitoring against verified read contracts.
- Unit/component tests and mock/fixture previews clearly labelled as such.

If a write contract is missing, implement the full user journey in Preview state and document the exact backend operation needed. Do not bypass RLS to make it appear connected.

## Stack and platform
- This is a standalone web Admin Studio; Android remains native Kotlin/Jetpack Compose in the separate mobile repository.
- Do not introduce React Native, Expo or SwiftUI.
- Use the existing repository's stack if present. If absent, inspect hosting/deployment constraints and choose a maintainable TypeScript web stack; record the choice and proceed.
- Use typed data access, shared error handling, accessible components and responsive layouts.
- No dead controls, fake metrics, fake progress or sample data presented as live.

## Delivery requirements
- Implement the actual source code in this repo.
- Prioritise Venue Explorer, Discover Venues, Enrichment Workbench, Field Review, Event Explorer, Create Event, Event Review & Publish, Geography, Sources and Jobs.
- Run lint, typecheck, tests and production build.
- Provide desktop/mobile screenshots and a short manual test path.
- Report changed files, commit SHA, commands/results and a module matrix: Connected / Preview / Awaiting backend contract / Blocked.
- Do not stop after writing another specification.


## Global venue creation and pre-installed packs — owner requirement
- An authorised administrator must be able to add a venue anywhere globally without first finding it in the database or choosing a pre-populated city. Support country selection, country-configured geography, address search, world-map pin/coordinates, unresolved geography and duplicate review.
- Bundle the seven complete venue pack specifications (Nightlife, Food, Prep, Travel, Wellness, Attractions, Utilities) in the application. They must be usable immediately after a clean install and must not require Supabase seeding, network fetches, uploads or admin configuration.
- Drive Add Venue, Discover Venues, Enrichment, Review and coverage UI from one versioned installed pack registry with stable category IDs, validation and localisation extension points.
- Multi-pack venue candidates share one canonical identity and have independent proposed memberships.
- Preserve the distinction between a local preview, a persisted staging candidate and an authorised canonical venue write. Never fake persistence to make the flow look complete.
- Add automated clean-install tests proving all seven pack schemas load without backend connectivity.

## Owner's overriding build decision — full-stack from scratch, no demo or phases
The owner explicitly rejects phased delivery, demos, prototypes, mock dashboards, fixture-only shells and staged read-only products. Build the complete integrated full-stack Admin Studio in one continuous implementation effort. Do not stop at a scaffold or request approval between phases. This overrides any contradictory sequencing in older documents.

Deliver real authentication, server/API, typed Supabase integration, global geography, Add Venue anywhere, bundled seven-pack registry, complete venue and event workflows, sources, AI adapters, workers/jobs, review, audit, publishing integrations, tests and deployment. Do not fabricate live data or simulate success. Fixtures are test-only.

The database/security gate still applies to production mutations. Inspect and use verified contracts; never bypass RLS, expose service-role credentials, guess schema or run unapproved migrations/privileged writes. A missing approval gates only the affected operation; it does not justify a demo-only app or block the rest of the full-stack build.
