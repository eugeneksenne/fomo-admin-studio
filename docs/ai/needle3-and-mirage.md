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

## Guardrails
Model output is untrusted. No direct model-to-production publish. Do not infer unreadable dates/times, invent missing details, or treat visual similarity as proof of official poster. Preserve original poster and source URL. Distinguish text extraction from authenticity verification. Minimise personal data. Human review for ambiguous event identity, venue match, ticket URL and material conflicts.

## Deployment gate
Verify actual model artifact, hash/version, runtime, licence, hardware requirements, input constraints, latency and API. Verify Needle 3 endpoint/model ID, authentication, rate limits and data handling. Do not assume availability from a model name.
