# Findlyts Admin Studio

Global venue and event intelligence operations platform for Findlyts.

## Start here — implementation authority
1. [Primary Product Build Specification](docs/PRODUCT-BUILD-SPEC.md)
2. [UX and UI Design](docs/ui/admin-studio-ux-design.md)
3. [Master Product & Architecture Specification](docs/00-master-specification.md)

The Product Build Specification and UX/UI Design are the current owner-approved product direction. Older documents below are supporting domain references. If an older document conflicts with the primary build spec, follow the primary build spec.

## Core product
- Global venue discovery, enrichment, verification, deduplication and pack management.
- Global event discovery, manual creation, extraction, verification, scheduling and publishing.
- Configurable global geography from country to local administrative area, city/town and suburb/township.
- Source registry, Needle 3 text pipeline, Mirage vision pipeline, evidence review and unified jobs.
- Existing Findlyts Supabase project and existing .fmo/mobile distribution contract.

## Supporting domain references
- [Global geography](docs/geography/global-geography.md)
- [Canonical venue model](docs/venues/venue-data-model.md)
- [Venue pack enrichment workbench](docs/venue-packs/enrichment-workbench.md)
- [Venue pack definitions](docs/venue-packs/README.md)
- [Bundled seven-pack registry (JSON)](docs/venue-packs/installed-pack-registry.json)
- [Event discovery and publishing](docs/events/event-discovery-and-publishing.md)
- [Needle 3 and Mirage](docs/ai/needle3-and-mirage.md)
- [Supabase integration](docs/backend/supabase-integration.md)
- [Mobile .fmo sync contract](docs/sync/mobile-data-contract.md)
- [Admin Studio access control](docs/security/admin-studio-access-control.md)
- [Database Structure Gate](docs/implementation/structure-gate.md)

## Build instructions
Read [AGENTS.md](AGENTS.md). Build the actual application in this repository. Do not stop after writing more specifications. Implement the core venue and event workflows first, and report honestly which operations are connected, preview-only or blocked.

## Non-negotiable constraints
- Global product; South Africa is the initial market.
- Existing Findlyts Supabase is the single canonical backend; do not create a second production database.
- One canonical venue identity with separate pack memberships.
- Seven packs: Nightlife, Food, Prep, Travel, Wellness, Attractions, Utilities.
- No OSM/Overpass for venue discovery.
- Preserve protected Organic Maps .mwm assets; approved venue changes flow through existing .fmo sync.
- Needle 3 is text/reasoning; Mirage is vision. AI output is untrusted and never auto-publishes.
- No service-role keys in browser/source control.
- Use verified source evidence; do not fabricate venue/event facts, posters, prices or provider integrations.
- Security protects workflows; it must not be used as a reason to stop building UI, validation, previews, tests or safe read functionality.

## Integration labels
**Connected** = tested end-to-end against a real contract. **Preview** = UI/validation works but no persistence or production side effect. **Awaiting backend contract** = named operation lacks a verified secure contract. **Blocked** = unsafe or incompatible. Never mislabel these states.


## Global venue creation and installed packs
- Add venues anywhere globally through country/geography selection, address search or a world-map pin, including locations not yet represented in the venue dataset.
- All seven venue pack specifications are pre-installed and bundled with Admin Studio; no setup, remote seed or manual upload is required.
- See [Global Add Venue and Pre-installed Pack Requirements](docs/PRODUCT-BUILD-SPEC.md#57-add-a-venue-anywhere-in-the-world) and [UX workflow](docs/ui/admin-studio-ux-design.md#10-global-add-venue--primary-action).

## Owner build decision — full-stack application, not a demo
Build the complete application from scratch as one integrated full-stack product. The owner rejects phases, demos, prototypes, mock dashboards, fixture-only shells and staged read-only handoffs. Follow [the current GLM full-stack build order](docs/implementation/GLM-5.3-build-handoff.md). Earlier phase-based handoffs and roadmap are superseded. The database/security gate remains mandatory for production mutations, but may gate only the affected operation—not the rest of the application.
