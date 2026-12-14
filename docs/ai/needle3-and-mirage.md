# AI Architecture — Needle 3 and Mirage

## Separation
Needle 3: language/reasoning model for text understanding, structured extraction from permitted pages, source reconciliation, category suggestions, missing-field analysis, query planning and review summaries.
Mirage: vision-understanding model, stated 22 MB, for image analysis, object detection, segmentation and structured extraction. The selected model is Mirage, not Minera. Do not turn Needle 3 into a vision model.

## Admin use cases
Venue text enrichment; address/category extraction from approved sources; event/social post extraction; poster/flyer parsing; visible date/time/venue/artist/organiser/ticket brand extraction; matching poster with corroborating event/source text; image mismatch/duplicate signals.

## Pipeline
1. Collector obtains permitted source material and provenance.
2. Store/refer to source text and image under approved media policy.
3. Mirage analyses images; Needle 3 reasons over text and structured evidence.
4. Validate structured outputs deterministically.
5. Rules check required fields, duplicates, geography, pack/event constraints.
6. Human reviewer approves/edits/rejects/requests evidence.
7. Only approved values write to canonical records.
8. Log model/version, prompt/template version, latency/usage where available, errors and reviewer outcome.

## Geoapify integration in Needle 3 venue enrichment

Geoapify is the approved geospatial evidence provider used by the Needle 3 venue-enrichment workflow for address geocoding and address-component resolution. Needle 3 remains the language/reasoning model; Geoapify supplies provider-returned geographic observations. Needle 3 must never invent, calculate or hallucinate latitude/longitude.

### Responsibilities and orchestration
1. The enrichment orchestrator identifies a venue whose address, coordinates or geographic components are missing, invalid, inconsistent or explicitly selected for re-verification. Do not invoke geocoding for every enrichment run or for a record that already has valid coordinates unless an authorised re-geocode is requested.
2. Needle 3 prepares/reviews a normalised address query using the supplied address and known country/geography context. Preserve the original address unchanged and show any normalisation separately.
3. The orchestrator first checks the address+country cache and any valid Geoapify Playground JSON already imported for that venue. Needle 3 may consume this imported observation as structured evidence without spending authenticated API credits.
4. For Admin Studio operator-assisted enrichment, retain the Playground-first workflow: the operator opens the prefilled Playground, runs Search, copies the result and imports/pastes it. Needle 3 then interprets/reconciles the imported fields and explains conflicts; it does not control or automate the Playground.
5. If the Playground/manual-import path cannot provide a usable result, an authorised operator may explicitly approve a single-address Geoapify API fallback. For unattended or large-scale Needle 3 enrichment, no hidden automatic single-request API calls are permitted. An authorised operator must explicitly start an API batch-geocoding job after seeing address count, estimated credits, batch overhead, daily budget and public reserve impact.
6. The server-side Geoapify adapter executes approved requests under the shared quota/rate guard. Needle 3 never receives the API key, directly calls provider endpoints, bypasses the adapter or changes quota policy.
7. Return the structured provider observation to Needle 3 with its provenance. Needle 3 may map provider-returned address components to proposed canonical geography fields and explain match quality, but deterministic validators—not the model—must validate coordinate ranges, country consistency, result precision and schema constraints.
8. Store the raw provider observation separately from Needle 3's interpretation and from accepted canonical values. Create field-level proposals for review; never write directly to canonical records.

### What Geoapify may and may not enrich
- Permitted geographic outputs: latitude/longitude, formatted address, country/country code, region/state, county/municipality where actually returned, city/town, suburb/locality, street, house number, postcode, result type/precision, confidence/match metadata, provider place ID, datasource and attribution/license.
- Needle 3 may use these observations to propose missing or corrected address/geography fields, with source-level provenance and deterministic validation.
- Geoapify does not verify venue existence, business identity, pack eligibility, opening hours, services, contact details, official website, social accounts, events or operating status. Those fields still require approved business/official sources and the existing evidence/review process.
- A Geoapify result is not automatically the venue's entrance, unit, parcel or exact business footprint. Building/street/locality/city precision must remain explicit. Coarse or ambiguous matches require review or manual pin correction.
- Do not use Geoapify for general search, venue discovery, autocomplete, event-only lookup, map browsing, navigation, tracking or other out-of-scope workflows.

### Needle 3 evidence contract
Every geospatial proposal must carry: original input address; normalised query; provider/method (playground_clipboard, api or api_batch); provider result/place ID; returned formatted address and components; lat and lon kept in their correct fields; result type; match type; confidence metadata; datasource attribution/license; retrieval timestamp; request/job correlation ID; fallback/batch reason where applicable; Needle 3 model/prompt version; deterministic validation outcome; reviewer decision. Missing provider fields remain missing—do not fill them from model inference.
## Guardrails
Model output is untrusted. No direct model-to-production publish. Do not infer unreadable dates/times, invent missing details, or treat visual similarity as proof of official poster. Preserve original poster and source URL. Distinguish text extraction from authenticity verification. Minimise personal data. Human review for ambiguous event identity, venue match, ticket URL and material conflicts.

## Deployment gate
Verify actual model artifact, hash/version, runtime, licence, hardware requirements, input constraints, latency and API. Verify Needle 3 endpoint/model ID, authentication, rate limits and data handling. Do not assume availability from a model name.
