# Database Specification

**Status:** Mandatory pre-implementation gate  
**System of record:** Existing FOMO Supabase project  
**Admin client:** FOMO Admin Studio  
**Last live inspection:** 2026-12-09  
**Project ref:** mcunpkwlenpcewaovrqu (findlyts, EU Central, PostgreSQL 17)

## Purpose

This directory defines how GLM 5.3 must inspect and safely extend the existing FOMO database before implementing the Live Venue Data Explorer or any privileged data-management module.

FOMO Admin Studio is a control plane over the existing production database. It must not create a second venue database, shadow source of truth, or independent venue identity system.

## Mandatory reading order

1. live-supabase-inventory.md — inspected production structures.
2. venue-domain-data-model.md — existing model, gaps, and target logical model.
3. security-and-migration-gate.md — access controls, release gates, and migration safety.

## Non-negotiable implementation gate

GLM 5.3 MUST NOT implement venue CRUD, enrichment writes, pack membership management, geography editing, or production publishing until all of the following are complete:

- Re-inspect the live Supabase schema; this snapshot is not a substitute for fresh inspection.
- Inspect current migrations, triggers, functions/RPCs, views, indexes, constraints, grants, RLS policies, Realtime publication membership, and storage buckets/policies relevant to the selected feature.
- Map every existing consumer dependency, including Android app, .fmo package generation/sync, Creator Studio, venue claims, event publishing, business/lobby workflows, and background workers.
- Produce a field-level compatibility map from live schema to proposed Admin Studio workflows.
- Classify existing tables/functions as authoritative, legacy, staging, archive, quarantine, or read-only.
- Propose additive, reversible migrations wherever possible. No destructive migration or backfill without explicit review and backup/rollback plan.
- Define and test server-side authorization for every read and write.
- Verify no service-role or secret key reaches browser/client code.
- Obtain human approval of the database design and migration plan before implementation.

A conceptual data model elsewhere is not permission to invent table names or columns.

## Source-of-truth rules

- Existing Supabase is authoritative for canonical live venue data.
- Existing canonical venue UUIDs must remain stable.
- Do not create a duplicate venue row merely because it qualifies for another pack.
- Pack qualification and enrichment state must remain independently addressable per pack.
- Geography must use stable canonical geography IDs and verified parent relationships; free-text labels are insufficient for scoped jobs.
- Candidate observations, source evidence, proposed values, approved values, and published values must remain distinguishable.
- AI output is a proposal, never an automatic production write.
- Approved canonical updates must continue through the existing .fmo incremental update/release protocol. Do not require users to delete and redownload a region.
- Preserve protected .mwm map assets.

## Scope

The database workbench must support live venue browsing, municipality/locality/sub-locality scoping, independent seven-pack classification and enrichment review, candidate/source/evidence inspection, proposed field changes and approval, duplicate resolution, audit history, job monitoring, and safe publication to existing app data pipelines.

## Status vocabulary

- **Observed live structure:** directly inspected in Supabase.
- **Logical target:** desired behavior and entity boundaries.
- **Proposed schema change:** requires design review and migration approval.
- **Unknown / not inspected:** must be resolved before implementation.

Do not describe a proposed entity as an existing production table.
