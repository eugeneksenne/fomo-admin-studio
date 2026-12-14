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

## 5A. Venue address geocoding (Geoapify)

Geoapify is the approved address-to-coordinate provider for two narrowly scoped workflows:

1. **Findlyts public Add Venue:** when a person submits a venue with an address and usable GPS coordinates are needed, use the authenticated Geoapify API through the backend.
2. **Admin Studio venue dataset enrichment:** use the no-key Geoapify Geocoding Playground as the operator-assisted primary method to conserve authenticated API quota. Use the authenticated API only as a fallback when the Playground workflow cannot be completed.

Do not call Geoapify for Discover, Map browsing, navigation, Plan Wizard, user profiles, ordinary location tracking, event-only location lookup, autocomplete, or general address search. Do not geocode records merely because they are viewed or included in an unrelated enrichment run.

### Admin Studio primary method: Playground + clipboard import
The enrichment workbench's **Add Venue / Location** action must launch the official Geoapify Geocoding Playground with the current venue address prefilled. Construct the link by URL-encoding the complete address in the Playground's `query` parameter and retaining its full-search mode:

`https://apidocs.geoapify.com/playground/geocoding/?searchType=full&query={URL_ENCODED_ADDRESS}#geocoding`

The interaction is operator-assisted:
1. Admin enters or confirms the venue address in Admin Studio and selects **Add Venue / Location** (or the explicit **Open Geoapify Playground** action in the geocoding step).
2. Open the Playground in a new tab/window with the address prefilled. Do not submit the external form, simulate clicks, inject scripts, scrape its DOM, or automate the Playground's Search button.
3. The operator presses the Playground's own **Search** button and reviews the returned result.
4. The operator presses the Playground result panel's **Copy** button. The copied payload is expected to be the JSON result; treat clipboard contents as untrusted input and validate its actual format rather than relying on the button's HTML alone.
5. The operator returns to Admin Studio and selects **Import copied result**. Use the browser Clipboard API only after a direct user gesture and handle denied/unavailable clipboard permissions. Also provide a paste-into-text-area fallback so the operator can paste the copied JSON manually.
6. Parse the JSON, show a readable result preview (formatted address, result type, house number, coordinates, confidence, match type and datasource), validate it, and let the operator confirm import. Never save merely because text was pasted or copied.
7. Store the raw imported observation and provenance, then create a coordinate proposal for the existing review/approval flow. Do not silently overwrite accepted canonical coordinates.

The Playground link is an external manual workflow, not an API integration. Do not assume the external page exposes a supported callback, postMessage contract, DOM selector, or clipboard format until verified. The HTML class `copy-button` identifies the visible control but is not a stable integration API. If clipboard access is blocked, the manual paste fallback must remain available.

### API fallback for Admin Studio enrichment
- Offer **Use Geoapify API instead** when the Playground cannot load, search, copy, import, parse, or return a usable result, or when an authorised operator explicitly chooses the fallback.
- The API fallback must call `GET https://api.geoapify.com/v1/geocode/search` through the authorised server-side geocoding adapter, with the address in `text`, `format=json`, and the server-side `GEOAPIFY_API_KEY`.
- Do not automatically call the API merely because the operator has not yet completed the Playground steps. Require an explicit fallback action (or a separately approved, auditable fallback policy) to avoid unexpected quota consumption.
- Display the reason for fallback and confirm that an authenticated API request will be used. Record the fallback reason and API usage.
- The Playground is still a Geoapify service. This fallback only helps when the Playground UI/manual transfer path fails while the underlying geocoding service/API remains available. If Geoapify's geocoding service itself is unavailable, leave coordinates unresolved and allow manual map-pin placement/correction; do not imply that the API can overcome a provider-wide outage.
- The Playground's no-key interactive access must be used only within its published terms and intended usage. Do not automate or repurpose an undocumented demo endpoint for bulk/background requests. For bulk jobs, use bounded operator-assisted Playground lookups or the authenticated API fallback with quota preview and rate limits.

### Needle 3 integration with Geoapify

Needle 3 venue enrichment must use Geoapify as the approved source of geospatial observations when eligible address/coordinate fields need enrichment. Needle 3 is the reasoning and reconciliation layer; Geoapify is the geocoding/address-component provider. The orchestrator—not the model—calls the server-side adapter.

- Trigger only when coordinates/address geography are missing, invalid, inconsistent or explicitly selected for re-geocoding. Do not call Geoapify for every Needle 3 run, and do not spend credits when valid coordinates or a valid cached result already exist.
- Needle 3 prepares and normalises the address query with country/geography context while preserving the original submitted/source address. It may consume a previously imported Playground JSON observation without an authenticated API request.
- For individual operator-assisted Admin Studio enrichment, Playground remains primary. Needle 3 must not automate the Playground or pretend it can read its clipboard; it processes the imported result after the operator completes the flow.
- If the Playground/import path fails, an operator may explicitly approve the single-address API fallback. For unattended or large-scale AI enrichment, use an explicitly initiated, quota-previewed Geoapify batch job; no silent per-record API calls from Needle 3.
- Every approved API/batch request is executed by the shared server-side Geoapify adapter and quota guard. Needle 3 never receives GEOAPIFY_API_KEY, calls Geoapify directly, bypasses rate limits or changes the daily reserve.
- Return the raw provider observation to the AI pipeline. Needle 3 can map returned address components into proposed geography fields, reconcile them against other evidence and explain conflicts. Deterministic code validates coordinate ranges, country/geography consistency, precision and required schema; model confidence cannot override failed validation.
- Geoapify-derived fields are limited to returned geospatial/address observations. Do not treat Geoapify as evidence of business existence, identity, pack eligibility, services, hours, contact details, official URLs or event facts.
- Store raw Geoapify response, Needle 3 interpretation, deterministic validation and accepted canonical values as distinct records/states. Create field-level proposals only; human review remains mandatory for ambiguous/coarse/conflicting location results.
- Preserve method provenance (playground_clipboard, api, api_batch), model/prompt version, provider place ID, datasource attribution/license, query, timestamp and job correlation ID.

See [Needle 3 and Mirage AI architecture](../ai/needle3-and-mirage.md#geoapify-integration-in-needle-3-venue-enrichment).
### Findlyts public Add Venue: authenticated API
- Public app submissions must not depend on a human opening the Playground, copying JSON or granting clipboard access.
- Call the authenticated API through the backend only when an address is supplied and usable coordinates are not already provided.
- Keep `GEOAPIFY_API_KEY` server-side. Never expose it to Android/browser code, return it in responses, hardcode it, or commit `.env`.
- The key is already supplied through the deployment's existing `.env` configuration. Read it through the server configuration/secrets layer; do not create a second credential source.
- All requests must pass through the authorised backend/service layer. Keep the provider behind a small geocoding adapter so venue workflows do not depend on Geoapify response shapes.

### Geoapify plan quota, rate limiting and batch strategy

The currently selected Geoapify Free plan allowance is **3,000 credits per day** and **up to 5 requests per second**. Treat these as provider plan limits, not a guaranteed dedicated allowance for Admin Studio: Geoapify states that free-project usage under the same account shares the account quota. Do not assume that creating additional projects or API keys increases the allowance. Re-check the account's current plan and provider documentation before implementation or any plan change.

Usage accounting:
- A standard single-address Geocoding API request costs **1 credit**; therefore 3,000 credits/day is nominally up to 3,000 single geocoding requests before other account usage and provider-side limits.
- Batch geocoding is a separate asynchronous workflow. Geoapify's published pricing describes **0.5 credit per address**, plus job-creation and result-retrieval overhead. The published tutorial describes batches of up to 1,000 addresses; verify current endpoint limits, response polling costs and terms against the live API documentation before implementation.
- Do not count Playground-assisted manual lookups as authenticated API credits unless Geoapify's current plan documentation says otherwise. Track them separately from authenticated API usage.
- The daily allowance is shared across all projects/keys in the same account. Admin Studio must not assume it owns the full quota; other Findlyts services or projects may consume it.

Central quota guard:
- Route every authenticated Geoapify request (public Add Venue, Admin Studio fallback and any approved batch job) through one server-side rate/quota guard and usage ledger.
- Enforce a configurable application-wide rate ceiling below the provider's 5 RPS maximum. Use **4 RPS as the initial operational default**, with a shared token bucket/leaky-bucket limiter across all workers and app instances; never let each worker independently use the full rate.
- Track daily credits, request count, endpoint/method, project/account scope where known, initiator, purpose, correlation/job ID, result and timestamp. Reconcile estimated usage against provider account usage when an authoritative usage source is available; label estimates as estimates.
- Make a configurable daily reserve for interactive public Add Venue requests. A **20% reserve is an initial suggested default**, not a fixed provider rule; expose it as configuration and tune it using actual public demand. Admin batch/fallback jobs must not consume the protected reserve.
- Before an API fallback or batch starts, show estimated requests and credits, remaining estimated budget, protected reserve and the effect on public capacity. Require explicit operator confirmation for quota-consuming Admin Studio fallback/batch work.
- Give interactive public Add Venue requests priority over background Admin Studio work. Pause/defer low-priority jobs when the remaining budget reaches the configured reserve or when usage cannot be reliably estimated.
- Cache successful geocoding results by normalised address + country. Skip valid existing coordinates by default and reuse valid cached observations where address identity is unchanged.

Failure and recovery:
- Handle HTTP 429 and quota exhaustion as controlled states: stop or pause the affected job, record the provider response safely, and do not spin on retries.
- For transient throttling/network errors, use bounded exponential backoff with jitter and respect provider retry guidance/headers when present. Do not retry permanent invalid-address responses as if they were transient.
- If quota is exhausted, defer Admin Studio jobs until the next quota window or an authorised plan adjustment; public Add Venue must fail gracefully with coordinates unresolved and allow manual pin placement. Never fabricate coordinates.
- Show quota state as available/estimated, warning, reserve-protected, exhausted or unknown. Unknown must not be displayed as zero usage or as guaranteed capacity.

Batch enrichment policy:
- Keep the Playground-first/manual-import method as the default Admin Studio path for individual operator-assisted address resolution.
- For large eligible datasets, offer an explicit **Batch geocode** job using Geoapify's authenticated batch endpoint only after previewing the exact number of addresses, estimated credits including job/result overhead, batch size, expected duration and public reserve impact.
- Batch is an API-consuming operation, not a hidden automatic fallback. Require explicit operator initiation and permission. Keep batches bounded (up to the currently documented provider maximum, verified at implementation), resumable where endpoint semantics allow, idempotent, and checkpointed.
- Do not use the Playground's undocumented/demo internals for bulk or background processing. Keep standard API fallback and batch geocoding as distinct methods in the UI, audit and metrics.

Official provider references (revalidate before implementation):
- [Geoapify pricing](https://www.geoapify.com/pricing/) — plan allowance and request limits.
- [Geoapify pricing details](https://www.geoapify.com/pricing-details/) — per-request and batch credit accounting.
- [Geoapify Geocoding API documentation](https://apidocs.geoapify.com/docs/geocoding/) — request contract and current limits.
- [Geoapify batch geocoding tutorial](https://www.geoapify.com/tutorial/geocoding-python/) — batch workflow example and published batch sizing.

### Request eligibility, quota protection and idempotency
- Dataset enrichment: select only eligible canonical venues with missing/invalid coordinates, plus records explicitly selected for re-geocoding by an authorised operator.
- Skip records with valid coordinates by default. Do not spend requests to refresh already-valid coordinates during ordinary 30-day content enrichment.
- Normalise the address and country context before lookup; preserve the user's/source-provided original address unchanged.
- Cache successful lookups using a stable normalised-address + country key. Reuse a cached result where appropriate; invalidate/re-run only when the address materially changes or an authorised re-geocode is requested.
- Before any API fallback batch, preview eligible records, expected API requests and estimated quota use. Jobs must be idempotent, bounded, resumable and subject to plan quotas/rate limits. Do not use unbounded parallel requests.
- Track Playground imports, single-request API fallbacks and API batch jobs separately. Dashboard counters must distinguish Playground-assisted results, API requests/credits (estimated and reconciled where possible), batch address count and overhead, skipped records, failures and unresolved records. Usage accounting belongs in a provider-usage/job ledger, not in the canonical venue row.

### Result validation and review
- Parse the `results[]` response and retain the returned formatted address, address components, `lat`, `lon`, `result_type`, `rank.confidence`, confidence levels, `rank.match_type`, datasource attribution/license and `place_id` where supplied.
- Validate latitude/longitude ranges, non-empty result set, country consistency and compatibility with the selected geography. Store latitude from `lat` and longitude from `lon`; do not reverse them.
- Distinguish building, street, suburb/locality and city-level results. A city-level or otherwise coarse match must never be represented as an exact street/building coordinate.
- Apply the same validation and review policy to Playground-imported results and API responses. A result's origin must not weaken validation. Exact/high-confidence results may be proposed for approval under the configured policy. Ambiguous, low-confidence, conflicting-country or coarse results must enter manual review or request address correction.
- Geocoding supplies a coordinate suggestion, not proof that a business exists, is open, belongs to a pack, or is at that address. It must not replace official-source discovery, venue verification, duplicate review or human approval.
- If no reliable result is returned, preserve the address, leave coordinates unresolved, record the failure reason and allow manual map-pin placement/correction. Never fabricate or infer coordinates.

### Persistence and provenance
Store the accepted/proposed coordinate pair on the canonical venue only, not separately on each pack membership. Keep the exact schema aligned with the live Supabase contract; do not invent or migrate production columns without the database Structure Gate and approval.

The logical geocoding evidence must include:
- original input address and normalised query;
- formatted address and returned address components;
- latitude and longitude;
- provider (`geoapify`), provider `place_id` and datasource attribution/license;
- result type, match type and confidence metadata;
- acquisition method (`playground_clipboard`, `api` or `api_batch`), lookup timestamp, request/job correlation ID and outcome;
- for API fallback: fallback reason, authenticated request count and operator/initiator;
- reviewer/approval state when applicable.

Keep the raw provider observation/evidence separate from accepted canonical coordinates. Coordinate changes are shared canonical-field proposals and require the same field-level review as other high-impact location changes. Accepted changes flow through existing Supabase and incremental `.fmo` sync; they must not trigger an `.mwm` replacement or region redownload.

### Operational visibility and acceptance
The enrichment workbench must report Playground-assisted imports, API fallback requests, API quota use where available, eligible, skipped (already valid), succeeded, failed, ambiguous/awaiting review and manually corrected counts. Expose per-record reason, acquisition method and retry/fallback state. Do not show fake progress.

Acceptance criteria:
1. Admin Studio's Add Venue / Location geocoding action opens the official Playground with the address prefilled in the full-search query parameter.
2. The operator can use the Playground Search and Copy controls, then import the copied JSON or paste it manually into Admin Studio.
3. Admin Studio validates and previews imported JSON before creating a proposal; no automatic acceptance or overwrite occurs.
4. The authenticated API is the explicit fallback for Admin Studio enrichment when the Playground workflow fails, and API usage is recorded.
5. Findlyts public Add Venue continues to use the authenticated backend API, never the manual Playground workflow.
6. The API key is read server-side from `GEOAPIFY_API_KEY` in the existing environment configuration and never reaches clients or source control.
7. Valid existing coordinates are skipped unless an authorised re-geocode is requested.
8. API fallback previews show expected requests/quota use; execution is rate-limited, resumable and idempotent.
9. Building/street/locality/city precision and confidence are retained and correctly surfaced for review.
10. Failed or ambiguous results never create guessed coordinates or silently overwrite accepted coordinates.
11. Provider observations, acquisition method, attribution, timestamps and reviewer decisions are auditable.
12. Accepted canonical coordinate updates use the existing Supabase/`.fmo` incremental sync contract and preserve protected `.mwm` assets.
13. Authenticated Geoapify traffic is centrally rate-limited below 5 RPS, daily account usage is budgeted across projects/keys, and interactive public Add Venue capacity is protected by a configurable reserve.
14. API quota exhaustion/429 pauses or defers background jobs without retry storms; users can see estimated usage, reserve and recovery state.
15. Large dataset geocoding is an explicit batch job with a pre-run credit estimate that includes batch job/result overhead; it never runs through undocumented Playground automation.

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
