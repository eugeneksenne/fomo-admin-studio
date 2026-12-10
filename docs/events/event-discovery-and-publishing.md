# Event Discovery, Verification and Publishing

## Purpose and strategy
Discover, review, manage and publish public events. Nightlife venue events are a major source, but public events across regions/categories are in scope. Preferred broad workflow: country → province/region → city/locality → date range → event category/source.

## Sources
Official venue Facebook/Instagram accounts (many nightlife venues post events there); official organiser and venue websites; public ticketing-platform event pages; approved publicly accessible organiser posts; admin submissions with evidence. Follow terms, rate limits and applicable law. Do not bypass login walls, paywalls, technical restrictions or access controls.

## Extract
Title/category; start/end date and time; explicit or venue IANA timezone; canonical venue/public-place candidate; organiser/promoter; verified performers/hosts; description; age restriction only if sourced; official ticket URL/provider; price/currency only if confirmed; official poster/flyer; source URL/account/publisher; post/page date; retrieval time; confidence, missing fields and conflicts.

Do not infer absent data. Keep ambiguous values null and request review.

## Official poster
Retain original image reference, source URL, publisher/account, retrieval timestamp, file hash, dimensions and rights state. Mirage extracts visible content; Needle 3 reconciles with page text. Poster is not verified merely because it looks plausible or names a matching artist. Confirm exact event and official/authorised source. If unavailable, mark missing/unverified; never use generated or unrelated substitute as official artwork.

## Venue association
Claimed venue, unclaimed verified business venue, governed public place or another approved canonical location. Staff may publish independently verified events even if venue unclaimed. Public places must be canonical governed records. Intended relationship is existing events.venue_id where confirmed in live schema. Ownership is not a prerequisite for editorial event verification.

## Suggested states
Candidate → Extracted → Needs evidence → Ready for review → Approved → Scheduled/Published → Updated/Cancelled/Expired/Rejected. Reconcile actual backend enums. Review UI shows source, poster, extracted fields, confidence, duplicate warnings, geography and history.

## Publish validation
Title; valid start/timezone; canonical location or approved exception; evidence for identity/date/location; duplicate check; explicit poster state; validated ticket destination type; age/price/lineup only when evidenced; reviewer and audit reason. Missing poster should be prominently flagged; whether it blocks publication is an owner policy decision.

## Scheduling and mobile
Begin with controlled/manual jobs; source-specific schedules require permission, rate limits and monitoring. Use idempotency keys. Only approved records publish via existing FOMO contracts. Realtime is not guaranteed delivery; verify existing .fmo sync.

## Owner decision: events use the same geography-first discovery workflow

Event discovery must use the exact same shared global geography catalogue, hierarchy rules, reusable selector and scope semantics defined in docs/geography/global-geography.md and used by venue discovery. Do not implement a separate event geography dataset or selector. This section supersedes any earlier UI wording that treats geography as a loose filter in a manual event-first form.

### Primary Discover Events workflow
1. Open Events and choose Discover events.
2. Select country, then dynamically populated verified administrative levels, municipality where applicable, city/town/locality and optional township/suburb/neighbourhood using the shared geography selector.
3. Choose the selected area plus eligible descendants or the exact selected locality/sub-locality. Show the full scope path and descendant rule before starting.
4. Choose the event date window; default to upcoming events. Allow explicit past/current/future date ranges.
5. Choose one or more broad event categories: music, nightlife, sports, food, markets, festivals, exhibitions, community, business, entertainment, education, wellness, family and other. Categories must not be limited to music or nightlife.
6. Optionally narrow by canonical venue, organiser/promoter or approved source account/provider. These are optional refinements, not prerequisites.
7. Select approved event source families/providers and choose Discover events. The system searches permitted public/official sources for events in the selected geography and date window; the administrator does not need to enter an event title.
8. Extract and normalize event candidates, associate geography and canonical venue/public place where possible, detect duplicates, retain poster/media provenance and show candidates for human review.

### Candidate result requirements
Show poster/flyer preview only when a source asset is available and its provenance/rights state is recorded; title; category; start/end date and time; explicit IANA timezone; venue/public-place and locality; organiser/performers only when evidenced; official ticket URL/provider; price and currency only when confirmed; source publisher/account and URL; retrieval time; extraction confidence; missing/conflicting fields; duplicate warnings; and lifecycle/review state. Distinguish extracted, manually supplied, verified, missing and conflicting data.

### Event-specific extraction and validation
Extract title, category, description, start/end date and time, timezone, location, venue, organiser, performers/hosts, age restriction, official ticket destination, price/currency and poster only when supported by source evidence. Do not infer missing details. Use Needle 3 for text extraction/reconciliation and Mirage for poster/image understanding; model output remains untrusted and requires deterministic validation and human review. Never generate or substitute artwork and label it as an official event poster.

### Manual event creation (secondary)
Provide Create event manually as a secondary action for an event not found through discovery or an authorised exception. It uses the same shared geography selector and canonical location matching, clearly labels manually supplied facts, requires evidence/provenance where applicable, and runs duplicate detection before review. If its venue/location is missing from the canonical catalogue, create a linked venue/location candidate for the appropriate review flow; do not fabricate or silently create a canonical venue.

### Operational safeguards
- Respect source terms, access controls, rate limits, applicable law, attribution and media rights. Do not bypass login walls, paywalls or technical restrictions.
- No automatic publication. Discovery and extraction create candidates; authorised human review is required before canonical publication.
- A job records the shared geography scope, descendant policy, date window, categories, optional filters, sources, requester, timestamps, idempotency key and outcome.
- An event may be editorially verified and published at an unclaimed verified venue or governed public place; venue ownership is not a prerequisite.
- Past-event expiry and mobile visibility follow the existing Findlyts event contract; do not delete historical/admin records merely because the mobile event has expired.
