# Project memory

## Product intent & audience

- Podcast-style website built with Vite + React; content centers on episodic content ("Folgen"), currently 32 episodes with publication dates stored in a database.
- SEO matters: a sitemap (`sitemap.xml`) listing all episodes plus homepage and episodes-overview page (34 URLs total) is maintained.

## Brand personality & voice

- Not yet inferred.

## Visual design & UX direction

- Not yet inferred; no explicit design decisions made so far.

## Decisions, constraints & rationale

- Sitemap generation: a build-time script normally generates `sitemap.xml` from episode data in the database, requiring DB credentials via environment variables (credentials are stored as env vars, never in code/memory).
- When env credentials are unavailable (e.g., local sandbox), the sitemap has been generated manually from DB episode data and placed in both the public folder and the build output folder; the script takes over again on real builds/deploys.
- Sitemap content: homepage, episodes overview page, and all individual episode pages (1–32) with their publication dates; XML validity checked, no duplicates.
- Manual XML edits are error-prone (typos occurred before); always validate XML structure after hand edits.

## Open questions & assumptions

- Assumption: episode count (32) and slugs/dates in the DB are the source of truth; changes in the DB require a rebuild to refresh the sitemap.
- Not yet confirmed: exact URL structure/domain for the sitemap, and whether other page types (e.g., about, tags) should be included.