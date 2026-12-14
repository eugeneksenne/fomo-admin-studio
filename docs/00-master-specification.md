# FOMO Admin Studio — Master Product & Architecture Specification

Status: foundational. Confirmed requirements are binding; proposals and research items are not assumed facts. For current implementation priorities and owner-approved workflows, follow [the Primary Product Build Specification](PRODUCT-BUILD-SPEC.md) and [UX/UI Design](ui/admin-studio-ux-design.md). Those documents supersede conflicting older sequencing or module-priority language in this master specification.

## Purpose
A standalone internal web control plane to govern FOMO's canonical venues, global geography, venue packs, source ingestion, AI-assisted discovery, events/posters, ticketing operations, creator/venue-owner claims, moderation, platform settings and audit. It is not the consumer app, Creator Studio or a second system of record.

## Goals
1. One reliable, deduplicated global venue dataset.
2. Configurable country-specific geography.
3. Seven governed venue packs and market-level coverage.
4. Province/region-first public-event discovery.
5. Venue and public events at claimed, unclaimed and approved public-place locations.
6. Needle 3 for text reasoning/enrichment; Mirage for image understanding.
7. Field-level provenance, confidence and human review.
8. Shared existing Supabase backend and existing mobile data pipeline.
9. Independent Admin Studio roles, granular capabilities, geographic/resource scopes and audit history.
10. South African launch with global architecture.

## Non-goals
No mobile-app rebuild; no replacement of Creator Studio or Supabase; no separate venue identity per pack; no unreviewed AI publishing; no prohibited scraping; no assumption that referrals equal ticket sales; no protected .mwm modifications.

## Application
Standalone responsive web application. Proposed baseline: Next.js + TypeScript, typed API client and server-only privileged modules. Confirm versions, deployment and hosting after inspecting the actual environment. Browser code may use only public configuration and user-scoped session credentials. Privileged operations execute server-side and re-check capabilities.

## Modules
Dashboard; Global Geography; Venue Intelligence; Venue Packs; Source Registry; Discovery Jobs; AI Workspace; Event Discovery/Review/Publishing; Poster Evidence; Ticketing; Creator/Claims oversight; Moderation; Advertising; Staff/Security; Audit; System Health. See product/module-map.md.

## Global geography
Conceptual path: Continent → Country → configurable administrative areas → Locality/city/town → Sub-locality (suburb/township/neighbourhood or local equivalent) → Venue. Admin workflows must expose verified child sub-localities when a locality is selected and support dedicated locality-plus-pack scopes, such as Middelburg → Mhluzi → Food. South African example: Africa → South Africa → Gauteng → City of Tshwane Metropolitan Municipality → Pretoria → Hatfield → venue. Tshwane is a metropolitan municipality containing Pretoria; do not equate city with municipality. Other countries may use states, counties, regions, districts, prefectures or other structures. See geography/global-geography.md.

## Venues and packs
One canonical physical venue ID; separate many-to-many pack membership. A venue can belong to multiple packs if it independently qualifies. Packs: Nightlife, Food, Prep, Travel, Wellness, Attractions, Utilities. Binding exclusions: supermarkets, general retail and pharmacies are not Prep; places of worship are excluded from Attractions; no catch-all pack. Existing target: at least 100 eligible venues per pack per target city/market, without padding counts or lowering quality.

## Discovery/enrichment
Admin Studio must provide independent, pack-specific enrichment for all seven packs, including municipality-wide discovery/enrichment and dedicated scopes down to verified suburbs, townships and other sub-localities. Selecting a municipality plus pack must include its verified descendant areas and show results grouped by locality; selecting a sub-locality and pack must isolate the matching live venue memberships. Each venue-pack membership has its own enrichment profile, required fields, evidence, confidence, freshness and review state; shared canonical venue fields remain single-source and are reviewed centrally. See docs/venue-packs/enrichment-workbench.md.

Approved official maps/business sources, official business sites and other approved sources only. OSM/Overpass is prohibited for venue discovery. Preserve source ID/URL, retrieval time, observed values, confidence, evidence and reviewer decisions. Enrichment priority where applicable: current location/target locality → downloaded region → current city → rest of region. Re-enrich venue data after 30 days; do not trust indefinitely. Needle 3 is text/LLM reasoning; Mirage is vision. Neither is an authority. Needle 3 venue enrichment uses Geoapify through the governed geocoding adapter for eligible address/coordinate fields; Playground imports/cache are preferred for operator-assisted work, while API fallback and batch use require explicit quota controls. Geoapify does not verify businesses or enrich unrelated venue facts. Human review for uncertain/high-impact changes.

## Events
Sources include nightlife venues' official social accounts (especially Facebook/Instagram), official organiser/venue sites, public ticketing platform pages and other permitted public sources. Search by country, province/region, locality, date window, category and source. Extract title, date/time/timezone, venue/location, organiser, performers, description, age/price only if sourced, ticket destination, official poster and provenance. Never invent missing details. Verify poster belongs to exact event and official/authorised source. Staff may publish independently verified events at unclaimed venues; public places are governed canonical locations. Use existing events.venue_id relationship if confirmed in live schema.

## Ticketing
Long-term direction: FOMO-native tickets for future FOMO events, with external referrals where allowed. Webtickets is a research target, not a confirmed integration. Verify affiliate/referral eligibility, deep-link attribution, API, inventory, checkout, order status, fees, refunds, settlement, rights and privacy in writing. Referral handoff is not FOMO checkout or ticket issuance. Native ticketing needs separate payment, inventory, QR validation, refunds, fraud and reconciliation specification.

## Admin Studio access control
Admin Studio has an independent staff-only RBAC system using Supabase Auth for identity and a separate protected platform-staff membership, role, capability and scope model. Role templates include Super User, Platform Admin, Geography Manager, Venue Manager, Pack & Enrichment Manager, Event Manager/Publisher, Moderator, Support Agent, Read-only Analyst and Security Auditor. Assignments are least-privilege and scoped by module, geography and/or resource. Creator Studio and venue staff roles never grant Admin Studio access. See [Admin Studio Access Control](security/admin-studio-access-control.md).

### Initial owner role

The owner-designated initial Admin Studio account must use the **Super User** role: global platform-owner authority, provisioned only through a secure server-side bootstrap bound to the owner's verified Supabase Auth UUID. Do not infer identity from email, profile metadata or client claims. Keep provisioning pending if the verified UUID or secure RBAC infrastructure is not ready. Super User cannot bypass authentication, audit, database enforcement or migration approval; high-risk grants and critical security changes retain second-person or audited emergency controls.

## Backend/security
Existing Supabase is intended shared system of record. Inspect live schema, migrations, RLS, functions, triggers, Realtime and storage before implementation. Admin capabilities separate from Creator Studio. Resolve known security concerns around SECURITY DEFINER, RLS bypass, profile self-promotion, privileged functions and hard-delete protection before privileged production access. No service-role key in browser.

## Mobile sync
Approved changes must flow through existing Supabase and .fmo pipeline. Ordinary venue updates must not force region delete/redownload. Preserve .mwm. Verify exact sync protocol against Android/backend before coding. Realtime is notification, not guaranteed delivery.

## Governance
Keep raw source observations separate from accepted canonical fields. Idempotent ingestion/publishing. UTC instants plus IANA timezone for events. Soft-delete/archive by default. Preserve lineage and audit. Respect source terms, privacy and retention.

## Status
Confirmed: separate app/repo; global; South Africa initial; seven packs; no OSM/Overpass venue discovery; canonical venues; regional event discovery; human review; unclaimed/public-place event publishing; Needle 3/Mirage roles; Supabase shared; independent Admin Studio RBAC with granular scoped staff permissions; .fmo incremental sync requirement.
Proposed: Next.js baseline, exact tables/routes/queue topology.
Research required: Webtickets terms/API; country-specific geographic datasets/licences; model runtimes/licences; actual production schema.
Blocked: privileged production access until security findings remediated; unreviewed migrations; AI auto-publish.

## Mandatory database structure gate

Before implementing Live Venue Data Explorer, venue CRUD, pack membership writes, enrichment publishing, geography editing or any privileged database workflow, GLM 5.3 must complete and obey the database specification in [docs/database/README.md](database/README.md). This includes the inspected live Supabase inventory, venue logical data model, RLS/security requirements, compatibility mapping, migration plan and explicit approval gate. Existing Supabase remains the single source of truth. No parallel venue database, guessed schema, destructive migration, or direct AI-to-production writes are permitted. The initial live inspection is documented in docs/database/live-supabase-inventory.md; the gate remains BLOCKED until the remaining functions, triggers, grants, policies, Realtime, storage and app/worker dependencies are inspected.
