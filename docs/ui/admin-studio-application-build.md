# Admin Studio — Full Application UI Build Brief

**Owner direction (2026-12-10):** Build the actual working Admin Studio web application so the owner can test the complete product. This supersedes the narrower Phase 1-only visual shell sequencing in the earlier handoff, but it does **not** waive any database, security, or production-write gates.

## Product outcome

Deliver a navigable, responsive, usable Admin Studio connected to the existing Findlyts/FOMO Supabase project. Authentication and verified, safe read access may use the existing working integration. The UI must be real application code, not a Figma-only concept, screenshot, static HTML prototype, or collection of inert cards.

The repository currently contains specifications and documentation. First inspect the actual repository tree and confirm whether an application scaffold has since been added. Do not assume a framework, package manager, hosting provider, or deployment target. If no app exists, inspect the environment and propose the exact framework/runtime and versions, then scaffold the application in this repository. Keep the stack consistent with the repository's actual state.

## Visual direction

Build a premium, calm, high-density operations product. This is an internal control plane, not the consumer Findlyts app.

- Dark neutral foundation with layered charcoal surfaces, restrained accent color, clear typography and strong accessible contrast.
- Crisp borders and subtle elevation; avoid excessive glow, neon, glassmorphism, oversized rounded cards and decorative gradients.
- Desktop-first information architecture, fully responsive down to mobile.
- Persistent left navigation on desktop; compact collapsible drawer on tablet/mobile.
- Top bar: current market/geography context, global search, notifications/job alerts, connection status and signed-in profile.
- Main workspace: clear page title and breadcrumbs, concise context, filters, primary content, and contextual detail drawer/split panel.
- Use compact, readable data tables with sticky headers where useful, column visibility/overflow handling, sorting, filtering, pagination and useful empty states.
- Distinguish clearly between canonical/accepted data, raw source observations, AI suggestions and review decisions.
- Do not copy consumer-app bottom navigation.

Suggested visual tokens (adapt if an established brand token system is already present):
- App canvas: deep charcoal / near-black.
- Primary surface: charcoal; raised surface: slightly lighter charcoal.
- Borders: low-contrast neutral, visible on focus.
- Text: high-contrast warm white; secondary text muted grey.
- Accent: restrained violet for primary focus/actions; semantic green/amber/red only for status meaning.
- Typography: modern neutral sans-serif, tabular numerals for metrics and IDs.
- Motion: short, functional transitions; respect reduced-motion settings.

## Navigation and routes

Create a coherent route for every module in the approved module map. Group navigation to keep it usable:

**Workspace**
- Overview

**Data Operations**
- Geography
- Venues
- Venue Packs
- Discovery

**Content Operations**
- Events
- Tickets
- Creators & Claims
- AI Workspace
- Moderation
- Advertising

**Platform**
- Staff & Security
- Audit
- System

Navigation visibility can reflect known session/access state, but UI visibility is not authorization. Every server/API/database operation must independently enforce its authorization. Do not hide inaccessible modules in a way that makes the user think the module does not exist; use an explicit access-denied state where appropriate.

## Required application shell

1. Sign-in page using the existing Supabase Auth configuration and existing login flow. Do not invent a new auth provider or account.
2. Session restoration on reload, explicit sign-out, expired-session handling and protected route behavior.
3. App shell with sidebar, topbar, responsive navigation, breadcrumbs, global search entry point and user menu.
4. Reusable design system: buttons, inputs, selects, tabs, chips, badges, tables, pagination, dialogs, drawers, toasts, skeletons, empty/error/permission states.
5. Shared data layer with typed query functions, consistent error handling, cancellation where appropriate and no duplicated ad-hoc Supabase clients.
6. A clear environment/connection indicator: connected, reconnecting, offline or unavailable. Never display a green connected state without a successful health/auth check.
7. A visible TESTING / READ-ONLY indicator when operating in the safe testing configuration.

## Module experience

### Overview
- Real metrics only when backed by verified read queries.
- Show metric value, source/query context and "as of" time.
- Operational activity, review backlog, discovery job status, coverage summaries and integration health only where supported.
- If a metric is not available, show "Not connected" / "Data unavailable" rather than invented zeroes or demo values.
- Fixtures, if needed for layout development, must be unmistakably labelled SAMPLE DATA and isolated from production.

### Geography
- Searchable hierarchical explorer following the approved country-specific model.
- Support continent/country/configurable administrative levels, municipalities, localities and verified sub-localities.
- South African metro and district → local municipality relationships must not be flattened into a false universal hierarchy.
- Selecting a municipality can reveal verified child localities; selecting a locality can reveal verified suburbs/townships.
- Use canonical IDs only when available. Do not infer missing ancestry from matching names.
- Until the Structure Gate is approved, this module may be an explanatory/read-only explorer only against verified safe read contracts. No geography editing/import writes.

### Venues
- Search and filter existing canonical venues using verified live columns and approved read access.
- Show canonical ID, name, lifecycle/verification state, location, pack/category information and freshness only where fields exist.
- Detail view separates accepted values, evidence/source observations and history.
- Never create or edit canonical venue records in this testing phase. Do not assume a pack-membership table exists.

### Venue Packs
- Show the seven approved pack families: Nightlife, Food, Prep, Travel, Wellness, Attractions and Utilities.
- Explain pack eligibility and exclusions; show real counts only if backed by the actual schema and safe query.
- Keep pack-specific enrichment separate from shared canonical venue data.
- No membership writes, taxonomy mutation or invented pack records.

### Discovery
- Display existing sources, jobs and candidate queues only if verified structures and safe read permissions exist.
- Show status, scope, timestamps and provenance. Do not fabricate job progress or provider connectivity.
- No starting/cancelling/retrying production jobs until a reviewed server-side operation exists.

### Events
- Read-only list/detail for existing events where the actual schema supports it.
- Show date/time/timezone, canonical venue/location, source and poster only when sourced.
- Make poster/source evidence viewable; never generate a fake official poster.
- No publish, cancel or edit actions in this phase.

### Tickets
- Clearly separate FOMO-native ticket operations from external referral/provider links.
- Show existing ticket data only if present and safe to read.
- Mark unverified provider integrations as research/unavailable; do not imply Webtickets API or affiliate support exists.
- No issuance, validation, refund, payout or financial mutations.

### Creators & Claims
- Read-only oversight of existing submissions/claims using verified data contracts.
- Keep Creator Studio identity and venue-owner roles separate from Admin Studio staff.
- Do not approve/reject claims or modify ownership in this phase.

### AI Workspace
- Show configured model/pipeline status only when actually verified.
- Keep Needle 3 text reasoning and Mirage vision tasks distinct.
- Present source evidence, model/version, confidence and proposed fields as untrusted suggestions.
- No model-to-production writes, auto-publish or fake model runs.

### Moderation
- Read-only queue/history if an approved query exists.
- No account/content enforcement actions until authorization and audit contracts are approved.

### Advertising
- Read-only campaign/placement information only if supported by existing data.
- Do not invent spend, impressions, CPC, conversion or campaign state.
- No campaign activation, budget, targeting or billing changes.

### Staff & Security
- Display the intended independent Admin Studio RBAC model and Super User role.
- If the RBAC schema is not approved and verified, show a clear SECURITY SETUP REQUIRED / PREVIEW state and use fixtures only, labelled.
- Never infer Super User from email, profile metadata, is_staff, Creator Studio role or client-side state.
- No live invitations, role grants, scope changes, approvals, suspension or revocation until secure server-side RBAC is verified and explicitly approved.

### Audit
- Show audit data only from a verified, access-controlled source. Clearly identify missing audit coverage.
- Do not synthesize events or allow client-side audit insertion.

### System
- Show only verified health signals for Supabase, background workers, AI providers, storage and .fmo sync.
- Distinguish unknown/unconfigured from unhealthy.
- No configuration changes or secret display.

## Supabase and safety contract

- Reuse the existing Supabase project and working login path.
- Browser may use only the public Supabase URL and anon/publishable key plus the signed-in user's session.
- Never expose service-role keys, database passwords, bot tokens or other secrets in browser bundles, source maps, local storage, logs or Git.
- Keep RLS enabled and respect it. Do not bypass it to make the UI appear populated.
- Use the existing real tables/views/relationships only after inspecting current schema and actual query permissions. The dated inventory is not proof that schema remains unchanged.
- Do not create migrations, tables, columns, functions, triggers, grants or policies as part of UI implementation.
- Do not perform production writes. All controls implying a mutation must be disabled with an explanatory reason or replaced with a non-mutating preview.
- Do not run jobs, publish events, change venues/geography/packs, approve claims, moderate users, alter advertising or manage staff in production.
- Do not place secrets or elevated service clients in client components.
- If a read query is denied or the schema is unclear, show a useful permission/data-contract state and document the blocker. Do not weaken RLS or guess a column/table name.

## Testing and acceptance

Test the complete user journey:
- Sign in with the existing authorized account.
- Refresh and restore session.
- Navigate every module and deep-link to a module route.
- Search, filter, sort and paginate where data exists.
- Open detail panels and return without losing context.
- Verify mobile/tablet navigation and table overflow.
- Test loading, empty, error, offline, expired-session and permission-denied states.
- Verify that all mutation affordances are disabled or safely preview-only.
- Inspect production build output for leaked secrets and service-role references.
- Run lint, typecheck, unit/component tests and production build.

Deliver:
1. Working application source in this repository.
2. Desktop and mobile screenshots for key routes.
3. Module-by-module status: live read, fixture preview, unavailable, or blocked.
4. Exact environment variable names required (never values).
5. Exact test/build commands and results.
6. Known query/RLS/schema blockers.
7. Changed-file list and commit SHA.
8. A concise manual test script for the owner.

Do not claim full integration for modules that only have a visual shell. Stop before any production mutation, migration or privileged RBAC activation.


## Owner direction update — operational venue enrichment and event creation (2026-12-10)

The owner explicitly requires Admin Studio to let authorised administrators enrich venue datasets and add new events. This is a core product requirement, not a future nice-to-have. The earlier read-only UI direction is superseded for the *intended product workflows*, but this instruction does not approve unsafe production writes or waive the database/security gate.

### A. Venue Data Operations — real enrichment workbench

Build a complete workflow, not only a read-only venue table:

1. Select geography: country → configured administrative areas → municipality (metro or district/local branch as applicable) → city/locality → verified sub-locality (suburb/township/neighbourhood). Support a whole-municipality run, city-wide run or tightly scoped sub-locality run. Display the exact selected canonical geography IDs and scope summary.
2. Select one of the seven pack families: Nightlife, Food, Prep, Travel, Wellness, Attractions or Utilities. Support general shared-field review separately from pack-specific enrichment.
3. Find existing canonical venues, filter by missing fields, incomplete pack profile, stale (30+ days), low confidence, conflicting evidence, failed enrichment and awaiting review.
4. Discover new venue candidates from approved official maps/business sources, official venue/business websites and other permitted sources. OSM/Overpass must not be used. Respect source terms, access controls and rate limits.
5. Preview the batch: existing venues vs new candidates, dedupe matches, geography distribution, pack eligibility, sources/models to be used, expected fields, rate limits and estimated work. Require explicit confirmation before starting a real job.
6. Enrich shared canonical fields and pack-specific membership attributes independently. A Nightlife enrichment must not silently alter Food membership data. Shared-field proposals go to canonical review; pack-specific proposals stay within that pack.
7. Capture field-level evidence: source URL/provider ID, retrieval timestamp, raw observation, model and version, confidence, validation result, reviewer and decision. Distinguish observed, proposed, accepted and rejected values.
8. Use Needle 3 for permitted text extraction/reasoning and Mirage for image understanding. AI output is untrusted and must never silently overwrite accepted data.
9. Provide candidate-vs-canonical comparison, duplicate/branch checks, edit/accept/reject/request-evidence actions, batch review for safe low-risk fields, and a complete audit trail.
10. Show per-pack completeness, freshness, coverage and review queues. Preserve the 30-day refresh policy. Distinguish unique venue totals from pack-membership totals.
11. After authorised approval, apply accepted changes through the existing canonical data contract and .fmo incremental update/release pipeline. Ordinary venue updates must not require region redownload. Do not modify protected .mwm assets.

### B. Event Operations — create, discover, verify and publish

Build a complete event workbench:

1. Add an event manually using a guided form, or create an event candidate from a permitted public source URL/page.
2. Scope discovery by country, province/region, city/locality, date range, event category and approved source. Include broad public events, not only nightlife/music.
3. Capture title, category, description, start/end date and time, explicit IANA timezone, canonical venue/public-place association, organiser/promoter, performers/hosts when verified, age restriction only when sourced, official ticket URL/provider, price/currency only when confirmed, poster/flyer, source publisher/account/URL and retrieval time.
4. Search and select an existing canonical venue or governed public place. If none exists, route the location through the venue/public-place candidate workflow; do not create a duplicate or invent a canonical venue ID.
5. Upload or attach the original event poster/flyer only through an approved existing media/storage contract. Preserve original source, publisher, retrieval time, file hash, dimensions, rights/consent status and attribution. Mirage can extract visible details; Needle 3 can reconcile page text. Never fabricate an official poster or use unrelated imagery.
6. Detect duplicate events and conflicting dates/venues. Missing or ambiguous values remain flagged for human review.
7. Provide an event editor with preview, source/evidence panel, poster viewer, duplicate warnings, validation checklist and change history.
8. Support lifecycle: Candidate → Extracted → Needs evidence → Ready for review → Approved → Scheduled/Published → Updated/Cancelled/Expired/Rejected, mapped to actual backend enums.
9. Allow authorised reviewers to approve, schedule, publish, update or cancel events only through verified server-side operations and existing FOMO event/.fmo publishing contracts. Record reviewer, reason, idempotency key and audit correlation.
10. Show date/time/timezone clearly and prevent past/invalid event dates or accidental timezone shifts. Published events should follow existing app expiry and local-cache behavior.

### C. Functional activation and safety boundary

The application must implement the complete user journeys and typed server/API adapters for venue enrichment and event creation. Do not deliver inert or fake buttons.

Use three explicit operation states:
- **Draft / Preview:** The administrator can enter data, validate it, inspect evidence and preview the exact proposed changes without touching canonical production records.
- **Proposal / Review:** Persist candidates, field evidence and event drafts only through an existing, verified, RLS-protected staging contract or a narrowly scoped server-side operation that has passed the security review. If no such contract exists, clearly mark persistence as not yet connected; do not pretend that browser-only state was saved.
- **Apply / Publish:** Enable canonical venue changes, pack membership changes, real enrichment job execution and event publication only after the relevant live schema, RLS, server authorization, audit, idempotency, storage/media and downstream .fmo/mobile contracts have been inspected, tested and explicitly approved by the owner.

The owner has approved the *product capability and workflows*, not any particular SQL migration, new table, production data mutation, privilege grant or insecure direct browser write. Do not bypass the Database Structure Gate. Do not use a service-role key in the browser. Do not weaken RLS. Never let AI output publish or update canonical records without human approval.

If a module's secure write contract is missing, keep its full form, validation, comparison and preview usable; display the exact missing backend contract and keep only the final persistence/apply/publish action gated. Clearly distinguish a locally composed draft from a persisted server-side draft.

### D. Acceptance tests for these capabilities

- Admin can select a pack and exact geographic scope down to a verified township/suburb.
- Admin can preview and run an authorised enrichment batch once the secure job contract is available.
- Enrichment is independent per pack; shared canonical fields route through canonical review.
- Each accepted field is traceable to evidence, source/model provenance and reviewer.
- Admin can manually create an event draft and create an event candidate from a permitted source.
- Admin can associate an event with an existing canonical venue/public place and see duplicate warnings.
- Poster provenance and rights state are retained; no fake poster is treated as official.
- Admin can review, edit, approve and publish through verified server-side operations once enabled.
- Event lifecycle, date/time/timezone, audit and .fmo publishing behavior are tested.
- If a backend contract is missing, the UI reports it accurately and never claims the operation succeeded.

## Owner override — complete full-stack build, no phases or demo

The owner explicitly rejects phase-based demos, prototypes, mock dashboards, staged shells and fixture-only/read-only handoffs. Build the complete integrated full-stack application from scratch in this repository. Do not stop after a scaffold or ask for approval between phases. Implement real authentication, server/API, typed Supabase integration, global venue creation, bundled venue packs, complete venue enrichment and event creation/review/publishing workflows, background jobs, source/model adapters, audit, .fmo integration, tests and deployment.

Use real data and real connected operations where verified. Fixtures are test-only. Never show simulated progress or success. A genuine missing provider credential or owner approval may gate only that specific integration/production mutation; it must not downgrade the application to a demo. Retain the database security gate: no guessed schema, RLS bypass, browser service-role key, or unapproved migrations/privileged writes.
