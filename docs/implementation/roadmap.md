# Full-Stack Product Delivery Standard

This is not a phased roadmap. The owner has explicitly rejected phase-based demos, prototypes, shells and milestone handoffs. Build the complete Admin Studio as one integrated full-stack application.

## Complete product scope

Deliver the whole product in this repository:
- Authentication, session handling, protected routing and server-side authorization.
- Global geography and Add Venue anywhere worldwide.
- Seven pre-installed venue pack definitions bundled with the application.
- Venue exploration, discovery, duplicate handling, multi-pack classification, enrichment, evidence review and authorised canonical updates.
- Event exploration, global discovery, manual creation, source extraction, poster/evidence review, location matching, duplicate handling and authorised publishing.
- Source connectors, Needle 3 and Mirage orchestration, jobs/workers, audit, operational health and .fmo incremental publishing integration.
- Responsive, user-friendly desktop and mobile UI.
- Automated quality, security and integration tests plus production deployment instructions.

## Build and integration approach

Build all layers as one integrated product: web client, server/API, typed data layer, Supabase Auth integration, background processing, provider adapters, audit and deployment. Use the existing Findlyts Supabase project as the canonical backend.

Do not create fake data, fake progress, demo states, inert controls or simulated success. Test fixtures belong only in automated tests. If an external provider needs credentials or approval, complete its adapter and configuration path and state the exact dependency.

The database/security gate remains in force for production mutations. Inspect live schema and authorization before activating privileged writes. Do not bypass RLS, expose service-role keys, guess schema or run unapproved migrations. A missing approval may gate that exact operation only; it must not turn the application into a demo or stop unrelated full-stack implementation.

## Definition of done

The product is complete only when it runs from a clean checkout, uses real authentication and verified backend integrations, provides the full venue and event journeys, loads all seven packs offline after installation, passes lint/typecheck/unit/integration/security tests and production build, and has real desktop/mobile screenshots and deployment instructions.

Report only genuine remaining external dependencies or owner approvals. Do not report a phase as a deliverable.
