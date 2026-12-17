# MatchPulse — polished bilingual football app

This is a replacement package for the existing MatchPulse repository folder.

## UX and API changes in this build
- Today's actual fixture feed is the primary homepage content, visible immediately.
- Removed the unsupported API-Football `next` parameter. Featured selection now uses the date-based fixtures request.
- No public-facing provider-plan or subscription-parameter error text is shown in the main match feed.
- Larger, more readable typography and more compact spacing.
- Long educational and FAQ content is collapsed by default to reduce scrolling.
- Existing navigation, account, premium, admin, standings, match-analysis and payment workflows are retained.

## Update the existing GitHub repository
1. Download and extract this ZIP.
2. Open the existing repository's inner `MatchPulse-New-Repository` folder.
3. Replace its `public`, `server.js`, `README.md`, `package.json`, and `render.yaml` with the matching files from this ZIP.
4. Commit the changes to the `main` branch.
5. Render should auto-deploy if auto-deploy is enabled. Otherwise use Manual Deploy.

## Render settings
- Root directory: `MatchPulse-New-Repository`
- Build command: `npm install`
- Start command: `npm start`

Keep the existing Render environment variables:
- `DATABASE_URL`
- `ADMIN_PASSWORD`
- `API_FOOTBALL_KEY`
- `NODE_ENV=production`

Do not reset the Neon database or commit any secret values.

## Important API note
The homepage uses the date-based fixtures request instead of the unsupported `next` query parameter. The live tab still uses the provider's live-fixtures request; if that data is not available to the account, it should be checked with the current API subscription and can be switched to a date-based live filter. No fixture data is invented.

## Verification performed
- `node --check server.js`
- `node --check` on the inline browser JavaScript
- `npm run check`

These are code/syntax checks. A live end-to-end test still requires the deployed Render service, API-Football account, database and browser testing.
