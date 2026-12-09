# Implementation Roadmap

## Phase 0 — Specification/discovery
Read specs; inspect mobile/docs repos; read-only Supabase inventory; complete Structure Gate; approve ERD, contracts, capability matrix and security plan.
Exit: owner-approved architecture, no unresolved critical security blockers.

## Phase 1 — Secure foundation
Scaffold standalone web app; auth shell; staff capability resolution; navigation/layout/design tokens; audit foundation; server guards; lint/typecheck/tests/build.
Exit: secure shell; unauthorised users cannot access privileged modules.

## Phase 2 — Geography and venues
Country/admin-level management; geography import preview/validation; canonical venue search/detail; candidate intake/dedup/review; pack membership/coverage; 30-day enrichment.
Exit: auditable verified test market.

## Phase 3 — Discovery and AI
Source registry; controlled discovery jobs; Needle 3 text extraction/enrichment; Mirage image analysis; evidence/confidence/human review.
Exit: AI never writes directly to canonical production records without approval.

## Phase 4 — Events
Province/region discovery; social/official/ticket-provider candidate ingestion; poster extraction/verification; event review/correction/publish; unclaimed venue/public-place support.
Exit: staging end-to-end event publishing and mobile contract validation.

## Phase 5 — Creator and ticketing
Venue-owner claim review; creator oversight; Webtickets research outcome and permitted link handling. FOMO-native ticketing only after separate approved specification.
Exit: provider capabilities and legal/commercial rights verified.

## Phase 6 — Operations and release
Monitoring, alerts, backups/recovery, access review, audit export, staging acceptance, production rollback rehearsal, staff training.
Do not skip phases because an AI agent can generate code quickly.
