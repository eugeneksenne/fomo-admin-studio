# Admin Studio Module Map

## Primary modules
1. Overview — real operational KPIs, backlog, coverage and job health.
2. Geography — continents, countries, country-specific administrative levels, localities, boundaries and imports.
3. Venues — canonical search, candidate intake, verification, duplicates, status and evidence.
4. Venue Packs — pack taxonomy, category rules, memberships and regional coverage.
5. Discovery — source registry, manual/scheduled jobs and candidate inbox.
6. Events — candidates, poster verification, review, publishing, corrections and cancellation.
7. Tickets — FOMO-native operations and external provider links only when verified.
8. Creators & Claims — venue-owner claims and creator oversight; not Creator Studio replacement.
9. AI Workspace — Needle 3/Mirage runs, evidence, confidence and human decisions.
10. Moderation — approved scoped content/account actions.
11. Advertising — campaigns/placements subject to FOMO privacy rules.
12. Staff & Security — staff directory, invitations, role templates, granular permissions, country/region/resource scopes, approvals, access reviews, suspension/revocation and audit.
13. System — jobs, integrations, sync and health.

## Shared patterns
Global hierarchical geography selector with explicit municipality selection (metro, district and local municipality where applicable), drilling into child localities and then verified suburbs, townships, neighbourhoods and other sub-localities; supports municipality-wide, city-wide or dedicated sub-locality scopes; pack selector for pack workflows; search by canonical ID/name/source ID/address; filters for lifecycle, verification, source, confidence and freshness; detail view with accepted data, raw observations, evidence and change history; review queue with approve/reject/request evidence/merge/split/defer; confirmation and reason for high-impact actions.

Dashboard metrics must come from actual data and show an "as of" time. Never hardcode fake counts. Navigation visibility is derived from active role assignments and capabilities, but every API and database action enforces permissions independently. Staff may hold multiple roles; every assignment has explicit geographic/resource scope and optional expiry. Global access is never implied.


## Venue Pack Enrichment
Dedicated Pack Enrichment Workbench: select country/geography from municipality down to suburb/township/sub-locality and one or more packs; municipality-wide discovery and enrichment must group results by descendant locality; filter candidates by missing fields, stale data, confidence, status and source; run pack-specific discovery/enrichment jobs; inspect Needle 3 text findings and Mirage image findings; compare evidence; approve/edit/reject per field or membership; bulk-process only safe, reversible actions; track coverage and freshness per pack. This is distinct from generic venue enrichment.

## Database implementation prerequisite

The Live Venue Data Explorer and all privileged venue/geography/pack workflows are blocked until GLM 5.3 completes the mandatory Database Structure Gate in [docs/database/README.md](../database/README.md). Use the live Supabase inventory and venue-domain model; never invent tables or create a second source of truth. The initial read-only inspection is documented, but the gate remains BLOCKED pending complete dependency/security inspection and an approved migration plan.
