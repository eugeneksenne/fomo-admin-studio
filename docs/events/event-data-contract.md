# Event Data Contract — Draft for Reconciliation

Conceptual contract only; not a migration and not a claim about live database columns.

Required concepts: stable event ID; title/subtitle; description; category; start/end instants; IANA timezone; canonical venue/location FK; organiser/promoter; public visibility/lifecycle status; poster/media reference and rights state; official source evidence; ticket destination type/URL; created/updated/published timestamps; review state, reviewer and decision history.

Rules:
- Store instants consistently (normally UTC timestamptz) and retain IANA timezone for display.
- Do not store wall-clock time without timezone.
- External provider link is not a FOMO order.
- Prefer canonical venue/public-place relation over free-text venue only.
- Preserve source and source timestamp.
- Cancellation/postponement are explicit states with history, not silent deletion.
- Retain poster source and rights metadata.
- Reuse canonical organiser/performer/venue entities if they exist.
- Reconcile names, constraints, relationships and indexes with live schema before coding.
