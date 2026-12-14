# Project memory

## Product intent & audience

- Podcast-style website built with Vite + React; content centers on episodic content ("Folgen"), currently 32 episodes with publication dates stored in a Supabase database.
- SEO matters: a sitemap (`sitemap.xml`) listing all episodes plus homepage and episodes-overview page (34 URLs total) is maintained.

## Brand personality & voice

- Not yet inferred.

## Visual design & UX direction

- Not yet inferred; no explicit design decisions made so far.

## Decisions, constraints & rationale

- Backend is Supabase; the app accesses it via environment variables set in the hosted environment (no local `.env` file exists in the project folder). Credentials are stored as env vars only, never in code/memory.
- Available env vars include un-prefixed Supabase variables; the sitemap script however expects `VITE_`-prefixed variants (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`), which are absent in the sandbox — this mismatch caused the script to fail locally.
- Sitemap generation: a build-time script normally generates `sitemap.xml` from episode data in the DB, requiring DB credentials via env vars.
- When env credentials are unavailable (e.g., local sandbox), the sitemap has been generated manually from DB episode data and placed in both the public folder and the build output folder; the script takes over again on real builds/deploys.
- Sitemap content: homepage, episodes overview page, and all individual episode pages (1–32) with their publication dates; XML validity checked, no duplicates.
- Manual XML edits are error-prone (typos occurred before); always validate XML structure after hand edits.
- Supabase credentials for the user are accessible in the Supabase Dashboard: Project Settings → API (URL, anon/service keys) and Project Settings → Database (connection string).

## Open questions & assumptions

- Assumption: episode count (32) and slugs/dates in the DB are the source of truth; changes in the DB require a rebuild to refresh the sitemap.
- Open: whether to align the sitemap script's env var naming with the actually available (un-prefixed) Supabase variables so it runs in the sandbox too.
- Not yet confirmed: exact URL structure/domain for the sitemap, and whether other page types (e.g., about, tags) should be included.