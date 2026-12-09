# System Boundaries and Trust Architecture

Systems: Admin Studio web control plane; separate native Kotlin/Compose FOMO app; existing Supabase Postgres/Auth/Realtime; Redis/Railway where already configured and verified; Needle 3 language/reasoning; Mirage vision; approved external sources.

Trust boundaries:
1. Browser → server: authenticated session, validation, CSRF/origin protection as appropriate, rate limits.
2. Server → Supabase: user-scoped access for ordinary operations; narrow privileged functions only after review.
3. Server → AI: minimum necessary source data; no secrets; record model/version and provenance.
4. Ingestion → external source: comply with terms, rate limits and access controls.
5. Admin → mobile data: publish approved versioned canonical data; never write directly to devices.
6. Staff → privileged actions: capability enforcement and audit.

Separate public event content from private user data; venue-owner role from staff role; source observation from accepted field; AI suggestion from canonical value; external referral from FOMO order; .fmo data from protected .mwm map assets.

On dependency failure, show degraded state and preserve queued work. Never claim a publish or payment succeeded until the authoritative system confirms it.
