# GLM 5.3 — Full-Stack Application Build Order

**Owner decision (2026-12-10): Build the complete Admin Studio from scratch as one full-stack application. No phases, demo, prototype, staged shell or milestone-based owner handoffs.**

This document supersedes every earlier Phase 1/2/3 handoff, fixture-only build instruction, read-only demo scope, stop-and-request-review instruction and phased delivery sequence in this repository. Do not follow those superseded instructions.

## Required outcome

Build and deliver the actual full-stack Findlyts Admin Studio in this repository. It must be a coherent, usable application—not a demonstration of what might be built later.

The finished product includes:
- Real sign-in, session restoration, protected routes and server-side authorization.
- The complete responsive application shell and user-friendly UI.
- Global geography selection and the ability to add venues anywhere in the world, including places not yet present in Findlyts data.
- All seven venue pack definitions bundled in the application and available immediately after installation, without Supabase seed data or network fetch.
- Venue explorer, discovery, duplicate resolution, multi-pack assignment, enrichment, field-level evidence review, candidate workflow and authorised canonical updates.
- Event explorer, global discovery, manual event creation, source URL extraction, poster/evidence review, location matching, duplicate resolution and authorised event publishing/maintenance.
- Source registry/adapters, Needle 3 text pipeline, Mirage vision pipeline, background jobs, operational monitoring, audit and existing .fmo incremental publishing integration.
- Automated tests, integration tests, security tests, production build and deployment/run instructions.

Do not split these into separately approved product phases. Build the integrated application and keep working until the complete product is delivered.

## Build from the actual repository

1. Inspect the repository and confirm there is no existing application source before choosing a stack.
2. Select and implement a maintainable TypeScript full-stack web stack appropriate to the repository and deployment environment. Do not stop to submit a stack proposal for approval; record the selected versions and rationale in the repository and proceed.
3. Create the application source, server/API layer, typed data access, migrations only when separately approved, worker/queue integration, environment validation, tests and deployment configuration.
4. Use the existing Findlyts Supabase project as the single canonical database. Do not create a second production database or duplicate venue/event system.
5. Use the bundled registry at `docs/venue-packs/installed-pack-registry.json` as the source for the seven built-in packs. Move/copy it into the application's build assets through the normal build process and test clean-install availability.

## Functional completeness, not demo completeness

Every visible control must perform its named operation or explain precisely why the required external integration is unavailable. No inert buttons, fake progress, simulated success, fake metrics, placeholder dashboards or sample records presented as live.

Use real Supabase Auth and verified data access. Implement the full venue and event journeys. Where a provider credential, paid service, permission or owner approval is genuinely required, implement the adapter and configuration UI, report the exact missing dependency, and keep that integration clearly unavailable until configured. This is not permission to replace it with a demo.

Fixtures may exist only in automated tests and story/test tooling, never as the default application experience and never as evidence of production connectivity.

## Production safety is not a reason to build a demo

Keep the security/database gate, but scope it correctly:
- Build all application code, forms, validation, client/server contracts, repository adapters, review UX, queue interfaces, test doubles, migrations as proposed artifacts, and deployment wiring.
- Inspect the live Supabase schema, grants, RLS, functions, triggers, storage, Realtime, workers and Android/.fmo consumers before activating writes.
- Reuse verified existing contracts. Do not guess table names or bypass RLS.
- Do not expose service-role credentials or provider secrets in browser code.
- Do not execute production migrations, alter grants/policies, provision staff, or perform privileged canonical writes/publishing without the required exact owner approval.
- If a secure contract is missing, finish the application path and server adapter, provide the precise migration/API contract and automated tests, and mark only that specific operation as awaiting approval. Do not downgrade the entire app to read-only or stop building unrelated functionality.

The owner has approved building the product and its workflows. That is not blanket approval for destructive schema changes or privileged production operations.

## UX requirements

Follow `docs/ui/admin-studio-ux-design.md`. The product must be approachable to an administrator who is not a database engineer. Make Add Venue and Discover Venues obvious. Keep geography visible. Let pack selection load instantly from the built-in registry. Provide clear review panels, useful empty states, searchable tables, responsive mobile behavior and understandable errors.

## Completion standard

Do not report completion until:
- The application runs from a clean checkout using documented environment variables.
- Login/session and protected routes work against the existing Supabase project.
- All seven pack definitions load offline after installation.
- A user can complete the venue creation, discovery, enrichment and review journeys.
- A user can complete manual event creation, source-based extraction, location matching and review journeys.
- Real connected operations are verified end-to-end; unavailable integrations are named exactly and not disguised.
- RLS/authorization, secrets handling, validation, idempotency, audit and failure recovery are tested.
- Lint, typecheck, unit/integration/security tests and production build pass.
- Desktop and mobile screenshots show the actual running application, not a mockup.
- The final report lists changed files, commit SHA, run/deploy commands, test results, connected integrations and the exact owner approvals still required.

**Do not stop after a demo, shell, scaffold, mock dashboard, phase or specification update. Build the full-stack application.**
