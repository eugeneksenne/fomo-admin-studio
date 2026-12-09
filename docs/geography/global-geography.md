# Global Geography Architecture

**Global architecture confirmed; final schema and data sources require live-backend review.**

## Hierarchy
Conceptual path: Continent → Country → configurable Administrative Area(s) → Locality (city/town/village) → Sub-locality (suburb/township/neighbourhood/ward or local equivalent) → Venue. Admin selection must expose every available verified child area, including suburbs and townships, after a city/locality is selected.

South African example: Africa → South Africa → Gauteng → City of Tshwane Metropolitan Municipality → Pretoria → Hatfield → venue. Tshwane is a metropolitan municipality containing Pretoria and other localities. Do not model Pretoria as a municipality or assume a city and municipality are interchangeable.

Other countries may use states, provinces, regions, districts, counties, prefectures, governorates, departments or territories. Each country configures its own level keys, labels, ordering, parent rules and translations. Some levels may be skipped or nested differently.

## Proposed entities (not migrations)
- Continent: stable ID, canonical name, approved external code.
- Country: stable ID, ISO 3166-1 alpha-2/alpha-3, canonical/local names.
- Administrative level definition: country, stable level key, local label, rank, parent constraints, validity dates.
- Geographic area: stable ID, country, level definition, canonical name, aliases, parent, external IDs, geometry reference, centroid, status.
- Locality: settlement/city/town/village, parent area, aliases, external IDs, centroid/boundary.
- Sub-locality: suburb/township/neighbourhood/ward or country-specific equivalent.
- Venue: stable ID, most precise verified geographic links, coordinates and address.

A unified typed geographic-area table is a viable design, but inspect existing schema and query needs before choosing it.

## Rules
- Stable IDs; never identify records only by names.
- Parent-child integrity follows each country's configured hierarchy.
- Parent changes are audited and cannot orphan venues/events.
- Aliases/local-language names are searchable, not duplicate records.
- Preserve historical names/boundaries and external IDs.
- Incomplete geography is allowed during review; never fabricate a suburb/municipality.
- Coordinates use WGS84/SRID 4326 unless approved contract differs.
- Keep centroid separate from official polygon boundary.
- Store timezone using authoritative IANA timezone mapping; do not infer solely from longitude.

## South Africa
Municipality is a first-class, selectable geographic level and a primary scope for venue discovery and enrichment. Support country → province → (metropolitan municipality OR district municipality → local municipality, where applicable) → locality/city/town → suburb/township → venue. Metro municipalities do not have a district municipality parent. The model must support metro and district/local municipality branches without forcing one universal chain. Preserve the municipality type (metro, district or local) and authoritative parent/child relationships.

Municipalities must be selectable discovery scopes in their own right: an admin can discover or enrich across the whole municipality, inspect its child localities and narrow to a town/city or sub-locality. For Middelburg, resolve the correct Nkangala District Municipality → Steve Tshwete Local Municipality → Middelburg → Mhluzi chain using approved authoritative geographic data; do not infer or hardcode the chain from names alone.

## Admin workflows
Country management; administrative-level configuration; searchable hierarchy tree; explicit municipality-level selection for metropolitan, district and local municipalities; drill-down from municipality into its child municipalities/localities, then from city/locality into verified suburbs, townships, neighbourhoods and other sub-localities; source import preview; column/level mapping; duplicate/parent-conflict review; geometry preview; merge/rename/deprecate with referential integrity; counts of venues/events/packs; coverage gaps.

Geography selectors must support selecting a parent area (for example all of Middelburg) or a specific child sub-locality (for example Mhluzi). A sub-locality is a first-class enrichment scope, not merely a text search or address filter. South African example workflow: Africa → South Africa → Mpumalanga → the authoritative municipality/locality hierarchy for Middelburg → Mhluzi. Resolve the exact municipality/locality parent chain from approved geographic data and live canonical geography; do not hardcode an assumed municipality relationship.

## Data sources
Prefer authoritative government, national mapping agency, statistical office and municipal datasets. Record publisher, dataset/version, retrieval date, licence, geographic scope and checksum. Confirm commercial redistribution rights. OSM/Overpass is not an approved venue discovery source; this does not authorise copying OSM data into FOMO.

## Import lifecycle
Select source/country → inspect licence → map fields/levels → validate codes/parents/geometries/duplicates → preview diff → approve → apply idempotent transactional/batched job → verify counts and integrity → record import version and rollback/reconciliation plan.

## Coverage
Report known areas, areas with any venue data, verified venue coverage, pack target attainment, stale/disputed data separately. One well-covered city does not imply full provincial coverage.
