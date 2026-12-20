# Venue Owner Claim — End-to-End Product and Implementation Specification

**Status:** Required product specification; implementation must be verified against the live app and Supabase schema before being labelled complete.  
**Scope:** Findlyts Creator Studio venue-owner onboarding and ownership claims. This is separate from Admin Studio staff access, Community Map submissions, Add Venue, event editorial review and Flash Drop redemption.

## 1. Outcome and governing rules

A legitimate owner or authorised representative must be able to find the correct canonical venue, prove control of a registered contact channel, provide ownership/authority evidence when required, track the claim and—only after approval—manage the permitted venue surfaces.

Binding rules:
- Claims may be submitted remotely. Community Map GPS/proximity restrictions do not apply.
- A claim attaches to a canonical physical venue/branch, not merely to a brand, pack, event or similarly named business.
- One venue has one canonical identity. A branch is independently claimable; claiming one branch does not grant control of every branch.
- Contact-channel verification and ownership/authority verification are separate checks. OTP success alone never establishes legal ownership.
- Public venue verification and claim status are independent. A verified public venue can remain unclaimed; an event may be editorially verified/published at an unclaimed venue without implying endorsement or ownership.
- Add Venue is not a claim shortcut. If the venue is missing, the user follows the separate candidate/add-location process; a new candidate must not silently become an owned/claimed venue.
- Flash Drops remain non-claimable remotely. Preserve their separate in-venue redemption rule.
- Creator Studio roles never grant Admin Studio or platform-staff privileges.

## 2. Owner journey and screen sequence

The top-level route remains: **Welcome → Search → Select or Add → Verification Review → Creator Studio**. The claim branch for an existing venue is:

1. **Creator Studio welcome**
   - Explain that the user can manage a venue only after its claim is approved.
   - Primary action: Find my venue.
   - Secondary action: Add a missing venue (separate candidate workflow).
   - Do not imply that selecting a venue grants management access.

2. **Choose venue pack**
   - Select the relevant pre-installed venue pack before searching.
   - Keep the selected pack visible in the header.
   - Hide all-pack chips; search is scoped to the selected pack while still resolving the underlying canonical venue identity.
   - Pack membership is not ownership and must not change the canonical venue ID.

3. **Find and select the venue**
   - Search by venue name and useful location context; show address/locality and branch label to distinguish similarly named venues.
   - Result cards must make branch identity clear and avoid presenting an unverified candidate as a confirmed business.
   - Selecting a result opens a confirmation step showing the canonical venue name, branch, address and map/location summary.
   - Ask the user to confirm this is the exact physical location they represent.
   - If it is the wrong branch, return to results. If no match exists, route to Add a missing venue, not to claim submission.

4. **Registered contact confirmation**
   - Show only masked contact methods already associated with the canonical venue and eligible under the backend's verified-contact policy (for example, masked phone and/or email).
   - Never reveal the full private contact value, permit the claimant to edit it, or expose it through client logs, analytics, URLs or error messages.
   - The claimant chooses one available channel. If no eligible registered contact exists, do not invent one or silently fall back to a claimant-supplied contact; route to the manual evidence/review path.
   - Require an explicit confirmation that the selected masked contact is accessible to the claimant.
   - Permit no more than **three unsuccessful contact-confirmation attempts** in the configured protection window. After the third unsuccessful attempt, block further attempts for **12 hours**. Enforce the limit server-side across devices/sessions; client-side counters are not security controls.
   - Show a clear neutral explanation of the lockout and when retry becomes available. Do not disclose whether a particular unmasked number/email exists.

5. **OTP challenge**
   - Send a short-lived, single-use OTP only to the selected registered contact through the approved server-side messaging provider.
   - Never generate or validate OTPs solely on the client. Never log OTP values or return them in API responses.
   - Store only a secure verifier/hash and challenge metadata; bind the challenge to claimant, venue, channel and claim attempt.
   - Enforce expiry, one-time use, resend throttling, attempt limits, replay prevention and server-side rate limits. Exact OTP lifetime, resend interval and OTP-entry retry thresholds must be configured centrally and documented from the security policy; do not invent client-only values.
   - A successful OTP marks the contact channel as controlled for this claim attempt. It does not approve ownership.
   - If the user cannot access any listed contact, offer the manual review route. Do not let them replace the registered contact and then verify the replacement as proof of ownership.

6. **Authority and supporting evidence**
   - Collect claimant's full name, role/relationship to the venue and a reliable reply contact.
   - Ask whether the claimant is the owner or an authorised representative. For representatives, capture the organisation/owner they represent and the basis of their authority.
   - Request evidence proportionate to risk and local context, using an approved evidence checklist. Examples may include business registration/licence, proof of authority, a business-domain email, an official website/social account control signal, or other independently verifiable documentation.
   - Explain why evidence is requested, accepted formats, privacy/retention handling and that submission does not guarantee approval.
   - Collect only necessary evidence. Restrict access to authorised reviewers; use private storage, short-lived access URLs, malware/type/size validation and retention/deletion policy. Never make identity or ownership documents publicly accessible.
   - Do not require every claimant to upload the same document if an approved lower-friction verification method is sufficient. A high-risk, disputed or inconsistent claim must be escalated for human review.

7. **Review and submit**
   - Show a final summary: venue/branch, selected contact channel (masked), contact verification result, claimant/role, evidence list and declarations.
   - Require the claimant to attest that the information is accurate and that they are authorised to act.
   - Submit idempotently; repeated taps/retries must not create duplicate active claims.
   - Display the claim reference and truthful state: Submitted / Under review. Do not unlock owner controls while pending.
   - Send a receipt through a verified channel without including sensitive evidence or private contact details.

8. **Claim status and follow-up**
   - Provide a persistent Claim status page accessible from Creator Studio entry.
   - Show submitted date, current status, next action (if any), safe reviewer requests and a status/history timeline.
   - States: Draft, Contact verification required, Evidence required, Submitted, Under review, More information requested, Approved, Rejected, Disputed, Withdrawn, Revoked.
   - A request for more information must identify exactly what is needed, why, and a secure submission route.
   - Rejection must provide a policy-safe reason and appeal/resubmission route. Do not expose internal fraud signals or another claimant's private data.
   - A claimant may withdraw a pending claim. Withdrawal is audited and does not erase the audit record.

9. **Approval and Creator Studio activation**
   - Activate venue-owner capabilities only after an authorised approval decision is persisted by the backend.
   - Show the approved venue and exact branch scope, then enter Creator Studio.
   - Owner navigation: Home, Events, Venues, Flash Drops, More.
   - Explain the granted role and permissions. Do not silently grant chain-wide or platform-wide access.
   - If approval is partial or time-limited, clearly show the scope/expiry and restrict actions accordingly.

## 3. Claim and verification state model

Keep at least three independent dimensions:
- **Venue lifecycle/identity verification:** whether the public canonical venue record is verified, active, stale, closed, merged, etc.
- **Claim workflow state:** progress and decision for a specific claimant's claim.
- **Granted access:** active user-to-venue membership, role, scope and status.

Never overload one boolean such as is_verified or is_claimed to represent all three.

Suggested claim transitions (actual persisted enum names must be reconciled with the live schema):
- Draft → Contact verification required → Evidence required or Submitted.
- Submitted → Under review.
- Under review → More information requested → Under review.
- Under review → Approved, Rejected or Disputed.
- Draft / Contact verification required / Evidence required / Submitted → Withdrawn where policy permits.
- Approved access → Suspended or Revoked only through an authorised, reasoned and audited action.
- Rejected claims may be appealed or resubmitted under policy; preserve prior decisions and evidence history.

Invalid transitions must be rejected server-side. Approval must be atomic with creation/activation of the corresponding scoped membership, or safely recoverable through an idempotent transaction/job. A failed permission grant must never display an approved-and-active state to the claimant.

## 4. Competing claims, branches and authorised teams

- Enforce one active ownership claim review lane per canonical venue unless an authorised dispute process explicitly permits parallel submissions.
- A competing claim moves the venue claim into Disputed or an equivalent controlled state; do not automatically transfer ownership to the newest claimant.
- Preserve each claimant's evidence and private details separately. Reviewers must be able to compare evidence without exposing one claimant's documents to another.
- Notify affected claimants through their own verified channels when policy permits, without disclosing competing claimant identity or contact details.
- A claim for one branch grants access only to that branch. Brand-level or multi-branch authority requires explicit evidence and an explicitly scoped approval.
- Support multiple authorised staff members through separate invitations/memberships after an owner or authorised administrator has control. Do not share owner passwords or OTPs.
- Define roles and least-privilege permissions centrally (for example, Owner, Manager, Events Editor, Viewer). The precise role matrix must be explicit before implementation; no role may inherit Admin Studio permissions.
- Membership removal, role changes, ownership transfer and access revocation require re-authentication where appropriate, server-side authorisation and audit history.

## 5. Admin review and governance

Admin Studio reviewers need a dedicated review queue/detail view, even if claims are not a first-class primary navigation area in the initial Admin Studio release.

Reviewer detail must show:
- Canonical venue and branch identity, lifecycle and public verification state.
- Claimant identity/declared role and verified-contact result (never raw OTP).
- Evidence with secure access controls, provenance, upload metadata and review notes.
- Existing active claims/memberships and competing-claim warnings.
- Decision checklist, policy basis, reviewer identity and timestamps.

Reviewer actions:
- Approve with exact venue/branch scope and role.
- Request specific additional information.
- Reject with a reason code and claimant-safe explanation.
- Mark/resolve a dispute with documented basis.
- Suspend/revoke an existing grant only under policy, with reason, actor, timestamp and notification decision.

Require appropriate elevated permission for approval, dispute resolution and revocation. Where practical, sensitive ownership transfers or high-risk disputed approvals should require a second authorised reviewer. No reviewer may silently edit the claimant's evidence or erase decision history.

## 6. Security, privacy and abuse controls

- All claim state changes, contact eligibility checks, OTP dispatch/verification, attempt counters, cooldowns, evidence access and permission grants are enforced by trusted server-side code.
- Apply per-user, per-venue, per-contact and IP/device risk limits where lawful and available. Do not rely on IP alone.
- Use generic responses where needed to prevent venue-contact enumeration. Masked values must not leak through API payloads, telemetry, crash reports or client caches.
- Protect evidence with private object storage, strict MIME/content validation, size limits, malware scanning where available, encryption at rest/in transit, signed short-lived access and audited reviewer access.
- Define retention and deletion schedules for rejected, withdrawn and abandoned claims; preserve legally required audit records without retaining unnecessary document copies indefinitely.
- Use least-privilege RLS and server-side functions. Claimants may read only their own claim and its safe status fields; they may not set approval, verification, membership role or reviewer fields.
- Reviewers can access evidence only with explicit claim-review permissions. Public venue APIs must never expose claimant identity, private contacts, evidence or internal review notes.
- Add CSRF/session protections as applicable, input validation, idempotency keys, transactional writes and structured security logging that excludes secrets.
- Provide accessible recovery when SMS/email delivery fails, without weakening proof requirements.

## 7. Data and backend implementation contract

This document describes required behaviour, not permission to invent database tables or assume undocumented APIs exist.

Before implementation:
1. Inspect the live Supabase schema, migrations, RLS policies, auth model, storage buckets, Edge Functions and existing claim/creator/venue membership entities.
2. Map the workflow onto existing entities where possible. Document any required migration and backward compatibility.
3. Confirm canonical venue and branch foreign keys, claimant identity, contact provenance/verification, evidence storage, claim state, reviewer decisions, membership scope/role and audit references.
4. Confirm that claim state, venue verification and access grants are separate, transactionally consistent concepts.
5. Threat-model contact enumeration, OTP abuse, claim races, duplicate submissions, forged client state, privilege escalation, evidence exposure and competing claims.
6. Test RLS and server-side authorisation as claimant A, claimant B, venue member, reviewer and unauthorised user.
7. Use real provider credentials/configuration only in server-side secrets. Never commit secrets or place them in client builds.

Recommended logical records (names are illustrative, not mandated): claim, claim evidence, contact challenge, review decision, venue membership/grant and append-only audit event. Reuse existing schema if it correctly supports these contracts. Do not create duplicate parallel claim systems.

## 8. Failure and recovery behaviour

- Venue search unavailable: preserve the selected pack and entered search; offer retry. Do not show fake results.
- No registered contact: route to manual evidence review; do not expose or invent contact details.
- Contact attempts exhausted: enforce the 12-hour server-side cooldown and show the retry time.
- OTP expired or delivery failed: allow controlled resend/restart under policy; do not mark contact verified.
- Evidence upload failed: preserve the draft and show which files need retry; do not submit missing required evidence as if attached.
- Duplicate submission/network retry: return the existing claim/reference for the same idempotency key.
- Claim race: lock or safely serialize the venue's active claim decision; surface a dispute/review state rather than overwriting another claim.
- Approval grant failure: keep access inactive and reconcile safely; never show active management access until the grant is confirmed.
- Revocation: remove effective permissions server-side immediately according to policy, invalidate relevant sessions/caches and record the reason.

## 9. Acceptance criteria

The workflow is not complete until tests prove all of the following:
1. An owner can search within a selected pack and select the exact canonical venue/branch.
2. Selecting a venue alone never grants management access.
3. Only eligible registered contact methods are displayed, masked, and no raw private contact leaks to the client.
4. Three unsuccessful contact-confirmation attempts trigger a server-enforced 12-hour cooldown across sessions/devices.
5. OTP is server-generated/dispatched/validated, short-lived, single-use, rate-limited and never logged or exposed.
6. OTP success verifies contact control only; additional ownership/authority review remains possible and is required by risk policy.
7. Claimant can submit evidence securely and receive a claim reference/status.
8. Pending, rejected, disputed, withdrawn and revoked claims cannot use owner-only capabilities.
9. Approval grants only the explicitly approved venue/branch and role.
10. Competing claims cannot silently overwrite one another; dispute handling preserves evidence and history.
11. Multiple staff memberships use individual accounts and least-privilege roles.
12. Claimants cannot approve themselves or modify reviewer, venue-verification or membership-grant fields.
13. RLS, API and storage tests prevent cross-claimant and public access to private evidence/contact details.
14. Every consequential transition and reviewer action is auditable.
15. Public venue verification, event editorial verification, Community Map proximity and Flash Drop redemption remain independent.
16. The flow works on supported mobile and desktop layouts with accessible validation, loading, empty, error and recovery states.
17. End-to-end tests use the real configured backend/provider test environment; no mocked success state is labelled Connected or Complete.

## 10. Implementation status discipline

The repository documentation defines the target contract. It does not prove the feature is implemented. Mark each acceptance criterion as Not implemented, In progress, Verified or Blocked with evidence (migration/policy/function/UI path/test). Do not mark the workflow complete based only on screen presence or a successful happy-path demo.
