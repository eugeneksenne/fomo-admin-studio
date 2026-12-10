# Findlyts Admin Studio — Product Build Specification

**Authority:** This is the primary implementation brief for the Admin Studio. It supersedes conflicting sequencing, module-priority and UI-only instructions in older documents. Older domain documents remain supporting references only where they do not conflict with this brief.

**Owner outcome:** A working, full-stack global operations product that lets authorised staff discover, enrich, verify, maintain and publish Findlyts venue and event data worldwide.

## 1. What we are building

Admin Studio is the internal workspace used to keep Findlyts useful in every supported country. Its centre of gravity is the global venue and event dataset—not a generic corporate admin dashboard.

The product has two primary workspaces:

1. **Venues** — discover existing and missing venues, enrich venue records, classify them into packs, verify evidence, resolve duplicates, maintain freshness and publish approved changes.
2. **Events** — discover events from permitted public sources, extract event details and posters, match them to canonical venues or public places, resolve duplicates, review, schedule, publish, update and cancel.

Everything else exists to support those two workspaces: geography, source connectors, AI processing, queues, media, permissions, audit and system health.

South Africa is the first launch market. The architecture, geography, source registry, data model, UI and workflows must support global rollout without redesign.

## 2. Product success criteria

An administrator must be able to:
- Select any supported country, then drill into its configured administrative regions, municipalities/districts, cities/towns, suburbs/townships or equivalent localities.
- Run venue discovery/enrichment for a whole country, region, municipality, city/locality, sub-locality or a selected set of venues.
- Run a selected venue pack independently, or inspect shared venue facts across all packs.
- Find new venues not yet in the canonical dataset and match them against existing records before adding anything.
- See which fields are missing, stale, conflicting or unsupported by evidence.
- Use approved source connectors and the Needle 3 / Mirage pipeline to propose structured values with provenance.
- Review, edit, accept or reject proposals in bulk where safe, or field-by-field where necessary.
- Add an event manually or from a permitted source URL, extract its details and poster, associate a location, detect duplicates and publish it after validation.
- Track each job from queued to completed/failed, inspect errors and retry safely.
- See whether approved changes reached the existing Findlyts backend and .fmo incremental distribution pipeline.

The UI must never present a mock action as a successful backend action. A feature is labelled **Connected** only after its real end-to-end path works.

## 3. Primary navigation

Keep the product focused. Main navigation:

- **Overview**
- **Venues**
  - Venue Explorer
  - Discover Venues
  - Enrichment Jobs
  - Review Queue
  - Venue Packs
- **Events**
  - Event Explorer
  - Discover Events
  - Create Event
  - Review & Publish
- **Geography**
- **Sources**
- **Jobs**
- **Settings & Access**
- **Audit**

Do not build separate first-class dashboards for advertising, ticket finance, Creator Studio, claims, moderation and unrelated platform areas in the initial product unless they are required to complete the venue/event workflows. They can be added later as secondary modules. Do not let the old module list distract from the two primary outcomes.

## 4. Global geography and targeting

Geography is configurable per country; never hardcode one universal administrative hierarchy.

The selector must support:
- Continent and country.
- Country-defined administrative levels such as province, state, region, district, county, municipality or equivalent.
- Locality such as city, town or village.
- Sub-locality such as suburb, township, neighbourhood, ward or local equivalent.
- Map/coordinate bounds when a reliable geographic boundary is available.

Support both metropolitan municipality and district → local municipality branches in South Africa. Municipality, city/locality and sub-locality are distinct concepts. The Middelburg / Steve Tshwete / Mhluzi chain must be resolved from authoritative canonical geography, not guessed from labels.

Every run displays a readable scope summary, canonical geography IDs, included descendants, excluded/ambiguous records and an estimated eligible count. A sub-locality run must never silently broaden to the parent city. Unassigned or ambiguous venues/events are shown in a separate resolution queue.

## 5. Venue workspace

### 5.1 Venue Explorer
A searchable, filterable table with:
- Venue name and stable ID.
- Country, region, municipality, locality and sub-locality.
- Address and map coordinates.
- Active pack memberships.
- Verification/lifecycle state.
- Missing-field count and freshness.
- Last enrichment and next refresh due.
- Conflict/review indicators.

Filters include country/geography, pack, category, status, missing fields, stale, source, confidence, last updated and review state. Provide table density control, sorting, saved filters, pagination, column selection, export where authorised, and a right-side detail panel. Do not fabricate values when a field is unavailable.

### 5.2 Discover Venues
The admin selects:
1. Geography scope.
2. One or more pack families, or shared venue discovery.
3. Approved source groups/connectors.
4. Discovery options and deduplication sensitivity.

The system searches the approved sources, normalises candidate data, resolves geography, matches against existing canonical venues and groups results into:
- Existing venue — update/enrichment candidate.
- Likely duplicate — requires match review.
- New venue candidate — no sufficiently close canonical match.
- Out of scope / ineligible — reason shown.
- Unresolved geography — manual mapping required.

Never create a new canonical venue before duplicate review and required evidence checks.

### 5.3 Enrichment
Pack families: Nightlife, Food, Prep, Travel, Wellness, Attractions, Utilities.

A venue can have multiple independent pack profiles. A run for Food must not imply the Nightlife profile is complete. Shared facts (name, address, coordinates, official website, public phone, geography, operating status) are proposed against the canonical venue once. Pack-specific facts are proposed only for that membership.

Each profile has versioned requirements, category eligibility, country-specific vocabulary, allowed sources, field validators, freshness policy and evidence thresholds. Keep the existing 30-day re-enrichment default unless an approved pack policy says otherwise.

The workbench offers:
- **Run enrichment** for one venue, a selected set, or a geography + pack batch.
- **Missing data** view.
- **Stale data** view (30+ days).
- **Conflicts** view.
- **Low-confidence** view.
- **Needs review** view.
- **Completed** view.

Before a batch starts, show the selected geography, pack, candidate count, source plan, expected fields, rate limits, estimated cost/usage if known and duplicate risk. Allow confirmation, pause/resume/cancel/retry where supported. Jobs must be idempotent and resumable.

### 5.4 Field-level review
Show proposed values alongside currently accepted values, with source citation/evidence, retrieved timestamp, provider, model/version, confidence, validation result and change impact. Actions: accept, edit then accept, reject with reason, request more evidence, mark unresolved.

Shared-field proposals go to canonical review. Pack-specific proposals go to that pack's review. A reviewer must be able to accept safe fields independently without accepting the entire record. Bulk approval is restricted to configured low-risk fields and high-confidence evidence; identity, coordinates, geography, category eligibility, closure and conflicting facts require explicit review.

### 5.5 Venue deduplication
Use stable provider IDs where provider semantics guarantee identity; otherwise combine name, branch, official domain, phone, address, coordinates and social URLs. Fuzzy similarity creates a suggestion, never an automatic merge. Provide side-by-side compare, merge recommendation, preserve lineage and a reversible merge/split path. A chain's branches remain distinct physical venues.

### 5.6 Pack rules
- Nightlife
- Food
- Prep
- Travel
- Wellness
- Attractions
- Utilities

Retain binding exclusions: supermarkets/general retail/pharmacies are not Prep; worship places are excluded from Attractions. Do not use a catch-all category. Measure real eligible verified venues per pack and locality. The target of at least 100 eligible venues per pack per target city/market is a coverage goal, never a reason to pad or misclassify records.

## 6. Event workspace

### 6.1 Event Explorer
A global event list with country/geography, date range, category, source, lifecycle, venue, organiser and verification filters. Use explicit event timezone (IANA zone) alongside stored UTC instants. Support past/future views; the mobile app's current-event expiry behavior remains governed by its existing contract.

### 6.2 Discover Events
Search permitted public sources by:
- Country and region/locality.
- Date window.
- Event categories (not limited to nightlife/music).
- Venue, organiser or source account.
- Source connector and discovery schedule.

Initial source families: official venue/organiser Facebook and Instagram pages that are publicly accessible under permitted methods; official venue/organiser websites; public ticketing/event listing pages; permitted public posts; manual staff submissions. Do not bypass login, paywalls, access controls or source terms. Do not claim a connector works until tested and authorised.

### 6.3 Create Event
Provide two entry paths:
- **Manual event:** a guided form for title, category, description, start/end date and time, timezone, location, organiser, lineup/hosts, age restriction, price/currency, ticket destination and poster.
- **From source:** paste a public URL or select a discovered candidate; extract page text and image references, then present a draft for staff confirmation.

All fields retain source/provenance status: verified, extracted/unverified, manually supplied, missing or conflicting. Never infer missing price, age restriction, lineup, event date, venue or ticket URL.

### 6.4 Event location matching
Match to:
- Existing claimed venue.
- Existing unclaimed but verified venue.
- Approved canonical public place.
- A new venue candidate that must enter venue review.

Event publishing does not require the venue to be claimed. Ownership verification and event editorial verification are separate. If no valid canonical location exists, keep the event in review until an approved location or explicit exception is provided.

### 6.5 Poster and media
Show poster preview and source page side-by-side. Retain original asset reference, source URL/account, publisher, retrieval timestamp, file hash, dimensions and rights/usage state. Mirage may extract visual text/details; Needle 3 reconciles page text and structured fields. Neither decides authenticity. Do not invent an official poster. Use the existing approved media storage contract after inspection; do not create an unrelated storage bucket or expose Telegram/private-channel credentials.

### 6.6 Duplicate detection and review
Compare title, event date/time, venue, organiser, ticket URL, poster hash and source identity. Present likely duplicates before publication. Keep separate sessions at the same venue distinct where evidence supports it.

Suggested lifecycle: Candidate → Extracted → Needs evidence → Ready for review → Approved → Scheduled → Published → Updated / Cancelled / Expired / Rejected. Map to actual backend enums only after live inspection.

### 6.7 Publish and maintain
Before publish, validate title, date/time/timezone, canonical location or approved exception, source evidence, duplicate check, poster state, ticket URL safety, and evidence for age/price/lineup. Show an explicit publish preview. Support schedule, publish, edit/update, cancel and expire only through verified server-side contracts. Every action is audited and idempotent. A successful UI response must come from the authoritative backend.

## 7. Source registry and global discovery engine

A central Sources page manages approved data providers and source classes:
- Provider name and type.
- Countries/regions covered.
- Supported entity types (venue/event).
- Official/authorised domain or account.
- Access method (API, licensed feed, permitted public page, manual).
- Terms/permission review, attribution requirements and retention limits.
- Rate limit/quota and last successful retrieval.
- Connector health and last error.
- Enabled/disabled state and responsible owner.

Build source adapters behind a common interface so providers can be added without rewriting venue/event workflows. Do not assume all providers offer APIs or commercial redistribution rights. OSM/Overpass is prohibited for venue discovery. Search results and model outputs are leads, not accepted canonical facts.

## 8. AI pipeline

Needle 3 is the text extraction, reasoning, reconciliation and structured proposal model. Mirage is the vision/image understanding model. Keep their responsibilities separate.

Pipeline:
1. Acquire a permitted source payload.
2. Store provenance and raw observation under approved retention.
3. Extract text and media references.
4. Use Needle 3 for structured text extraction, normalization and conflict detection.
5. Use Mirage for image understanding and poster/venue image extraction.
6. Validate output with deterministic schema, geography, pack and event rules.
7. Match against canonical records and identify duplicates.
8. Produce field-level proposals and confidence.
9. Route to the appropriate human review queue.
10. Apply only approved proposals through authorised backend operations.

Models never directly publish or overwrite canonical data. Model failures, unsupported languages and low confidence must produce recoverable states, not silent drops.

## 9. Jobs and operations

A unified Jobs centre covers discovery, enrichment, event extraction, media processing, geography import and publishing. Each job displays type, scope, requester, created/started/finished times, status, progress from real task counts, source/model, retry count, errors, logs and audit correlation ID.

Support queued/running/paused/completed/partial/failed/cancelled states only when backed by actual worker state. Jobs need idempotency keys, bounded retries, rate limits, cancellation semantics, dead-letter handling and resumable checkpoints. No fake percentage progress.

## 10. Full-stack architecture

Inspect the repository and actual runtime first; do not assume a framework. If the repository is still docs-only, select a maintainable TypeScript web stack appropriate to the hosting environment and record the choice once. Use the existing Findlyts Supabase project as the canonical system of record; do not create a second production database.

Required layers:
- Responsive web client and shared design system.
- Auth/session integration with existing Supabase Auth.
- Server-side application/API layer for privileged operations.
- Typed data-access/repository layer generated or validated against actual schema.
- Background worker/queue for discovery, enrichment, extraction and media tasks.
- Source connector adapters.
- Needle 3 and Mirage orchestration adapters.
- Evidence and media storage using verified existing storage/Telegram architecture.
- Audit and operational telemetry.
- Incremental publishing integration with existing .fmo pipeline.

Keep provider secrets and elevated credentials server-side only. The browser must not use a service-role key. Re-check capability and scope on every privileged request. Use existing tables/contracts wherever possible. Do not guess table names or create a parallel canonical venue/event store.

## 11. Backend integration rule: build forward without pretending

Separate the product into these honest operational states:
- **Connected:** verified end-to-end against a real backend contract.
- **Preview:** UI validation and batch preview work; no persistence or production side effect.
- **Awaiting backend contract:** a named operation is designed but missing a secure endpoint/table/worker/media contract.
- **Blocked:** unsafe or incompatible with current schema/security.

Implement all UI, forms, validation, review experiences, previews, job monitoring and tests without waiting for production write access. For persistence/apply/publish, first inspect live schema, RLS, functions, triggers, grants, storage, worker and Android/.fmo dependencies. Prefer existing safe contracts. If a missing contract requires migration or server function, provide the exact proposal, compatibility analysis, rollback and tests for owner approval. Never bypass RLS or claim a write succeeded when it did not.

## 12. Global quality and operational dashboards

Show:
- Countries and localities with source coverage.
- Verified venue count and candidate count separately.
- Pack coverage by country/region/city/locality.
- Missing, stale, conflicting and review-pending fields.
- Enrichment success/failure and source health.
- Upcoming event count, discovery yield, event review backlog, duplicate rate and poster coverage.
- Data freshness and last successful job.

Every metric must include its data source and "as of" timestamp. Unknown is not zero. Do not show fake live counters.

## 13. Access and audit

Admin Studio access is separate from Creator Studio and venue-owner access. Use the existing approved Admin RBAC specification. Permissions must be scoped by capability, geography and resource. The Super User is the owner role, but still uses authentication, server-side authorization, audit and database enforcement. Do not activate grants or change production security without explicit approval.

Audit source ingestion, job starts/cancellations, field approvals/rejections, merges, event publication/updates/cancellation, geography changes, configuration changes and access changes. Include actor, target, scope, before/after, reason, timestamp, request/job ID and outcome; never log secrets.

## 14. UI and interaction design

Use the companion [Admin Studio UX and UI Design](ui/admin-studio-ux-design.md) as the visual/interaction source of truth.

Design principles:
- Task-first, not module-first.
- Persistent geography context.
- One primary action per page.
- Progressive disclosure: basic workflow first, advanced source/model options in expandable settings.
- Review proposed changes in a side-by-side comparison, not a wall of JSON.
- Tables are dense but readable; detail drawers preserve list context.
- Bulk actions always show selected count and exact scope.
- Clear saved/unsaved and connected/preview states.
- Keyboard accessible, responsive, high contrast and reduced-motion aware.

## 15. Delivery and acceptance

Deliver working software, not more specification documents.

### Milestone 1 — usable product foundation
- Inspect repository, hosting and live backend contracts.
- Build app scaffold, login/session, responsive shell, design system, geography selector, data connection status and navigation.
- Implement Venue Explorer and Event Explorer using verified read access.
- Provide empty/error/permission/loading states.

### Milestone 2 — real workbenches
- Implement venue discovery/enrichment flows, pack profiles, candidate matching, field evidence and review queues.
- Implement event manual creation, URL extraction, poster preview, location matching, duplicate detection and review/publish workflow.
- Implement unified Jobs and Sources pages.
- Use preview mode wherever secure persistence or workers are not yet available.

### Milestone 3 — backend operations
- Connect approved persistence, source adapters, AI pipeline, worker queues, media storage, audit and publishing.
- Complete schema/security/dependency review and obtain approval for any required migration.
- Validate incremental .fmo sync and mobile compatibility.

### Definition of done
- Real login and session restoration.
- Real venue and event records loaded from verified backend contracts.
- Admin can complete a venue enrichment preview and inspect field-level proposals.
- Admin can complete a manual event draft and a source-URL extraction preview.
- Duplicate matching, evidence review and geography scoping work.
- Every connected operation is tested end-to-end; disconnected operations are explicitly labelled.
- Jobs report actual status and errors.
- No service-role key in client artifacts.
- No unsafe direct production writes or model auto-publishing.
- Lint, typecheck, unit/integration tests and production build pass.
- Desktop and mobile screenshots and a short owner test script are delivered.

**Do not stop after another planning document. Implement the application and report what is genuinely connected, what is in preview, and what backend contract remains.**
