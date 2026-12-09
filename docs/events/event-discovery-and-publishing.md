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
