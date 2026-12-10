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

## Shared geography-first discovery contract (venues and events)

**This is the single geography-selection contract for the entire Admin Studio.** Discover Venues and Discover Events must use the same reusable selector, canonical geography records, hierarchy rules, search behavior and selected-scope representation. Do not build separate event and venue geography trees, lookup tables or selector implementations.

### Selection sequence
1. Select a country.
2. Select a verified province/state/region or the next configured administrative level.
3. Select municipality/district/local authority levels where that country's hierarchy defines them. These levels are configurable, not assumed universal.
4. Select a city, town, village or other locality.
5. Optionally select a verified suburb, township, neighbourhood, ward or equivalent sub-locality.
6. Choose the scope: the selected area and all eligible descendants, or one specific child area. The UI must make the effective scope explicit before discovery.

Each child selector is populated dynamically from the selected parent's verified children in the shared geography catalogue. Search must support canonical names and aliases, including local-language names. A user may stop at any level and discover across that area and its descendants. A specific sub-locality is a first-class scope, not a free-text filter.

### Coverage gaps and unresolved locations
If the requested country, administrative area, locality or sub-locality is not yet in the canonical catalogue, offer an in-context geography lookup/import candidate flow using approved authoritative sources. Show source, retrieval date, licence/permission state and parent relationship evidence. An unresolved geography candidate may be retained for review, but must not be silently inserted as verified canonical geography. Do not require the administrator to create a venue or event merely to represent a missing geographic area, and do not fabricate a hierarchy.

### Shared selector behavior
- Use one shared component and one shared data contract in venue discovery, event discovery, venue explorer filters, event explorer filters, geography management and other scoped jobs.
- Persist stable geography IDs and the selected scope mode; never persist only display names.
- Display the complete selected path and scope summary, including whether descendants are included.
- Changing a parent clears incompatible descendants and reloads valid child options.
- Support countries with skipped, additional or differently ordered administrative levels through country-specific level definitions.
- Support municipality branches correctly, including South African metro versus district/local municipality structures.
- Keep venue/event-specific filters outside the shared geography component.
- Do not use OSM/Overpass as a venue discovery source. Geography imports must follow the approved authoritative-source and licensing rules above.

### Shared discovery request contract
Both discovery workflows submit the same geographic scope object: country ID, selected area IDs/path, terminal selected level, scope mode (selected area plus descendants or exact selected locality/sub-locality), and geography catalogue/version context. Venue requests add pack and venue-source criteria. Event requests add date window, event categories and event-source criteria. The backend must validate the hierarchy and scope again; client-supplied labels or IDs alone are not authority.

### Acceptance criteria
- The same geography catalogue and selector are used by both venue and event discovery.
- A change to geography data or hierarchy is reflected in both workflows without maintaining duplicate datasets.
- An administrator can discover at country, region, municipality, city/town or sub-locality scope where those levels exist.
- Descendant inclusion is visible and deterministic; exact sub-locality discovery excludes unassigned or ambiguous records by default and reports them separately.
- Missing geography can be researched and reviewed without forcing manual venue/event creation.
- Country-specific hierarchy differences are handled by configuration, not hardcoded South African assumptions.
