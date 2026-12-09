# Venue Pack Enrichment Workbench — Functional Specification

**Requirement:** Admin Studio must enrich venues independently per venue pack. This is a first-class workflow, not merely generic venue refresh with a pack filter.

## 1. Core model
A canonical physical venue has one stable venue ID. Pack memberships are separate records. Each membership owns its pack-specific classification, attributes, required-field checklist, evidence, enrichment status, confidence, last-enriched time, next-due time and review history.

Shared canonical fields (name, address, coordinates, official website, public phone, geography, operating status) remain on the canonical venue and are not duplicated per pack. Pack-specific attributes belong to the relevant membership/profile. If evidence from one pack's run changes a shared field, route the proposal through canonical field review; accepted values become available to all relevant packs.

A venue can be enriched for Nightlife without automatically enriching its Food membership. Memberships can have different completeness and freshness states.

## 2. Admin workflows
- Open Venue Packs → select a pack → Enrichment Workbench.
- Scope by continent/country, province/region, municipality (metropolitan, district or local, as applicable), city/town/locality, sub-locality (including suburb, township, neighbourhood or local equivalent) and optional named venue.
- Municipality is a first-class discovery and enrichment scope, not just a parent label. Admins can select a municipality plus a pack to discover/view eligible venues across its entire area, then drill down into child localities and sub-localities.
- For South Africa, support the correct metro branch or district → local municipality branch. Example for Middelburg: Africa → South Africa → Mpumalanga → Nkangala District Municipality → Steve Tshwete Local Municipality → Middelburg → Mhluzi → Food. Validate this chain against authoritative geography records before using it in production.
- After selecting a city/locality, expose its verified child sub-localities in a searchable hierarchical picker. The admin can select the whole city/locality or one/multiple specific sub-localities. Example: Africa → South Africa → Mpumalanga → Middelburg → Mhluzi → Food.
- Selecting a sub-locality plus a pack returns only live canonical venues whose verified geographic assignment falls within that sub-locality and whose active pack membership matches the selected pack. Show unassigned/ambiguous geography separately; never silently include it in a township-specific batch.
- A municipality-wide scope includes eligible descendants throughout its verified administrative hierarchy; a city-wide scope includes its child sub-localities. The UI must make the selected scope explicit and show counts grouped by municipality/locality/sub-locality before a batch is started. A sub-locality run must not spill into neighbouring areas or silently broaden to the parent city.
- Support selecting a sub-locality without a pack for general venue inspection, and selecting a pack without a sub-locality for city-wide pack work.
- Filter membership rows: not enriched, missing required fields, stale (30+ days), low confidence, conflicting evidence, failed job, awaiting review, verified/complete.
- Select one venue, selected candidates or a geographic batch.
- Preview eligible records, expected source/model operations, rate limits and estimated work before starting.
- Start, pause, resume, cancel and retry jobs where supported.
- Review evidence and proposed changes; approve/edit/reject/request evidence.
- See per-pack progress, field completeness, quality and freshness dashboards.

No hidden auto-publish. A completed run creates proposals; it does not silently overwrite accepted canonical values or publish a pack membership.

## 3. Per-pack enrichment profiles
Each pack defines versioned configuration:
- Required shared canonical fields and pack-specific required fields.
- Optional/recommended attributes.
- Eligible category/subcategory IDs; excluded categories.
- Country-specific category variants and terminology.
- Approved source types/domains/providers and source priority.
- Evidence requirements by field and minimum confidence/review rules.
- Media/image requirements and rights/attribution constraints.
- Validation rules and duplicate/branch checks.
- Refresh interval (default venue enrichment policy: 30 days unless approved pack-specific policy supersedes it).
- Pack-specific QA checklist and acceptance criteria.

Configuration changes are versioned and audited. A job records the exact profile version used. Changing a profile does not retroactively rewrite accepted data without review.

## 4. Pack-specific fields (illustrative; reconcile categories and source availability)
**Nightlife:** venue subtype; verified official social accounts; event-post/source links; music/entertainment offering only when evidenced; operating hours; age/access policy only when officially stated; booking/contact channel; official imagery and rights.

**Food:** food-service subtype; cuisine/menu details only when sourced; dining/takeaway/delivery options; menu URL; reservation/ordering URL; opening hours; public price indicators only from reliable current sources; official food/venue imagery.

**Prep:** service types (hair, barber, nails, makeup, grooming etc.); service/booking URL; verified public contact; service location vs mobile/service-area status; appointment information where published; official portfolio imagery and rights. Retailers, supermarkets and pharmacies remain excluded.

**Travel:** accommodation/operator/service subtype; official booking URL; accommodation type; verified guest/travel services; public amenities only when sourced; check-in/out only if officially published; official imagery and rights.

**Wellness:** facility/service subtype; verified activities/services; official schedule/booking URL; membership/trial information only when sourced; facility amenities and accessibility only when verified; official imagery and rights. Do not infer medical accreditation or health outcomes.

**Attractions:** attraction/public-place subtype; visitor activities; official visitor information URL; access/seasonality/opening information; admission price only when current and sourced; visitor facilities/accessibility only when verified; official imagery and rights. Places of worship are excluded.

**Utilities:** approved utility/service-point subtype; service operator; exact service availability only for approved taxonomy; operating/access hours where sourced; accessibility/availability state; official service information. Utilities is not a catch-all.

Examples are proposed attribute families, not approved production enums. Do not display or persist a field as verified without evidence.

## 5. Sources and AI responsibilities
Use approved official maps/business sources, official venue/operator websites and permitted public source pages. OSM/Overpass is prohibited for FOMO venue discovery. Record source permissions and terms.

Needle 3 performs text extraction/reasoning, structured enrichment proposals, source reconciliation, missing-field analysis and category suggestions. Mirage performs image understanding, object detection, segmentation and structured visual extraction. Do not use Needle 3 as a vision model or treat Mirage as an authority.

For every proposed value retain source reference/URL, provider ID, retrieval time, raw observation, model/version where applicable, confidence, validation result and reviewer decision. AI output is untrusted. No model-to-production direct writes.

## 6. Shared and scoped data rules
- Shared field proposal: enters canonical venue review; acceptance changes the canonical value and is visible across memberships.
- Pack-specific proposal: enters only that pack membership's review.
- Category eligibility change: may add/remove a membership only after pack rule validation and authorised review.
- One venue in multiple packs: separate job and completeness state per membership; shared evidence can be referenced but must satisfy each pack's evidence policy.
- Rejected proposal: preserve decision and reason; do not repeatedly overwrite it without new evidence or explicit re-review.
- Never create a duplicate venue because another pack discovers it.

## 7. Job execution and safety
Jobs are scoped by country/geography/pack and idempotent. Record requester, capability, selected profile version, source list, start/end, counts, errors, retry state and audit correlation ID. Apply provider rate limits and quotas. Support bounded retries and dead-letter/error review. Bulk actions require preview and confirmation. Never silently run all packs or all countries.

## 8. Quality and dashboard metrics
Per pack and geography report eligible memberships; verified/complete, incomplete, stale, disputed, awaiting review and failed counts; required-field completeness; source coverage and evidence freshness; confidence distribution and conflict rate; last successful enrichment and next due distribution; duplicate/incorrect-category/closed-location QA findings.

Separate venue counts from membership counts. A venue belonging to three packs is one venue and three memberships. Never inflate coverage with candidates, duplicates, closed or ineligible records. Existing target remains at least 100 eligible venues per pack per target city/market, subject to quality.

## 9. Permissions and audit
Proposed capabilities: pack_enrichment.read, pack_enrichment.configure, pack_enrichment.run, pack_enrichment.review, pack_enrichment.bulk_approve. Apply server-side checks and database controls. Configuration edits, job starts/cancellations, approvals/rejections and shared canonical field changes are audited. Bulk approval may be restricted to low-risk fields and must never auto-approve ambiguous identity, category, location or operating-status conflicts.

## 10. Acceptance criteria
1. Admin can select any of the seven packs and enrich its memberships independently.
2. Admin can scope work by country and administrative geography down to verified sub-locality, including suburbs and townships; city-wide and sub-locality-only scopes are both supported.
3. The same venue can have distinct enrichment status for different pack memberships.
4. Pack-specific fields and validations are driven by versioned pack profiles.
5. Shared canonical changes are reviewed at canonical level and propagate to memberships.
6. Every accepted field is traceable to evidence and reviewer/model provenance.
7. Needle 3 and Mirage are used for their distinct roles.
8. No AI output silently overwrites canonical or pack data.
9. Per-pack completeness, stale records and 100-venue target coverage are measurable.
10. Jobs are idempotent, auditable, rate-limited and recoverable.
11. Existing 30-day enrichment policy is honoured unless an approved profile defines another interval.
12. Approved canonical changes use existing Supabase/.fmo incremental sync; ordinary venue updates do not require region redownload.
