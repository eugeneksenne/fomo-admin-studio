# FOMO Mobile Synchronization and .fmo Contract

## Confirmed requirements
- Approved Supabase changes for a downloaded region should reach the existing local .fmo dataset automatically.
- Ordinary venue updates must not force users to delete and redownload a region.
- .fmo is the app data layer; .fmoimg is planned for image/media data.
- Shared brand imagery should be stored once where rights and architecture allow.
- Organic Maps .mwm assets are protected; do not modify without explicit approval.

## Proposed concepts (must verify against app/backend)
Region/dataset ID; schema/contract version; entity type and stable ID; upsert/archive/delete operation only where supported; monotonic cursor/revision; changed-at; checksum; media refs/cache policy; tombstone semantics; minimum client version.

## Required behaviour
Idempotent incremental updates; resume after interruption; gap detection and bounded backfill; duplicate prevention; preserve client-owned state; transactional related changes where needed; handle moves/merges/closures/cancellations; expose sync status/cursor; reconcile missed Realtime notifications through authoritative cursor polling; no full region rebuild for small changes.

## Publish gate
Verify canonical write, sync publication/queue and contract version. Do not claim every client received an update without acknowledgements or measured delivery. Realtime is not guaranteed.

## Implementation gate
Inspect Android repo, live Supabase schema, sync service and .fmo format. This document deliberately does not invent a wire protocol or binary format.
