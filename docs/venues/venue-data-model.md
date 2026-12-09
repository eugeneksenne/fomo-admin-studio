# Canonical Venue Data Model and Lifecycle

## Canonical identity
One physical business/place has one canonical venue identity regardless of pack membership or events. A branch is its own physical venue; brand and branch relationships are separate. Venue IDs are stable and never reused.

## Proposed field groups (reconcile with live schema)
Identity: UUID, canonical name, verified legal/trading names, branch label, brand link if applicable, record type, lifecycle status.
Location: country, geographic ancestry, locality/sub-locality, formatted address, lat/long, geocode precision, verification state, timezone.
Classification: primary category, subcategories, pack memberships, eligibility evidence.
Contact: public website, phone, email and official social URLs only when verified; never expose private owner contact.
Operations: sourced opening hours, operational status, temporary/permanent closure, last verified, last enriched, next refresh due.
Media: logo/images, source, rights/consent, attribution, moderation state. Shared brand assets may be reused only where rights permit; do not misrepresent one branch's imagery as another branch's.
Governance: source refs, field evidence, confidence, reviewer, verification time, history and duplicate/merge lineage.

## Record types
Governed business venue; public place (park/square/beach or eligible destination); facility/service location where pack permits; event location via canonical venue/public place. Exact enum values must match existing backend. Public places are governed canonical locations. Use existing events.venue_id where verified in live schema.

## Pack membership
Many-to-many relationship with pack, category/subcategory, eligibility status, evidence, source, confidence, reviewer and timestamps. A venue may belong to multiple packs only when it independently qualifies.

## Lifecycle
Candidate → Needs review → Verified/Active → Stale/Refresh due → Temporarily closed or Permanently closed → Archived/Merged. Reconcile actual enums. "Not found", "closed" and "unverified" are distinct states. AI guesses cannot silently change status.

## Add-venue workflows
Admin discovery can add online candidates. Community Map → Add Location is separate: contributor must be within 5 km of venue; within 1 km preferred; beyond 5 km ordinary submissions blocked. Consider GPS freshness/accuracy, mock-location indicators where available, suspicious movement and repeated abuse; manual pin movement cannot bypass. Creator Studio owner claims can be remote through separate ownership verification. Do not conflate these flows.

## Deduplication
Signals: normalized name, brand/branch, phone, official domain, address, coordinate distance, social URL and provider IDs. Exact stable external ID can auto-link only if provider semantics guarantee identity. Fuzzy matches are suggestions; ambiguous cases require human review. Merge preserves aliases, source evidence, media rights, memberships, events, claims and audit history. Provide split/reversal. Hard delete is not normal dedupe.

## Enrichment
Keep source observations separate from accepted values. Prefer official venue/business sources. Re-enrich after 30 days; source changes can trigger earlier review. Conflicts create review tasks, not silent overwrites.

## Coverage
Existing target: at least 100 eligible venues per pack per target city/market. Quality overrides count. Show verified, candidate, stale, disputed and excluded totals separately.
