# Venue Discovery, Enrichment and Quality Workflow

## Scope
Discover by country, province/region, municipality/district, city/town, locality, pack and named venue/address. Province/region-first is preferred for broad coverage. Where local context applies, priority is current location/target locality → downloaded region → current city → rest of region.

## Sources
Use approved official maps/business sources, official business websites and other approved sources. OSM/Overpass is prohibited for venue discovery. Record provider/source ID, URL, retrieval time, terms/licence and observed fields.

## Pipeline
Discover → normalize → deduplicate → geography match → pack eligibility → evidence capture → confidence → human review → canonical create/update → sync eligibility.

## Needle 3 and Mirage
Needle 3 is LLM/text reasoning and enrichment: extract text from permitted pages, reconcile evidence, propose categories, identify missing fields and prepare structured candidates. Mirage is vision understanding: image analysis, object detection, segmentation and structured extraction. Mirage is stated as 22 MB; verify actual artifact/runtime/licence. Neither is an authority.

## Pack-specific enrichment
Generic venue enrichment is not sufficient. Admins must initiate and review enrichment independently for each of the seven venue packs, using versioned pack profiles and separate membership-level completeness/freshness/review state. Shared canonical fields remain on the venue and use canonical review; pack-only attributes remain scoped to membership. See docs/venue-packs/enrichment-workbench.md.

## Refresh
Existing rule: re-enrich venue data after 30 days, not indefinitely. Source updates may trigger earlier review. Track last enriched, last verified and next due separately.

## Coverage
Target at least 100 eligible venues per pack per target city/market. Quality overrides count. Do not pad with duplicates, closed, irrelevant, guessed or prohibited-source records. Report verified and candidate separately.

## QA
Duplicate physical venue; wrong branch/address; geography mismatch; wrong pack; closure/staleness; invalid official website/social profile; unsupported phone/hours/services; missing media rights; conflicting evidence; poor geocode; business/public-place type mismatch.
