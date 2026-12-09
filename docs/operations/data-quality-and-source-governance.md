# Data Quality, Source Registry and Governance

## Source registry
Store provider/publisher, source family, official status, domain/provider ID, market scope, allowed content types, access method, terms/licence, attribution, rate limits, secret reference (never secret), last checked, enabled state and owner.

## Evidence
Store source ID/external record ID, candidate entity, field observations/raw value, URL/stable reference, published/retrieved timestamps, permitted snapshot/media reference, retrieval method/collector/model version, confidence, validation state, reviewer decision and reason.

Store only permitted content. Do not archive personal data or entire social feeds without lawful basis and approved retention.

## Quality dimensions
Completeness, correctness, freshness, source authority, geographic precision, category eligibility, duplicate risk, media authenticity/rights, operational status, ticket-link validity.

## Outcomes
Accept, accept with edits, reject, duplicate/link, request evidence, defer, stale, disputed, rights restricted. Preserve enough rejection evidence for audit and prevent repeated ingestion loops.

## Retention
Define retention by source type/jurisdiction. Preserve canonical lineage and required audit records. Expire temporary snapshots when retention ends. Respect deletion requests and source terms without erasing legally required audit evidence.
