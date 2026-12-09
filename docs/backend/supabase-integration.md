# Supabase Integration and Backend Contract

Existing FOMO Supabase is the intended shared backend. Actual schema, deployed migrations and security posture must be inspected before implementation.

## Discovery
Inventory schemas, tables, views, enums, indexes, triggers, functions, RLS policies, Realtime publications, storage buckets and migration history. Map existing venue, geography, event, user, creator, claim, pack and sync entities. Do not assume documented concepts exist as live tables.

## Principles
Reuse the existing project; no second production system of record. Inspect before proposing schema changes. Keep admin-only code in this repo and canonical records in existing backend. Typed contracts must derive from actual schema.

## Auth
Use existing Supabase Auth configuration. Admin access requires trusted platform-staff authorisation/capabilities. Normal users, venue owners, DJs and artists cannot become staff by editing profile/user metadata.

## Browser/server split
Browser: public Supabase URL and anon/publishable key only; user-scoped session; RLS-protected operations.
Server: validate session; resolve staff capabilities from trusted records; validate inputs/invariants; call narrowly scoped functions/APIs; re-check capability on every privileged request; audit outcome. No service-role key in browser bundle.

## Realtime
Use only for supported data changes and authorised channels. Never broadcast private user, staff, claim or moderation data publicly. Define event payload/version and reconnection. Realtime is notification, not authoritative guaranteed delivery.

## Background jobs
Discovery, enrichment, media and imports need job ID/requester/scope/capability; idempotency key; status/progress; retry/dead-letter; rate limit/cancel; provenance; logs. Redis/Railway only after confirming existing service deployment/ownership.

## Security blockers
Prior review flagged SECURITY DEFINER function safety/search_path, RLS completeness/bypass, profile self-promotion, privileged function exposure, public-place/provenance schema gaps, hard-delete protection and Needle 3 provider/manifest/sync/geographic integration blockers. Verify against live project and remediate before privileged production access.

## Contract changes
Mobile-facing change requires version, reason, backwards compatibility, migration, rollout, minimum app version, rollback and .fmo/Reatime consequences. No migration without reviewed SQL, staging and owner approval.

## Secrets
Document variable names, never values. Separate local/staging/production. Rotate exposed credentials. Never log tokens/secrets.
