# Admin Studio Access Control Specification

Status: mandatory product/security requirement. Physical schema remains subject to the Database Structure Gate.

## 1. Trust boundary

Admin Studio is staff-only and has an independent role-based access control (RBAC) system.

- Supabase Auth authenticates the person. A separate protected platform-staff membership authorizes Admin Studio access.
- Consumer profile fields, user-editable metadata, email domain, venue claims and Creator Studio roles are never authorization sources.
- Creator Studio venue owner, manager, promoter, DJ, artist, ticket scanner and door staff assignments do not grant Admin Studio access.
- No self-registration into staff access. Membership and grants are invitation/approval controlled.
- Deny by default. Hidden navigation is not a security control.
- Every privileged server request and database operation checks identity, active membership, capability, target resource and scope.
- A staff member may hold multiple roles. Effective permissions are the union of explicitly assigned capabilities, bounded by each assignment's scope. Suspension, revocation and explicit restrictions take precedence.

## 2. Role catalogue

These are role templates, not hard-coded UI personas. Every assignment must specify scope; none except explicitly approved Super User assignments is inherently global.

| Role | Responsibility | Default authority |
|---|---|---|
| Super User | Platform governance, staff access and critical settings | Global, full administrative authority; strongest authentication and second-person controls |
| Platform Admin | Day-to-day platform operations | Approved modules and assigned market/global scope; cannot grant Super User or change foundational security controls by default |
| Geography Manager | Geographic hierarchy, boundaries, aliases and locality mappings | Assigned countries/regions; propose changes, separately approve high-impact canonical changes |
| Venue Manager | Canonical venue quality, identity, duplicates and claim oversight | Assigned geography; only explicitly granted review/approval actions |
| Pack & Enrichment Manager | Pack rules, enrichment jobs, membership review and coverage | Assigned packs and geography; bulk approval requires explicit capability |
| Event Manager / Publisher | Discover, review, correct and publish verified public events | Assigned geography/categories; no venue impersonation or ownership claim |
| Moderator | Reports and approved content/account moderation | Assigned queues and action classes; no staff administration |
| Support Agent | Support cases and minimum necessary account/venue/event context | Assigned support queue; no unrestricted sensitive data or publishing |
| Read-only Analyst | Dashboards, operational metrics and approved datasets | Explicit read-only modules and geographic scope; export separately granted |
| Security Auditor | Staff access, security events and audit history | Read-only security/audit scope; cannot alter audited records or grant access |

Launch may use a subset, but must not collapse staff authorization into one global is_staff boolean. Adding a module must not silently broaden existing roles.

### Owner-level Super User bootstrap

The platform owner-designated initial account uses the **Super User** role. It is the highest platform-owner authorization tier with global platform scope. It must be provisioned only through a controlled server-side bootstrap bound to the owner's verified Supabase Auth UUID. Never infer the owner from email domain, display name, consumer profile metadata, venue ownership or client-supplied claims. If the verified UUID or safe authorization infrastructure is unavailable, leave provisioning pending rather than granting the role to another account.

Super User grants and critical security changes require a second distinct approver or a documented emergency process with immutable audit and retrospective review. Super User cannot bypass authentication, authorization enforcement, audit, database gates or migration approval. Require strong authentication and fresh re-authentication for high-risk actions before production activation. Use a stable internal role identifier such as `super_user`; do not retain the former "Super Admin" label in UI.

## 3. Granular capability catalogue

Capability identifiers are stable, versioned action identifiers. Each definition must specify resource types, risk tier and approval requirements.

- dashboard.read
- geography.read, geography.propose, geography.approve, geography.import
- venues.read, venues.propose, venues.review, venues.approve_fields, venues.merge, venues.archive
- packs.read, packs.configure_rules, packs.manage_memberships
- enrichment.read, enrichment.run, enrichment.review, enrichment.approve, enrichment.bulk_approve
- sources.read, sources.configure
- events.read, events.discover, events.review, events.edit, events.publish, events.unpublish
- tickets.read, tickets.configure, tickets.reconcile, tickets.refund (only if a future approved workflow exists)
- claims.read, claims.review, claims.resolve
- moderation.read, moderation.action
- advertising.read, advertising.manage
- staff.read, staff.invite, staff.assign_roles, staff.change_scope, staff.suspend, staff.revoke
- audit.read, audit.export
- system.health.read, system.integrations.manage
- database.schema.read (restricted to approved technical/security personnel; never implies schema-write permission)

Avoid wildcard grants for ordinary staff. Capabilities are evaluated per action, not just per page.

## 4. Scope model

Each role assignment has two independent scope dimensions:

1. Geographic: global; continent; country; province/state/region; district/municipality; locality/city/town; sub-locality (suburb/township/neighbourhood); or verified descendants.
2. Operational/resource: modules, venue packs, queues, event categories, source groups or explicitly assigned resource IDs.

Examples:
- Mpumalanga Venue Manager can manage venue proposals in Mpumalanga, not Gauteng.
- Middelburg Food Enrichment Operator can run/review Food enrichment for verified Middelburg descendants, not Nightlife memberships or other towns.
- Gauteng Event Publisher can publish verified events in Gauteng but cannot grant staff roles.
- Security Auditor can inspect access/audit history but cannot publish events or change venue records.

Use canonical geography IDs and verified parent-child relationships, never free-text names or client-supplied labels. Ambiguous/unmapped geography must not broaden scope. Check resource IDs server-side.

## 5. Staff lifecycle and administration

Staff & Security must support invitations, acceptance, multiple role assignments, module/resource and geographic scopes, start/expiry dates, grantor, approver, reason, review date, effective-permission explanation, access review, suspension, immediate revocation, expiry and reinstatement through a fresh authorized grant.

No self-invitation, self-approval, self-promotion or self-grant. Super User grants, changes to Super User, global Platform Admin grants and designated critical security changes require a second distinct authorized approver. Revocation must take effect on the next authorization check and invalidate/reject active privileged operations where technically possible. Keep at least two independently controlled Super User accounts for continuity.

## 6. Separation of duties

- Admin Studio staff administration is separate from Creator Studio team administration.
- Staff may publish independently verified public events as FOMO staff without claiming or impersonating a venue. Creator-submitted events retain the venue-consent workflow.
- Needle 3, Mirage and GLM may prepare proposals/evidence but cannot grant access, approve their own output or write directly to production canonical data.
- Canonical identity merges, geography hierarchy changes, pack-rule changes, bulk approvals, event publishing/unpublishing and destructive moderation require explicit capabilities and second-person review where configured.
- Database schema changes remain outside ordinary role templates and require the separate migration approval gate.

## 7. Authorization decision

For every request, server-side authorization must verify: valid Supabase Auth session and stable user ID; active platform-staff membership; active, unexpired assignment(s); exact capability; target resource and geographic scope; required approval and separation-of-duties rules; current account/session risk controls. Any failure means deny.

Do not trust browser-supplied role, capability or scope claims. Resolve them from protected server-side records or a signed short-lived authorization context with a revocation strategy.

## 8. Audit

Audit every invitation, acceptance, role/template/capability change, scope change, approval, expiry, suspension, revocation, failed privileged access, sensitive read/export and privileged mutation. Record actor, subject, assignment, capability, scope, action, target, safe before/after diff, reason, approver, timestamp and correlation ID. Ordinary staff cannot edit/delete audit history.

## 9. Logical data model and implementation gate

Logical concepts required (names illustrative; inspect live schema/migrations before selecting physical names):
- platform-staff membership linked to auth.users stable UUID;
- role template and versioned capability definitions;
- role-to-capability mapping;
- staff role assignment with status, grantor, approver, validity interval and reason;
- geographic and resource/module scope for each assignment;
- immutable access/security audit events.

Do not assume these tables exist or create them before the Database Structure Gate is complete. Do not casually repurpose public.staff or profiles.is_staff: the initial inspection indicates existing staff records relate to venue/event workflows and is_staff() is used in current policies. Trace all consumers and policies first.

Before enabling staff access, remediate the profile self-promotion/global-boolean authorization risk and review RLS, grants, functions, triggers and service-role paths. Test anon, ordinary users, Creator Studio owners/staff, every Admin Studio role, cross-geography denial, expired/revoked access, self-grant attempts and second-approver controls.

## 10. Acceptance criteria

- A non-staff authenticated user cannot access Admin Studio APIs or staff-only data.
- Creator Studio roles and venue ownership never grant Admin Studio access.
- Staff can hold multiple roles with different scopes and expiries.
- Access outside assigned country/province/municipality/locality/sub-locality, pack or resource is denied.
- Removing one assignment removes only its capabilities unless another active assignment independently grants them.
- Revocation takes effect promptly.
- Staff cannot grant themselves access or approve their own high-risk grants.
- AI agents cannot assign roles, approve their own proposals or bypass human review.
- Access management and privileged actions are auditable and audit history is tamper-resistant.
- UI, server and database enforcement produce consistent allow/deny decisions.

## 11. Launch decisions still required

Confirm initial staff roster, which templates are needed on day one, MFA/passkey requirements for Super User/Platform Admin, exact second-approver policy and whether support/audit exports are enabled. These configuration decisions do not weaken the baseline security requirements.
