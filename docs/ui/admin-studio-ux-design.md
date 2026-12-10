# Admin Studio — UX and UI Design

**Design goal:** Make global venue and event operations understandable to an administrator who is not a database engineer. The UI should guide the user from a geographic goal to a reviewed, traceable result.

## 1. Visual language

- Calm, premium operations interface; neutral charcoal/graphite surfaces with restrained violet accent.
- Warm-white primary text, muted secondary text, clear dividers and visible focus rings.
- Semantic green/amber/red only for success, attention and failure.
- Modern sans-serif; tabular numerals for counts, dates and IDs.
- Compact but generous row spacing; avoid oversized dashboard cards, glowing gradients, glassmorphism and consumer-style neon.
- Desktop-first but genuinely usable on tablet and mobile.
- Persistent sidebar on desktop; drawer on smaller screens.
- Respect keyboard navigation, WCAG contrast, reduced motion and touch targets.

Suggested palette (tokens may be adapted to the existing brand system):
- Canvas: #111315
- Sidebar: #17191C
- Surface: #1D2024
- Raised surface: #24282D
- Border: #343A41
- Primary text: #F4F3F0
- Secondary text: #A6ADB5
- Accent: #9A7BFF
- Success: #42B883
- Warning: #E6AD55
- Danger: #E36B70

## 2. Global application frame

Desktop frame:
- Left sidebar (240px): Findlyts Admin Studio identity; Overview; Venues; Events; Geography; Sources; Jobs; Settings & Access; Audit. Venues and Events expand to their task pages.
- Top bar (64px): global search; persistent country/geography selector; job/alert indicator; connection status; profile.
- Main workspace: page title, one-sentence purpose, primary action aligned right, then content.
- Right detail drawer: opens from table row without navigating away; preserves filters, sort and scroll.

Mobile:
- Sidebar becomes a drawer.
- Top bar keeps page title, geography and menu/search.
- Tables transform to stacked, labelled records or horizontally scroll with pinned identity; do not shrink text to unreadable size.
- Detail drawer becomes a full-height sheet.

## 3. Overview — operational home

The home screen should answer: "Where is our data incomplete, what needs attention, and what can I do next?"

Top row:
- Global coverage selector.
- Quick actions: Discover venues, Enrich venues, Discover events, Create event.

Main content:
- Coverage by country/region (verified venues, candidate venues, active pack coverage).
- Work needing attention (venue field reviews, duplicate matches, unresolved geography, event reviews, failed jobs).
- Recent jobs with true status and timestamps.
- Event calendar/next 7 days summary.
- Source health summary.

Avoid giant KPI tiles. Use compact metric strips and two-column operational panels. Each metric links to the filtered work queue behind it. Unknown values say "Not connected" or "Unavailable", never a fabricated zero.

## 4. Venue workflow — make the main task obvious

### Venue Explorer
Toolbar:
- Search by venue, address, website or provider ID.
- Geography selector.
- Pack selector.
- Status/freshness filters.
- Save view and column controls.
- Primary button: **Discover venues**.

Table columns:
- Venue / branch
- Locality
- Packs
- Data completeness
- Last verified
- Review status

Selecting a row opens a right drawer with:
- Venue identity and map/location summary.
- Pack membership tabs.
- Accepted canonical fields.
- Missing/stale fields.
- Evidence timeline.
- Actions: Enrich this venue, Review proposals, View duplicates.

### Discover Venues — guided 3-step flow
Step 1 **Where**: Country → administrative region → municipality/locality → sub-locality. Search and drill-down. A scope summary remains visible.
Step 2 **What**: Select pack(s), or Shared venue facts. Pack selection shows short eligibility explanation and required data.
Step 3 **Sources**: Choose approved sources; advanced options are collapsed by default.

Before run, show a confirmation summary:
- Geography and included child areas.
- Pack(s).
- Existing venues vs likely duplicates vs new candidates.
- Sources and rate-limit notes.
- Fields to collect.
- Estimated workload.

Buttons: Back / Save setup / Start discovery. Start is disabled until scope and source selection are valid.

### Enrichment Workbench
Header: selected geography + pack + status.
Tabs: Needs data / Stale / Conflicts / In review / Complete.
A compact progress summary shows eligible, enriched, stale and awaiting review counts.

Batch action: **Enrich selected**. Confirmation shows exactly which records will be processed.

### Field review
Use a comparison layout:
- Left: currently accepted value.
- Right: proposed value.
- Below: source evidence card with publisher, source link, retrieval date, extracted snippet/image, model and confidence.
- Field-level controls: Accept / Edit & accept / Reject / Need evidence.
- Header actions: Accept safe selected fields, Reject selected, Next record.
Never make users inspect raw JSON to understand a proposed change. Advanced evidence payload can be expandable.

## 5. Event workflow — add and publish without confusion

### Event Explorer
Toolbar: search; country/locality; date range; category; status; source.
Rows/cards show poster thumbnail, event title, date/time with timezone, venue/locality, source and status.
Selecting a row opens detail drawer with source and revision history.

### Discover Events
A simple search setup:
- Geography.
- Date range.
- Event category.
- Source accounts/providers.
- Optional venue or organiser search.

Results appear as event cards with poster, title, date, venue, source and duplicate warning. The admin can open a result to inspect extracted fields and evidence.

### Create Event
Use a guided form with clear sections:
1. Event basics — title, category, description.
2. When — start/end date/time and timezone.
3. Where — search canonical venue/public place; if missing, create a linked venue candidate for venue review.
4. Organiser and lineup — optional unless sourced/required.
5. Tickets and price — official destination, currency/amount only if verified.
6. Poster — upload/select from approved media source, rights/source status.
7. Evidence — URLs and source notes.

A live preview panel shows the event card as Findlyts users will see it. Missing required fields are listed in plain language. Distinguish manual input from extracted facts.

### Review & Publish
Two-panel layout:
- Event preview on left.
- Verification checklist, source evidence, duplicate matches and field confidence on right.
Primary action changes by state: Save draft / Send for review / Schedule / Publish / Update / Cancel.
A final confirmation names the event, location, date and action. No vague "Are you sure?" dialog.

## 6. Geography selector

A reusable hierarchical picker used throughout the product:
- Search country or area.
- Breadcrumb path.
- Expand/collapse child areas.
- Show type label (province, metro municipality, district municipality, local municipality, city, township etc.).
- Checkbox for selecting a scope and option to include verified descendants.
- Map preview when reliable boundaries exist.
- Clearly flag missing/ambiguous children.
- Never conflate city and municipality.
- Recent scopes and saved scopes for repeat work.

## 7. Jobs and sources

Jobs page uses a simple queue table: job, type, geography, pack/event scope, requested by, started, status, processed/total, last error. Clicking opens logs, source list, checkpoints and retry/cancel controls only when supported.

Sources page uses provider cards or a table with: source, country coverage, entity types, access method, permission state, rate limit, health and last sync. Add/edit connector controls are shown only when backend configuration is connected. No fake "connected" badges.

## 8. Interaction rules

- One dominant action per screen.
- Primary task visible without scrolling where practical.
- Use sensible defaults; advanced settings collapsed.
- Keep geography context visible in all venue/event workflows.
- Show selected record count and exact geographic scope before bulk actions.
- Preserve table filters and scroll when opening/closing a detail drawer.
- Inline validation near the field, plus a concise summary at top for long forms.
- Autosave only if the backend supports it; otherwise show unsaved draft state and explicit save.
- Toasts confirm only authoritative backend success.
- Every empty state explains why it is empty and gives the next useful action.
- Every error state offers a safe retry or support detail.
- Use skeletons only while loading; never use sample data without a visible SAMPLE label.
- Avoid nested modals; use drawers for record details and a single confirmation dialog for consequential actions.

## 9. Core responsive layouts to implement first

1. Overview desktop and mobile.
2. Venue Explorer + detail drawer.
3. Discover Venues 3-step flow.
4. Enrichment Workbench + field review.
5. Event Explorer + detail drawer.
6. Create Event guided form + live preview.
7. Event Review & Publish.
8. Jobs.
9. Geography picker.

These are the screens that prove the product. Build and test these before adding secondary admin modules.


## 10. Global Add Venue — primary action

Place **Add venue** beside **Discover venues** in the Venues workspace header and Overview quick actions. It must not require the admin to first choose a city or run discovery.

Use a guided, single-page form with a persistent preview/validation rail on desktop and collapsible summary on mobile:

1. **Where is it?** Country search (global catalogue), country-configured region/municipality/locality/sub-locality selectors, address search, and a world map with draggable pin. Allow "Location not fully mapped" and preserve unresolved geography for review. Show coordinate precision and geocoding source.
2. **What is it?** Venue name, branch/descriptor, address, public contact, official website and social links. Mark optional fields clearly.
3. **Which packs?** Select one or more pre-installed pack cards. Each card explains purpose and eligibility; selecting it expands its own pack-specific fields. Display exclusions and validation inline.
4. **Evidence and media** Add source URLs, provider IDs, notes and official image references/upload only where an approved storage contract exists. Separate user-entered facts from externally observed evidence.
5. **Check duplicates** Show likely matches with distance and matching signals. Admin must choose an explicit resolution: link to existing venue, continue as a distinct branch with reason, or hold for review. No automatic merge.
6. **Review and save** Show a clear summary of location, selected packs, missing required data, unresolved geography, duplicate warnings and persistence status.

Primary action labels must reflect the actual state: **Save preview** when local-only, **Submit candidate** when a verified staging API exists, and **Create canonical venue** only for an authorised, tested canonical-write contract. Never show a success toast until the backend confirms success.

On mobile, use a stepper with Back/Continue and retain the location and pack summary. Map controls must remain touch-friendly. Never make country selection default to South Africa in a way that prevents global entry; recent country can be a convenience only.

## 11. Built-in Venue Packs catalogue

Add **Venue Packs** as a first-class Venues subpage. Show the seven installed packs as clear, compact cards with purpose, eligible categories, key exclusions, required-field summary, registry version and availability. Opening a pack shows its full taxonomy and field schema.

Pack definitions are bundled with the app. The page must load immediately even if Supabase is unavailable. Use the same installed definitions to drive Add Venue, Discover Venues, Enrichment Workbench, field review and coverage reporting; do not create separate divergent forms. Show a neutral "Installed with Admin Studio" state, not a fake remote-connected badge. Country-specific terms appear as localised labels while stable category IDs remain unchanged.

## Owner decision: one shared geography-first discovery experience

Discover Venues and Discover Events must start with the same reusable geography picker and the same selection sequence. The geography picker is a shared product component backed by the canonical global geography catalogue, not two separately implemented forms. It dynamically loads each verified child level for the selected parent and adapts labels/order to the country's configured hierarchy.

### Shared geography step
- Country is the first required selection.
- Continue through the available administrative levels (province/state/region and municipality/district/local authority where configured), then city/town/locality.
- Township/suburb/neighbourhood is an optional final narrowing level when verified children exist.
- At every level the administrator can choose the selected area plus descendants, or narrow to a specific child. Make this scope choice explicit.
- Show a persistent breadcrumb and scope summary. Provide searchable canonical names and aliases.
- If a geography item is missing, offer a separate research/import candidate action with source evidence; do not force the administrator into manual venue/event creation.
- Changing a parent resets invalid child selections. Empty/unavailable child lists must be clearly distinguished from loading or failed requests.

### Discover Venues screen
Primary action: Discover venues. The first task is selecting geography, followed by one or more built-in venue packs and approved source families. Venue name/address search is an optional refinement, not required input. The administrator can discover all eligible venues in the selected area without knowing their names. Results show venue candidates, locality, pack eligibility, source evidence, confidence, completeness and duplicate warnings. Manual Add venue is a secondary action.

### Discover Events screen
Primary action: Discover events. Reuse the exact same geography component and scope summary, then expose event-specific controls: date window (default upcoming), broad event categories, and optional venue/organiser/source refinements. Event title is not required to start discovery. Results show poster when sourced, event title, date/time/timezone, venue/locality, source evidence, extraction confidence and duplicate warnings. Manual Create event is a secondary action.

### Shared interaction and accessibility rules
- Geography selection and validation must behave identically across venue and event workflows.
- Venue pack filters must never appear in the event flow; event date/category filters must never appear in the venue flow.
- Preserve selected geography when navigating between the two discovery workspaces where meaningful, while clearly showing which workflow-specific filters differ.
- Keep advanced source controls collapsed by default; the normal discovery path should be understandable without provider configuration knowledge.
- Do not show fake progress, invented result counts or placeholder candidates. Empty, loading, unavailable and failed states must be distinct and truthful.
- The shared geography picker must be keyboard accessible, screen-reader labelled, responsive and usable on touch screens.
