# Venue Discovery, Enrichment and Quality Workflow

## Scope
Discover by country, province/region, municipality (metropolitan, district or local as applicable), city/town/locality, sub-locality (suburb/township/neighbourhood or local equivalent), pack and named venue/address. Municipality is a first-class selectable discovery scope: run discovery across the municipality, inspect descendant localities and narrow to a city or township. Support dedicated sub-locality discovery and enrichment rather than treating suburb/township as a free-text filter. Province/region-first is preferred for broad coverage. Where local context applies, priority is current location/target locality → downloaded region → current city → rest of region.

## Sources
Use approved official maps/business sources, official business websites and other approved sources. OSM/Overpass is prohibited for venue discovery. Record provider/source ID, URL, retrieval time, terms/licence and observed fields.

## Pipeline
Discover → normalize → deduplicate → geography match → pack eligibility → evidence capture → confidence → human review → canonical create/update → sync eligibility.

## Needle 3 and Mirage
Needle 3 is LLM/text reasoning and enrichment: extract text from permitted pages, reconcile evidence, propose categories, identify missing fields and prepare structured candidates. Mirage is vision understanding: image analysis, object detection, segmentation and structured extraction. Mirage is stated as 22 MB; verify actual artifact/runtime/licence. Neither is an authority.

## Geographic enrichment scope
Municipality-level discovery and enrichment must be supported before city selection. Selecting a municipality plus a venue pack scopes discovery to its verified geographic descendants; the results must be grouped by locality and sub-locality. Admins can then narrow the scope to a specific city/town and township/suburb. For South Africa, handle metropolitan municipalities and district → local municipality branches correctly. Example Middelburg path: Nkangala District Municipality → Steve Tshwete Local Municipality → Middelburg → Mhluzi. Resolve and validate this chain from authoritative geographic data.

After a city/locality is selected, the workflow must expose verified child sub-localities and allow a dedicated scope for each one. Example: Africa → South Africa → Mpumalanga → Middelburg → Mhluzi → Food. A township-specific run includes only venues assigned to Mhluzi and active Food memberships; ambiguous or unassigned venue geography is surfaced separately for correction and excluded from the scoped batch by default. City-wide runs may include all child areas but must preview the per-sub-locality distribution and exact scope before execution.

## Pack-specific enrichment
Generic venue enrichment is not sufficient. Admins must initiate and review enrichment independently for each of the seven venue packs, using versioned pack profiles and separate membership-level completeness/freshness/review state. Shared canonical fields remain on the venue and use canonical review; pack-only attributes remain scoped to membership. See docs/venue-packs/enrichment-workbench.md.

## Refresh
Existing rule: re-enrich venue data after 30 days, not indefinitely. Source updates may trigger earlier review. Track last enriched, last verified and next due separately.

## Coverage
Target at least 100 eligible venues per pack per target city/market. Quality overrides count. Do not pad with duplicates, closed, irrelevant, guessed or prohibited-source records. Report verified and candidate separately.

## QA
Duplicate physical venue; wrong branch/address; geography mismatch; wrong pack; closure/staleness; invalid official website/social profile; unsupported phone/hours/services; missing media rights; conflicting evidence; poor geocode; business/public-place type mismatch.

## Owner decision: geography-first venue discovery is the primary Add Venue workflow

This section supersedes any earlier wording or UI interpretation that makes manual venue entry the primary Add Venue action. The primary action is to discover venues from an administrator-selected geographic area. Manual venue creation is a secondary action for a genuine missing venue or an approved exception.

### Primary workflow
1. Open Venues and choose Discover venues (also available as the primary action in the venue workspace).
2. Select the discovery geography using the shared global geography selector: country → configured administrative levels (including municipality where applicable) → city/town/locality → optional township/suburb/neighbourhood.
3. Choose whether to search the selected area and all eligible descendants or only the exact selected locality/sub-locality. The scope summary must show the effective area and descendant inclusion.
4. Select one or more of the seven built-in venue packs: Nightlife, Food, Prep, Travel, Wellness, Attractions and Utilities. Pack definitions and exclusions come from the installed pack registry.
5. Choose approved venue source families/providers. Basic defaults should be sensible; advanced source controls are optional and must not block a normal discovery run.
6. Select Discover venues. The system searches permitted open-web/provider sources for venues in that geographic scope; the administrator does not need to know or enter venue names.
7. Normalize and group findings by locality/sub-locality; match geography; classify pack eligibility; detect likely duplicates; capture source evidence and field-level confidence; then present candidate results for review.
8. The administrator can inspect evidence, compare possible duplicates, correct geography/pack assignments, enrich missing fields, and approve or reject candidates. Approval and canonical creation are separate from discovery.

### Candidate result requirements
Each candidate must show, where available: venue and branch name; locality/sub-locality; address or location; eligible pack(s); source publisher/provider and clickable source URL; retrieval time; evidence for key fields; official website/contact only when sourced; image/media provenance and rights state; completeness; confidence; duplicate warnings; unresolved conflicts; and current lifecycle/review status. Clearly distinguish sourced facts, model-extracted proposals, manually supplied values, missing values and conflicting values.

### Manual venue creation (secondary)
Provide a clearly secondary action such as Add venue manually for a venue that discovery did not find, a location with poor source coverage, or an authorised exception. It must use the same canonical geography selector and installed pack registry, support unresolved geography candidates without fabricating parent relationships, collect provenance for supplied facts, and run duplicate matching before any canonical creation. Manual entry must not be presented as the normal way to populate an area.

### Operational safeguards
- Search only approved sources and respect provider terms, access controls, rate limits, attribution, retention and redistribution rights.
- OSM/Overpass is prohibited for venue discovery.
- Search results and AI output are leads, not canonical facts. Never auto-publish or silently create/merge canonical venues.
- A discovery job must record its exact geography scope, descendant policy, packs, source configuration, requester, timestamps, idempotency key and outcome.
- Show real job state and result counts; do not simulate progress or claim coverage where no source search occurred.
- An empty result is a valid outcome and must include source coverage/limitations rather than fabricated candidates.
