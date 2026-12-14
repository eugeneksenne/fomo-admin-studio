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



### Address geocoding and coordinate provenance
Geoapify is the approved geocoder only for Findlyts public Add Venue (authenticated backend API) and Admin Studio venue dataset enrichment. For Admin Studio enrichment, the Add Venue / Location action opens the Geoapify Geocoding Playground with the address prefilled; the operator runs Search, uses the Playground Copy control, then imports or manually pastes the JSON into Admin Studio for validation and preview. The authenticated API is the explicit fallback when the Playground/manual import workflow fails, with quota usage and fallback reason audited. Do not automate external Playground controls or rely on undocumented DOM/callback contracts. Public app submissions remain API-only. Both methods use identical validation and review rules. Preserve original address and provider observation separately from accepted coordinates; retain latitude/longitude, formatted address/components, result precision/type, match type, confidence, place ID, attribution/license, acquisition method (`playground_clipboard`, `api` or `api_batch`), timestamp and review outcome. Skip valid coordinates by default. Coarse, ambiguous, conflicting or low-confidence matches require review; failed lookups leave coordinates unresolved. Geocoding is not evidence that a venue exists or is verified. Keep API credentials server-side; never expose them to clients or commit `.env`. Accepted coordinate changes remain canonical shared-field changes and use existing Supabase/`.fmo` incremental sync; never modify protected `.mwm` assets.

## Coverage
Existing target: at least 100 eligible venues per pack per target city/market. Quality overrides count. Show verified, candidate, stale, disputed and excluded totals separately.


## Geocoding provider usage ledger (operational, not canonical venue data)

Maintain Geoapify account-level usage outside the canonical venue record, associated with request/job correlation IDs. Record provider method (single API or batch API), initiator and workflow (public Add Venue or Admin Studio), request/address counts, estimated credits, known batch job-creation/result-retrieval overhead, response/status, timestamp, quota window and reconciliation state. Keep Playground clipboard imports separately as operator-assisted observations; do not count them as authenticated API credits without provider evidence.

Apply a shared server-side rate limiter below the documented 5 requests/second plan ceiling (initial configurable default: 4 RPS) and a configurable daily reserve for public Add Venue traffic (20% is a suggested starting default, not a fixed allocation). Prioritise interactive submissions; pause background jobs before the protected reserve is consumed. Handle 429/quota exhaustion with bounded backoff and job deferral, not retry loops. Batch usage is accounted at the provider's current published rate (currently described as 0.5 credit/address plus job/result overhead); revalidate pricing and endpoint limits before implementation. Do not store daily quota counters or provider operational state as venue attributes.
