# Database Security and Migration Gate

## 1. Security boundary

FOMO Admin Studio is a privileged staff application. Hidden navigation and client-side checks are not security controls.

Required architecture:
- Browser receives only public/publishable Supabase key, if direct client access is used.
- Service-role/secret keys remain server-only and never enter browser bundles, logs, source maps, client storage or API responses.
- Privileged mutations pass through authenticated server-side handlers or narrowly scoped database functions.
- Every action checks server-verified staff identity and explicit capability.
- Creator Studio roles, venue ownership, event organizer roles and venue staff assignments do not automatically grant Admin Studio staff permissions.
- Use least privilege and deny-by-default.
- Enforce authorization at database/API boundaries, not only UI.
- Never use user-editable user metadata as authorization source.
- Authenticated session alone is not sufficient authorization.

## 2. Platform staff authorization
Admin Studio uses Supabase Auth for authentication plus a separate protected platform-staff membership and active role assignments. Authorization is independent of Creator Studio, venue claims and venue/event staff. Never treat profiles.is_staff, user-editable metadata, email domain, hidden UI or a URL as sufficient authorization. The role catalogue, capability matrix, geographic/resource scopes, lifecycle and acceptance tests are defined in [Admin Studio Access Control](../security/admin-studio-access-control.md). Implement that as the RBAC source of truth. Resolve authorization server-side for every request and enforce it at the database/API boundary.

## 3. Capability model

Suggested capability families (final matrix requires approval):
- venues.read
- venues.propose_changes
- venues.review_identity
- venues.approve_canonical_fields
- venues.merge_duplicates
- geography.read
- geography.propose_changes
- geography.approve_changes
- pack_rules.read
- pack_rules.configure
- pack_enrichment.read
- pack_enrichment.run
- pack_enrichment.review
- pack_enrichment.bulk_approve
- events.read
- events.review
- events.publish
- staff.manage
- audit.read
- database.schema.read

Role templates are bundles of capabilities. Sensitive operations (staff grants, identity merge, canonical geography change, bulk approval, production publish) require elevated capability and may require a second reviewer.

## 4. RLS and policy requirements

Relevant venue-domain tables surfaced with RLS enabled, but policies require full review before Admin Studio access.

Examples from initial policy inspection:
- venues_read_public allows public reads on public.venues.
- venues_update_claimed permits a claimed venue owner path.
- venues_write_staff uses existing is_staff() helper.
- staff policies combine global staff checks with venue/event owner and inviter paths.
- audit_logs includes a staff read policy and an insert policy whose check expression was true.

These are examples only, not a complete policy audit. Do not assume they are suitable for Admin Studio.

Before privileged writes:
- Inspect every policy's roles, command, USING and WITH CHECK expressions.
- Inspect grants separately from RLS.
- Confirm update paths have required SELECT policy.
- Ensure UPDATE policies use both USING and WITH CHECK to prevent row reassignment.
- Avoid broad authenticated access as substitute for authorization.
- Check views for RLS bypass; use security_invoker=true where supported or keep views in non-exposed schema/revoke access.
- Prefer SECURITY INVOKER functions.
- Any justified SECURITY DEFINER function needs non-exposed schema, fixed safe search_path, explicit auth/capability checks, minimal grants and ownership/execute review.
- Never grant EXECUTE to PUBLIC accidentally on privileged functions.
- Run current Supabase security/performance/health checks after schema changes.

## 5. Initial live security observations

The Supabase issue scan returned warnings including:
- Mutable search_path warnings on multiple public functions.
- Duplicate indexes across multiple existing tables.
- Multiple permissive policies on a large number of tables.
- Extensions pg_trgm and postgis installed in public schema.

These are project-wide findings, not proof each affects the Admin Studio venue module. Triage in context. Do not make broad unrelated production changes as part of Admin Studio.

## 6. Audit requirements

Every privileged action records authenticated actor ID, active role assignment(s), evaluated capability and scope, operation, target type and stable ID, before/after values or safe diff, reason/reviewer note, request/correlation ID, timestamp, source workflow/job ID, and approval/rejection/second-reviewer details where applicable. Role creation, assignment, scope changes, expiry, suspension and revocation are also audited.

Audit history must not be editable by ordinary staff. Do not store secrets, raw auth tokens or unnecessary sensitive personal data in audit metadata.

Use existing audit structures only after checking semantics, immutability, write policies and retention. Determine whether audit_logs, venue_intelligence_audit and domain-specific audit tables serve distinct purposes.

## 7. Migration safety

Every proposed migration includes:
1. Problem statement and existing behavior.
2. Current schema objects affected.
3. Compatibility impact on Android app, Creator Studio, workers and .fmo generation.
4. Forward migration.
5. Backfill strategy and data-quality preconditions.
6. Rollback/forward-fix strategy.
7. Locking, runtime and deployment considerations.
8. RLS/grant/function/trigger changes.
9. Verification SQL and expected results.
10. Monitoring and post-deploy checks.

Prefer additive changes: add nullable columns/new relations first; backfill in bounded restartable batches; use dual-read/dual-write only with explicit retirement plan; switch consumers after compatibility tests; remove obsolete objects only in a separately approved later migration.

Never replace live canonical venues table, regenerate venue UUIDs, drop/recreate venue tables, delete historical/quarantine tables as cleanup, weaken existing RLS globally, publish AI proposals directly, or run destructive SQL without explicit user approval and verified backup/rollback plan.

## 8. Required verification

Before release:
- Schema diff matches reviewed migration.
- Constraints and indexes validate against real data.
- RLS/grants tested as anon, ordinary authenticated user, Creator Studio owner/staff, Admin Studio staff with least privilege, each scoped role, cross-scope denial, expired/revoked staff, self-promotion attempts and elevated reviewer.
- Unauthorized read/write tests fail as expected.
- Authorized operations succeed only for permitted scopes.
- Audit events are generated.
- Job idempotency, retries and exact geographic scope are tested.
- .fmo incremental update/release validated end-to-end.
- Existing mobile app and Creator Studio workflows remain functional.
- Supabase security/performance/health checks rerun and new findings reviewed.

## 9. Gate states

- **BLOCKED:** live schema/functions/policies/dependencies not fully inspected.
- **DESIGN READY:** compatibility map and proposed schema changes reviewed.
- **MIGRATION APPROVED:** explicit human approval for exact migration plan.
- **IMPLEMENTATION READY:** security and verification plan approved.
- **RELEASE READY:** migrations applied and verification passed.

Current state after first read-only inspection: **BLOCKED**. This is intentional; the live database is complex and the first inventory is not yet a complete dependency/security audit.
