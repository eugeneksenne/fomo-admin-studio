# Structure Gate — Mandatory Before Coding

GLM 5 must complete this gate before building screens or changing the backend.

## A. Repository inspection
Read all specs; inspect this repository, official FOMO docs and relevant mobile contracts. Propose source tree, framework/runtime and module boundaries. Do not modify mobile repository.

## B. Backend discovery (read-only)
Inventory actual schemas, tables, views, enums, indexes, triggers, functions, RLS, Realtime publications, storage and migrations. Map venues, geography, events, users, creators, claims, packs and sync. Identify security findings. No migrations during discovery.

## C. Contracts
Produce ERD from actual schema; API matrix with actor/capability/input/output/side effects/audit; map mobile-facing changes to .fmo; define compatibility and versioning. Clearly label proposed schema changes.

## D. Workflows
Walk through geography import; venue discovery/dedupe/verification/pack membership; 30-day enrichment; province/region event discovery; social event extraction; official poster verification; claimed/unclaimed/public-place event publishing; Webtickets research; creator claim review; staff access/audit.

## E. Security/operations
Threat model, capability matrix, RLS/privileged function plan, secret handling, audit, job idempotency/retries, backup, monitoring and rollback.

## F. Implementation proposal
Submit framework rationale, complete source tree, dependency/licence review, DB/API/UI inventories, tests, deployment, risks and unresolved decisions.

Pass criteria: owner approves architecture, schema mapping, security plan and sequence. Until then no full implementation, production migrations, privileged operations or live publishing.
