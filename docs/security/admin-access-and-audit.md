# Admin Access Control, Roles and Audit

## Principle
Granular platform-staff capabilities are separate from Creator Studio roles. Least privilege. Roles bundle capabilities; capability is the enforcement unit.

## Proposed role bundles (owner approval required)
- Super Admin: full platform administration and staff/security management.
- Operations Admin: operational modules, not staff security/secrets.
- Venue Manager: geography, venues, packs.
- Event Manager: discovery, review and publishing.
- Ticketing Manager: ticket configuration/reconciliation when enabled.
- Moderator: scoped moderation.
- Data Quality Analyst: read-only source/coverage/quality.
- Support Agent: narrow support tools, no unrestricted private data.

## Capability examples
geography.read/import/manage; venues.read/create_candidate/verify/update/merge; packs.read/manage/membership_review; sources.read/manage; discovery.run/review; events.read/create/review/publish/cancel; ticketing.read/manage/reconcile; claims.read/review/decide; moderation.read/act; advertising.read/manage; staff.read/invite/assign_capabilities/revoke; audit.read; system.read/configure.

Stable centrally defined keys. Avoid wildcard grants for ordinary roles.

## Enforcement
Authenticate every request; resolve capabilities from trusted records; check server-side for every action; enforce RLS or narrow privileged functions; prevent profile self-promotion; re-auth/confirmation for sensitive actions where supported; separate duties for sensitive operations; review access periodically.

## Audit
Append-only for ordinary admins. Record actor, action, target type/ID, timestamp, reason, safe before/after diff, source/job, correlation ID, outcome and approval context. Never store secrets or unnecessary personal data.

## High-impact
Require confirmation and reason for publish/unpublish/cancel, merge/split, claim decisions, staff permission changes, source configuration, bulk changes and destructive operations. Soft-delete/archive by default. Hard delete requires separate procedure and cannot erase audit.
No production privileged access until live RLS, SECURITY DEFINER, profile self-promotion and privileged function findings are remediated and verified.
