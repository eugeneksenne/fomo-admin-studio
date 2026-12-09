# Venue Domain Data Model — Existing and Target

## 1. Purpose

This document translates FOMO venue requirements into database entity boundaries while respecting the actual Supabase structures documented in live-supabase-inventory.md.

It is a logical model and compatibility contract, not a migration script. Exact table/column changes require the Database Structure Gate.

## 2. Canonical venue identity

A physical venue has one stable canonical identity, currently represented by public.venues.id uuid.

Rules:
- Preserve every existing canonical UUID.
- Do not create one venue row per pack.
- Do not merge businesses into venues; preserve the existing optional businesses.venue_id link and business-owner workflow.
- External provider identities belong in source identity mappings, not in place of canonical venue ID.
- Candidate matches and duplicate resolution must preserve source provenance and produce an auditable decision.
- Claimed venue, business profile, lobby, event, media item, review, post or story must continue to reference the same canonical venue identity.

## 3. Shared canonical venue fields

Physical-location facts shared across eligible packs include canonical name/identity, address, coordinates, verified geography, public contact details, official web/social links, operating status, verified hours, canonical media references with rights, stable external source identifiers and provenance.

Current storage is largely concentrated in public.venues, with related tables for media, source IDs, raw source payloads and geography. Do not duplicate shared values into each pack profile.

A proposed change to a shared field must be reviewed at canonical venue level. Once approved, all relevant pack views read the same accepted canonical value.

## 4. Pack membership logical entity

The product requires one venue to be eligible for one or more independently managed packs:
- Nightlife
- Food
- Prep
- Travel
- Wellness
- Attractions
- Utilities

Each venue-pack relationship needs independent eligibility/active state, pack-specific subtype/classification, attributes and required-field checklist, enrichment status/profile version, evidence references/confidence, last-enriched/next-due timestamps, review state and reviewer history.

Enriching Food must not mark the same venue's Nightlife membership enriched. Removing one membership must not delete the canonical venue or other memberships.

### Current schema caution

The live schema inventory did not show a clearly normalized many-to-many membership table. Current pack information is distributed across venue classification fields, pack rules, intelligence jobs/candidates, city-pack status and package release records.

Therefore:
- Do not assume the logical membership entity already exists physically.
- Do not implement membership writes by guessing a pack_type column or JSON field.
- Trace existing canonical pack guards and .fmo packaging first.
- Decide whether a new relation, compatibility view, or evolution of current structures is safest.
- If a new relation is approved, backfill and dual-read/dual-write strategy must preserve current client behavior during rollout.

## 5. Geography model

The existing public.fomo_geography_entities is a flexible parent-child registry. It should remain canonical geography identity unless inspection proves otherwise.

Required behavior:
- Stable geo_id for each verified entity.
- Parent-child relationship through parent_id.
- Country-specific administrative levels and labels.
- Metro municipality and district/local municipality branches where applicable.
- Locality/city/town and sub-locality/suburb/township levels.
- Aliases, administrative codes, bounds, coordinate basis, source provenance and active/verification state.
- Support incomplete/ambiguous assignment during review without inventing geography.
- Venue assignment uses verified geo IDs, not only free-text municipality/city/suburb labels.

For South Africa support both:
- Province → Metropolitan Municipality → Locality → Sub-locality.
- Province → District Municipality → Local Municipality → Locality → Sub-locality.

The Middelburg path must be validated against live geography registry and authoritative sources before production use.

A municipality-wide job includes only verified descendants of the selected municipality and groups results by locality. A sub-locality job must not silently expand to parent city or municipality.

## 6. Discovery, candidate, evidence and approval lifecycle

Existing pipeline entities include discovery region; job with idempotency/retry/lock/status/counts; candidate with provider identity/raw payload/match outcome; field evidence with source/URL/retrieval time/observed and previous values/verification/source tier/confidence; intelligence audit event; package release and current release pointer.

Target workflow:
1. Discover candidates from permitted sources.
2. Store source observation and provider identity.
3. Resolve candidate to an existing venue or propose a new canonical venue.
4. Record field-level evidence and confidence.
5. Generate proposed changes, not direct writes.
6. Validate field types, pack rules, geographic scope, source rights and identity.
7. Human reviewer approves/rejects/edits each proposal.
8. Approved canonical changes update shared venue fields.
9. Approved pack-specific changes update only corresponding membership/profile.
10. Publish through confirmed existing .fmo release/invalidation/sync path.
11. Write an append-only audit record for privileged decisions.

Needle 3 is text/reasoning/extraction/reconciliation. Mirage is vision understanding and structured image extraction. Neither is an authority or direct production writer.

## 7. Evidence and provenance

Evidence should be attributable to provider/source identity, source URL or stable reference, retrieval timestamp, source licence/usage rights, field observed, raw/normalized observed value, verification outcome/source tier, confidence/conflict details, and candidate/job/venue relationship.

Do not overwrite old evidence when new observations arrive. Keep an inspectable history so reviewers can understand why a value changed.

## 8. Jobs and geographic scope

Current job structure includes region/province, country, pack type and optional locality code/name. Product requires granular verified scopes, including municipality and sub-locality.

Before adding scope columns or a scope relation, inspect all job enqueue/claim/complete functions, constraints, locality guards and worker payload contracts. A scope extension must:
- Be explicit and stable-ID based.
- Include scope level and geography ID.
- Preserve backward compatibility with existing region/province jobs.
- Enforce descendant containment at database/worker boundary.
- Persist an immutable scope snapshot or equivalent auditable reference.
- Support idempotency per exact scope + pack + job kind + period.
- Preview eligible records before execution.
- Never silently broaden scope.

## 9. Deletion and lifecycle

- No ordinary hard-delete from Admin Studio.
- Prefer status changes, archival, merge/redirect records or tombstones where compatible.
- Venue identity merges require a dedicated audited operation reconciling all foreign-key dependents.
- Removing a pack membership must not delete a canonical venue.
- Candidate rejection must not erase evidence.
- Historical/staging tables are not disposable without retention approval.

## 10. Counts and reporting

Report separately unique canonical venues, active eligible venue-pack memberships, candidates not accepted as canonical venues, duplicates/unresolved identity conflicts, verified/incomplete/stale/disputed/failed/awaiting-review memberships, geographic assignment completeness, evidence freshness and source coverage.

One venue in three packs is one canonical venue and three pack memberships. Do not inflate coverage with candidates, duplicates, closed or ineligible records.

## 11. Data quality and constraints

Proposed validation requirements to map to existing constraints before migration:
- Valid latitude/longitude ranges and valid PostGIS point semantics.
- Canonical name non-empty after normalization.
- Unique provider identity within provider namespace where applicable.
- Pack code constrained to seven approved packs.
- Geography parent-child consistency and active verified geography for scoped publication.
- No invalid cross-country or cross-municipality assignments.
- Confidence values constrained to agreed range.
- Job state transitions and retry limits enforced.
- Idempotency keys unique within correct job scope.
- Review transitions record actor, timestamp and reason.
- Referential integrity for venue, candidate, job, evidence and release references.

Do not add constraints blindly; profile existing rows and define handling for legacy/incomplete records first.
