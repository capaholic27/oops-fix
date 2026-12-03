- The all-competitions match query loads only a recent window, in parallel pages; per-competition queries keep full history. Why: the full table made the first screen take minutes on a small backend.
- Prediction views share a market catalog with Edge and derive goal probabilities from the existing Dixon-Coles matrix; unsupported markets stay unavailable. Why: avoid contradictory numbers, fabricated odds, and slow text-generation calls.
- Team selectors share the Fotmob roster union and explicit alias identities; fixtures share UTC-date/team deduplication before local-time rendering. Why: keep missing-table clubs selectable without merging distinct clubs or repeating games.

## Running in the Base44 sandbox

- `docker compose -f docker-compose.base44.yml up -d` runs the Vite dev server (`npm ci` then `npm run dev`) from the bind-mounted source on host port 3000. Tests: `docker compose -f docker-compose.base44.yml exec -T web npx vitest run`.
- `package-lock.json` must stay in sync with `package.json`. It previously drifted, so `npm ci` aborted with "Missing: @esbuild/... from lock file" and the app never started. After changing dependencies run `npm install --package-lock-only` and commit the lockfile.
- `vite.config.ts` widens `server.allowedHosts` to `.${BASE44_SANDBOX_HOST_DOMAIN}` only when `BASE44_PREVIEW_MODE === "1"`; the preview proxy reaches the dev server under that host. With the flag unset the allowlist is Vite's default.
- The hosted Supabase project in `.env` (`VITE_SUPABASE_URL`) no longer resolves (DNS ENOTFOUND), so the UI renders with empty data ("No data yet", "0 games"). A live Supabase URL and publishable key are required for real match data.
