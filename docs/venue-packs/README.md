# Venue Packs — Canonical Taxonomy

Seven approved pack families: Nightlife, Food, Prep, Travel, Wellness, Attractions, Utilities.

Packs classify discovery experiences; they are not separate venue identities or automatically advertising inventory. A physical venue may have multiple memberships when it meets each pack's independent rules.

Taxonomy is global at family level, with country-specific subcategories/local terms. Stable category IDs must not be translated display labels.

Binding exclusions:
- Supermarkets are not Prep.
- General retail is not Prep.
- Pharmacies/health shops are not Prep.
- Places of worship are excluded from Attractions.
- No unapproved catch-all pack.
- No OSM/Overpass as venue discovery source.

Each pack specification must define purpose, eligible/excluded types, category IDs, country variants, required fields, approved sources, evidence, imagery/rights, duplicate handling, refresh, coverage, display eligibility and QA. Exact production category IDs/subcategories must be reconciled with active data model; examples are not production enums.


## Enrichment
Each pack has a dedicated enrichment profile and independent membership-level workflow. See [enrichment-workbench.md](enrichment-workbench.md) for the workbench, data boundaries, per-pack attribute examples, AI pipeline, jobs, quality metrics and acceptance criteria.
