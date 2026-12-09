## Mandatory Database Structure Gate

Before implementing any venue data explorer, venue CRUD, pack membership write, enrichment write, geography editing or publishing:
- Read docs/database/README.md and every linked database specification.
- Re-inspect the live Supabase schema; the checked-in inventory is a dated snapshot only.
- Trace all relevant migrations, triggers, functions/RPCs, views, constraints, indexes, grants, RLS policies, Realtime publication and storage policies.
- Trace Android, Creator Studio, business/claim, worker and .fmo package consumers before changing a field or relationship.
- Produce a field-level compatibility map, ERD/logical relationship map, proposed migration, rollback plan, and test matrix.
- Do not implement until the database gate is DESIGN READY and the owner approves the exact migration/implementation plan.
- Existing public.venues UUIDs are canonical and must be preserved. Do not invent a venue_pack_memberships table as if it already exists; inspect current pack guard and package contracts first.
- No service-role key in browser code. Privileged actions require server-side capabilities, database enforcement and audit.

