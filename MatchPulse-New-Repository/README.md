# MatchPulse — bilingual football platform

This package rebuilds the supplied SportPredict project under the new MatchPulse brand.

## Included
- Live/upcoming fixtures, featured matches and match analysis via API-Football
- Recent form, head-to-head, available odds and league standings
- Member accounts, premium access, admin tools and manual payment requests
- Neon PostgreSQL persistence
- English / French language selector
- Adsterra 160 × 600 right sidebar on desktop; moves below content on screens up to 900px
- Original bottom Adsterra placement retained
- MatchPulse SEO title and description

## New GitHub repository
1. Extract this ZIP.
2. Upload the contents of the `sportpredict-upgrade` folder to the root of your new repository.
3. Create a Render Web Service connected to that repository.
4. Build command: `npm install`. Start command: `npm start`.
5. Set the environment variables below and deploy.

## Required Render environment variables
- `DATABASE_URL` — existing Neon PostgreSQL pooled connection string
- `ADMIN_PASSWORD` — strong admin password
- `API_FOOTBALL_KEY` — API-Football key
- `NODE_ENV` — `production`

Optional: `PGSSL` (leave unset for Neon TLS) and `PGPOOL_MAX` (default 5).

## Credentials and existing data
Private credentials are not embedded in the ZIP. Add them in Render environment settings; never commit `.env` or secret keys to GitHub. The backend retains the same environment variable names and database schema. To keep existing members and predictions, connect the new Render service to the same Neon database. Do not reset or delete that database.

The existing FCFA plan prices, Wave / Orange Money receiving number and WhatsApp manual payment-confirmation workflow remain in `server.js`. Verify them before launch. Payments are manually reviewed, not automatically processed.

## Adsterra
The supplied 160 × 600 sidebar unit is included. The original bottom unit is preserved. Ad delivery depends on publisher/domain approval and the ad network.

## Local checks
Node.js 20+, then `npm install`, `npm run check`, `npm start`. A valid `DATABASE_URL` is required for server startup.
