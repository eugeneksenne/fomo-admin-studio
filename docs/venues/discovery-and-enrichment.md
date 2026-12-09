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
