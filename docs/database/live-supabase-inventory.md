# Live Supabase Schema Inventory — Venue Domain

**Inspection date:** 2026-12-09  
**Project:** findlyts  
**Project ref:** mcunpkwlenpcewaovrqu  
**Region:** eu-central-1  
**Database engine:** PostgreSQL 17.6  
**Inspection mode:** Read-only metadata/schema inspection. No production schema or data was changed.

> Point-in-time inventory only. GLM 5.3 must re-inspect the live project before implementation.

## 1. Important findings

1. Production already has a substantial venue and venue-intelligence system. Do not recreate it.
2. public.venues is the canonical venue table surfaced by inspection, with 1,869 rows at inspection time and a large evolved column set.
3. Geography is partly normalized through public.fomo_geography_entities, including parent-child relationships and venue foreign keys for locality and sub-locality.
4. Venue discovery already has job, candidate, evidence, audit, region, and release-related tables.
5. Pack rules and global exclusions exist, but the inspected inventory did not show a dedicated normalized many-to-many venue-to-pack membership table. Pack identity appears in multiple classification and intelligence structures. Investigate live constraints, triggers, functions, and data contracts before concluding how membership is currently represented.
6. There are overlapping venue concepts: venues, businesses, venue claims, and Creator Studio/business workflows. Existing canonical link migrations indicate intentional connections. Do not merge or duplicate them casually.
7. Historical/pre-reconciliation/quarantine tables remain in the public schema. They are not automatically part of the live canonical catalogue.
8. Relevant tables surfaced with RLS enabled. RLS being enabled does not prove policies are correctly scoped for Admin Studio.

## 2. Core live tables and observed purpose

| Table | Snapshot rows | Observed role |
|---|---:|---|
| public.venues | 1,869 | Canonical venue records |
| public.fomo_geography_entities | 20 | Canonical geography hierarchy |
| public.provinces | 0 | Province lookup |
| public.venue_intelligence_regions | 9 | Configured discovery regions |
| public.venue_intelligence_jobs | 7 | Discovery/enrichment job queue |
| public.venue_intelligence_candidates | 94 | Source candidates |
| public.venue_field_evidence | 0 | Field-level evidence |
| public.venue_intelligence_audit | 3 | Intelligence job/venue audit |
| public.venue_source_ids | 0 | External source identity mapping |
| public.venue_source_payloads | 0 | Raw provider payloads |
| public.venue_pack_family_rules | 233 | Pack-specific category/family rules |
| public.venue_pack_global_exclusions | 62 | Global category exclusions |
| public.fomo_city_pack_enrichment_status | 0 | City/locality pack freshness/status |
| public.fmo_package_releases | 0 | FMO package release records |
| public.fmo_package_release_heads | 0 | Current package release pointers |
| public.venue_media | 16 | Venue media references |
| public.venue_live_state | 0 | Live venue state |
| public.venue_verifications | 0 | Venue verification records |
| public.venue_submissions | 1 | Community venue submissions |
| public.venue_claims | 0 | Venue ownership claims |
| public.businesses | 0 | Business/owner-facing records linked to venues |
| public.business_claims | 0 | Business claims |
| public.staff | 0 | Existing staff/venue/event access assignments |
| public.audit_logs | 0 | General audit log |
| public.events | 2 | Events with optional venue_id relationship |

Counts are metadata snapshots, not guaranteed exact real-time counts. They are not UI seed values and must never be hardcoded in Admin Studio.

## 3. Canonical venue table: public.venues

Observed primary key: id uuid, default gen_random_uuid().

Functional groups of observed columns:

**Identity and display:** id, slug, name, description, category, subcategory, venue_category, venue_type, catalog_status, identity_review_required, created_at, updated_at.

**Address and geography:** address, area, city, district, municipality_name, municipality_code, sub_locality, country_code, province_id, region_id, postal_code, locality_geo_id, sub_locality_geo_id, location (PostGIS type), lat, lng, geohash, h3_index, s2_cell_id, cell_id.

**Source identity and provenance:** google_place_id, osm_id, fomo_venue_id, fomo_place_id, normalized_name, address_hash, fingerprint, source_candidate_id, source, source_url, provenance, provenance_raw, provenance_note, enrichment (jsonb).

**Contact and media:** phone, email, whatsapp, website, booking_url, reservation_link, instagram, tiktok, facebook, x_handle, youtube, spotify, apple_music, cover_image, gallery, videos, menu_images, logo.

**Operations and amenities:** opening_time, closing_time, operating_days, opening_hours, capacity, price_level, entry_fee, dress_code, age_restriction, reservation_required, parking, vip_available, wifi, smoking_area, wheelchair_accessible, music_genre, vibe_tags, crowd_tags, music_tags, utility_tags.

**App/runtime and engagement:** rating, review_count, google_rating, fomo_score, energy, live_now, queue_length, dj_live, featured, popularity_score, trend_velocity, social_score, creator_hotspot, like_count, is_temporary, expires_at, verified, claimed_by.

Observed foreign keys from venues:
- province_id → public.provinces.id
- cell_id → public.cells.cell_id
- locality_geo_id → public.fomo_geography_entities.geo_id
- sub_locality_geo_id → public.fomo_geography_entities.geo_id
- source_candidate_id → public.venue_intelligence_candidates.id
- claimed_by → public.profiles.id

Many other tables reference venues.id, including events, claims, media, ratings, live state, posts, stories, lobbies, and intelligence evidence. Preserve canonical UUIDs and dependent relationships.

## 4. Geography: public.fomo_geography_entities

Observed columns:
- geo_id text — primary key
- level text, name text
- parent_id text — self-reference to geo_id
- country_iso2 text, admin_code text
- aliases text[], bounds jsonb
- coordinate_basis text, status text, active boolean
- provenance jsonb, source_commit text
- created_at timestamptz, updated_at timestamptz

The hierarchy is flexible via level and parent_id. Do not impose a rigid global administrative chain. Municipality levels and South African metro/district/local municipality branches must use verified records and country-specific level configuration.

## 5. Existing discovery and evidence pipeline

**public.venue_intelligence_regions:** UUID primary key; country/province identity; region name and bounds; configured pack types; enabled flag; source configuration; scan timestamps and failure counters.

**public.venue_intelligence_jobs:** UUID primary key; region; country/province; pack_type; job kind; period/idempotency keys; status; attempts and priority; availability/lock/start/finish timestamps; discovered/inserted/updated/conflict counts; error fields; optional locality code/name.

Current job shape is region/province plus optional locality fields. Municipality and sub-locality scoping must be checked against current functions/guards and may require an additive extension. Do not assume municipality-level job scope already exists.

**public.venue_intelligence_candidates:** job and region references; pack_type; provider identity/type; source URL/licence; fetched timestamp; raw payload jsonb; optional match_venue_id; outcome and outcome detail.

**public.venue_field_evidence:** optional venue/candidate references; field name; source and URL; retrieval timestamp; observed and previous values as JSONB; verification outcome; source tier; confidence; details; created timestamp.

**public.venue_intelligence_audit:** bigint primary key; optional job and venue references; action/result/details; timestamp.

Other pipeline tables:
- venue_source_ids: provider/source ID mapping per venue.
- venue_source_payloads: stored provider payloads.
- venue_intelligence_releases and venue_intelligence_release_heads: older intelligence release model.
- fmo_package_releases and fmo_package_release_heads: FMO package release pipeline.
- fomo_city_pack_enrichment_status: country/region/locality/pack status, checksum, dataset version and sync metadata.

Coexistence of older venue-intelligence release tables and FMO package release tables must be resolved by tracing current writers/readers and migrations. Do not publish through a guessed release path.

## 6. Pack structures and current gap

Observed:
- venue_pack_family_rules(pack_type, normalized_family)
- venue_pack_global_exclusions(normalized_family)
- venue_intelligence_jobs.pack_type
- venue_intelligence_candidates.pack_type
- fomo_city_pack_enrichment_status.pack_type
- fmo_package_releases.package_id

The inspected inventory did not reveal a dedicated normalized venue_pack_memberships table or equivalent obvious join table. This is a critical investigation item, not permission to add one immediately.

Before implementation inspect:
- All columns and constraints on venues, businesses, and relevant pack tables.
- Triggers/functions introduced by fomo_canonical_venue_pack_guard, fomo_nightlife_business_venue_sync, and related Creator Studio/business sync migrations.
- All code paths interpreting category, venue_category, venue_type, pack_type, and package_id.
- Existing pack identity backfills and constraints.
- .fmo package manifest and client-side interpretation.

The intended logical product model is one canonical physical venue with independently managed pack memberships. Whether this needs a new normalized relation or compatible evolution of current structures must be decided after the trace.

## 7. Related business, claim, staff and event tables

- public.businesses has optional venue_id FK to public.venues.id and owner/profile/contact/hours/amenities/media/lobby/publication fields.
- public.business_claims is a business-claim workflow, distinct from public.venue_claims.
- public.venue_claims links a claimant and canonical venue.
- public.staff has optional venue/event scope, user, role, permissions array, invitation state and added_by.
- public.events.venue_id references canonical venues.
- public.audit_logs is a general audit table with actor/action/target/metadata fields.
- public.event_venue_approval_requests and public.event_approval_audit_log govern event venue approval.

Admin Studio staff roles must not be conflated with Creator Studio venue-owner, business-owner, event-organizer or venue-staff roles.

## 8. Historical and staging objects

The schema contains objects named:
- venues_pre_provenance_gate_20260925
- venues_pre_reconcile_20260925
- venues_pre_cite_20260925
- venues_pre_middelburg_nightlife_20261007
- venues_quarantine_mid_nightlife_20261007

Treat these as historical/staging/quarantine until their owners and retention requirements are confirmed. Do not expose them as canonical catalogue records or mutate/drop them as cleanup.

## 9. Migration history groups observed

Migration history includes venue identity/claim/enrichment hardening; pack-qualified venue IDs and venue intelligence; locality bounds guard and locality-scoped jobs; Needle 3 pack conformance, source URL/provenance, full-geography gate and database allowlists; FMO package release and Realtime invalidation; canonical business-to-venue link and canonical venue-pack guard; Middelburg geography bootstrap, Stats SA main-place boundary source, address hierarchy, sub-localities and verification; venue claim OTP/contact verification.

GLM must inspect actual migration SQL and current definitions, not infer behavior from migration names.

## 10. Unknowns requiring further inspection

- Full table DDL: checks, unique constraints, indexes, generated columns, comments.
- Trigger definitions and ordering.
- Function/RPC definitions, ownership, SECURITY DEFINER status, search_path, grants and execute privileges.
- View definitions and security_invoker settings.
- Exact RLS policies and grants for every selected table.
- Realtime publication membership and replica identity.
- Storage buckets, object policies and media provenance/rights.
- Current app/backend readers and writers for venue-related fields.
- Actual data-quality distribution for pack/category/geography fields.
- Exact .fmo package-generation and client sync contract.
- Whether legacy osm_id is merely historical identity data; it is not permission to use OSM/Overpass for venue discovery.

No production DDL was applied during this inspection.
