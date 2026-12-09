# FOMO Admin Studio

Standalone, secure, responsive web operations platform for the FOMO ecosystem.

## Start here
- [Master specification](docs/00-master-specification.md)
- [Module map](docs/product/module-map.md)
- [Global geography](docs/geography/global-geography.md)
- [Canonical venue model](docs/venues/venue-data-model.md)
- [Venue packs](docs/venue-packs/README.md)
- [Event discovery and publishing](docs/events/event-discovery-and-publishing.md)
- [Needle 3 and Mirage](docs/ai/needle3-and-mirage.md)
- [Supabase integration](docs/backend/supabase-integration.md)
- [Structure Gate](docs/implementation/structure-gate.md)

This repository owns Admin Studio and its specifications. The FOMO Android app remains separate. Both use the existing FOMO backend through reviewed contracts.

## Non-negotiable constraints
- Global architecture; South Africa is the initial market.
- Reuse the existing Supabase project after inspecting its actual schema/security.
- Canonical venue identity; many-to-many pack membership.
- Seven packs: Nightlife, Food, Prep, Travel, Wellness, Attractions, Utilities.
- No OSM/Overpass as FOMO venue-discovery sources.
- Do not modify protected Organic Maps .mwm assets without explicit approval.
- Needle 3 is text/reasoning/enrichment, not vision. Mirage is the vision model (stated 22 MB).
- Human review before uncertain or material venue/event publication.
- Webtickets referral/API/affiliate capability is unconfirmed and requires written research.
- No service-role keys in browser code or source control.

## Status labels
Confirmed = binding product decision. Proposed = design pending owner/schema approval. Research required = evidence needed. Blocked = do not implement until resolved.

Read AGENTS.md before coding.
