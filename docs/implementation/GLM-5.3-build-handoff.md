# GLM 5.3 Build Handoff — FOMO Admin Studio

Status: owner-directed Phase 1 build authorization. Read this document together with the repository specifications. It does not authorize production database changes.

## 1. Build priority and owner role

FOMO Admin Studio is the first build priority. Prioritize the Admin Studio application before expanding other FOMO product modules.

The owner-designated initial platform role is **Super User**. Treat Super User as the highest platform-owner authorization tier (the previous specification label "Super Admin" should be normalized to "Super User" in Admin Studio UI and role documentation). This is not a Creator Studio role and must never be inferred from a consumer profile flag, email domain, venue ownership or client metadata.

The first owner account must be provisioned only through a controlled, server-side bootstrap tied to the owner's verified Supabase Auth user UUID. Do not guess the owner's email or UUID, hardcode identity in browser code, expose a bootstrap secret, create public self-registration, or grant the role based on a client-supplied claim. If the verified Auth UUID is not yet available, build the provisioning mechanism and leave the account assignment pending; do not grant it to an arbitrary account.

Super User authority:
- Global platform scope across all countries, administrative regions, municipalities, localities, sub-localities, packs and Admin Studio modules.
- Full platform operations and staff/security governance, including the ability to grant/revoke other roles and manage critical settings.
- Strong authentication (MFA/passkey policy to be finalized before production activation), explicit re-authentication for high-risk actions, immutable audit of sensitive reads and all privileged actions.
- No ability to bypass authentication, audit, database authorization, safety checks or migration approval.
- No self-approval for high-risk changes where separation-of-duties is required. Super User grants/changes and critical security changes require a second distinct approver or a documented emergency procedure with immutable audit and retrospective review.
- Maintain at least two independently controlled owner-level recovery accounts before production reliance; do not weaken the initial single-owner bootstrap to achieve this.

Use **Super User** consistently in UI labels, documentation and role-template identifiers. If an internal stable identifier is needed, use a documented identifier such as `super_user`; do not silently retain conflicting user-facing "Super Admin" labels.

## 2. Mandatory reading order

Before implementation:
1. `AGENTS.md`
2. `README.md`
3. `docs/00-master-specification.md`
4. `docs/product/module-map.md`
5. `docs/implementation/structure-gate.md`
6. `docs/database/README.md` and every linked database specification
7. `docs/database/live-supabase-inventory.md` (dated read-only snapshot, not a substitute for live inspection)
8. `docs/database/venue-domain-data-model.md` and `docs/database/security-and-migration-gate.md`
9. `docs/security/admin-studio-access-control.md`
10. Relevant architecture, backend, UI, geography, venues, venue-packs, events, AI, sync, ticketing and operations specifications.

Follow links from those documents where they are authoritative. Resolve conflicting requirements by documenting the conflict and asking the owner; do not silently choose.

## 3. Architecture constraints

- This is a standalone responsive web Admin Studio in its own repository. It is not the Android app, Creator Studio or a second system of record.
- Existing FOMO Supabase project is the intended shared backend. Do not create a second database.
- Next.js + TypeScript is a proposed baseline, not permission to assume versions, hosting or deployment. Inspect repository state and available deployment configuration first; propose the exact stack and versions before scaffolding.
- Browser code may contain only public configuration and user-scoped session credentials. Service-role/secret keys, bot tokens and privileged credentials remain server-only and must never appear in bundles, source maps, logs or client storage.
- Supabase Auth authenticates; a separate protected platform-staff membership and RBAC model authorizes Admin Studio.
- Creator Studio, venue-owner, promoter, DJ, artist, scanner and venue/event staff roles never confer Admin Studio access.
- Every privileged server action checks verified identity, active staff membership, capability, geographic/resource scope, approval rules and current revocation state. Database boundaries enforce authorization too.
- Use the existing canonical venue/event identities and preserve UUIDs. Never create duplicate canonical records or invent physical tables.
- No OSM/Overpass venue discovery. Do not modify protected .mwm assets. Preserve existing .fmo incremental update contract.
- Needle 3 and Mirage provide proposals/evidence only. No AI-to-production direct writes or auto-publishing.
- No fabricated metrics, sources, event facts, official posters, ticket links or provider capabilities.

## 4. Phase 1 — authorized first build

Build only the Admin Studio foundation:
- Inspect repository state, package manager, existing code, deployment configuration and current tests.
- Produce a concise implementation plan and architecture decision record before changing application code.
- Establish the app scaffold only after stack/version proposal is recorded.
- Implement premium dark Admin Studio design tokens, typography, spacing, accessible contrast, responsive shell and navigation.
- Implement reusable layout, page header, breadcrumbs, data table, filters, status indicators, empty/error/loading states, confirmation patterns and accessible form controls.
- Implement sign-in and session UI plus a typed authentication adapter. Do not claim production staff authorization is complete until protected membership/RBAC is verified.
- Implement a dashboard shell. Any fixture metrics must be visibly labelled DEMO / SAMPLE and must never masquerade as live production data.
- Create route shells for the modules in the module map. Unbuilt modules must be clearly marked as disabled/internal preview, not presented as completed functionality or fake "coming soon" product promises.
- Implement a safe development fixture mode, clearly separated from production configuration.
- Add lint, type-check, unit/component tests and production build verification.

Phase 1 must not implement privileged production workflows. Do not build fake backend writes or UI controls that imply an operation succeeded when it is not connected.

## 5. Phase 2 — Staff & Security interface (fixture-only until RBAC is approved)

Build staff directory, invitation, role-template, capability, geographic/resource scope, expiry, second-approver, access-review, suspension/revocation and audit interfaces against typed fixtures first.

Use **Super User** as the owner-level role label. Enforce that role grants cannot be self-assigned or self-approved. Do not connect real role grants until the platform-staff schema, authorization API, RLS/grants and bootstrap process have passed review and owner approval.

## 6. Phase 3 — verified read-only operations

Only after the relevant read contracts and data exposure have been verified:
- Dashboard metrics from actual queries with explicit "as of" timestamps.
- Geography browser with country-specific administrative hierarchy, municipalities and verified locality/sub-locality descendants.
- Read-only venue, pack and event explorers.
- Discovery job/source monitoring.
- AI evidence and review queues in read-only/proposal mode.

Geographic selection must use canonical verified geography IDs. Municipality-wide results must group by descendant locality. Ambiguous/unmapped geography must not silently broaden a query.

## 7. Database Structure Gate — remains BLOCKED

The existing live Supabase inventory is a dated, read-only snapshot. Before any venue explorer beyond approved read-only contracts, venue CRUD, pack membership changes, enrichment publishing, geography editing, event publishing or staff authorization writes, complete the gate:
- Re-inspect live schema and migration history.
- Inspect all relevant tables, columns, constraints, indexes and foreign keys.
- Trace every relevant trigger, function/RPC, owner, SECURITY DEFINER/INVOKER mode, search_path, EXECUTE grant and caller.
- Inspect every relevant RLS policy and table/schema grant independently.
- Inspect views/materialized views and RLS-bypass behavior.
- Inspect Realtime publication, Storage buckets/policies and server/worker access paths.
- Trace Android, Creator Studio, claims/business, events, discovery workers and .fmo package generation/consumption.
- Determine the actual pack-membership storage and all readers/writers. Do not assume or create `venue_pack_memberships` until this is proven necessary and approved.
- Do not repurpose `public.staff` or `profiles.is_staff` without a complete compatibility/security analysis.
- Produce ERD, field-level compatibility map, authorization matrix, API contracts, proposed additive migration, backfill plan, rollback/forward-fix plan and verification matrix.
- Remediate profile self-promotion and unsafe global-staff authorization paths before production Admin Studio activation.
- Obtain explicit owner approval for the exact migration and implementation plan before applying any production change.

Until the gate is DESIGN READY and the owner approves the exact plan, no migrations, table creation, RLS/grant/function/trigger changes, privileged writes, canonical venue/geography/pack edits, enrichment publishing, event publishing, .fmo release writes or real staff grants.

## 8. Super User bootstrap security

- Identify the owner by verified Supabase Auth stable UUID, not display name or email-domain inference.
- Provision through a one-time server-only administrative process with tightly controlled access and audit.
- Make bootstrap idempotent and disable/remove the bootstrap path after successful provisioning.
- Never expose bootstrap credentials or service-role keys to the browser.
- Require MFA/passkey and fresh authentication for high-risk actions before production enablement.
- Audit bootstrap actor, target UUID, role, global scope, timestamp, approval/emergency basis and outcome without recording secrets.
- Test ordinary user, Creator Studio staff/owner, unassigned authenticated user, Super User, revoked/expired staff, forged client claims and cross-scope attempts.
- If schema/RLS does not yet safely support this, keep the account unprovisioned and report the blocker.

## 9. Phase acceptance and reporting

At the end of Phase 1, provide:
- Changed-file list and architecture decisions.
- Screenshots or equivalent visual review of desktop and mobile layouts.
- Exact lint, type-check, test and build commands with results.
- Clear separation of live integrations, fixtures and disabled features.
- Security review confirming no privileged secret in browser artifacts.
- Open assumptions, blockers and decisions needed from the owner.

Do not advance to Phase 2 or Phase 3 automatically. Stop after Phase 1 and request owner review. Do not silently modify product specifications or skip a gate to make a build appear complete.


## 10. Owner direction update — full application testing (2026-12-10)

The owner has now directed GLM 5.3 to build the actual working Admin Studio application so the complete product can be tested using the existing working Supabase login and safe read access.

Follow [the Full Application UI Build Brief](../ui/admin-studio-application-build.md) as the immediate implementation task. It defines the full route/module experience, visual direction, read-only integration boundaries, responsive behavior and acceptance tests.

This update supersedes the earlier narrow Phase 1-only shell sequencing for UI delivery. It does **not** waive the Database Structure Gate or authorize production writes, schema changes, privileged RBAC activation, migrations, staff grants, publishing or other high-risk operations. Use real data only through verified read contracts and current RLS. Where a module lacks a verified read contract, provide a clearly labelled preview/unavailable state and report the blocker rather than guessing or fabricating data.

The application source must be committed to this repository. Do not stop after writing another design proposal; implement and test the working UI, then report exact build/test results and module integration status.


## 11. Owner direction update — venue enrichment and event creation are core capabilities

The owner explicitly requires administrators to enrich venue datasets and add new events. Treat these as first-class operational workbenches, not view-only screens. Implement the complete venue enrichment and event creation/discovery/review/publishing user journeys described in [the Full Application UI Build Brief](../ui/admin-studio-application-build.md), including forms, validation, source/evidence panels, candidate-vs-canonical comparison, geographic and pack scoping, poster handling, duplicate detection, review queues and status history.

The owner has approved these product capabilities. This is not approval to apply SQL, create tables, grant privileges, bypass RLS or write directly to canonical production records. Implement Draft/Preview, Proposal/Review and Apply/Publish as distinct states. Use existing verified staging contracts for persisted proposals where they exist; otherwise make the UI clearly report that persistence is not yet connected. Keep final canonical venue/pack mutations, enrichment job execution and event publishing gated until the live schema, RLS, server-side authorization, audit, idempotency, media and .fmo/mobile contracts are verified and the owner approves the relevant activation. No service-role key in browser code. Do not claim a draft was saved or an event published unless the authoritative backend confirms it.

This owner direction supersedes the earlier blanket read-only wording for the intended product design. It does not waive the Database Structure Gate or authorize unsafe production writes.
