# MatchPulse — navigation and views fix

This package is based on the uploaded MatchPulse repository ZIP. It preserves the existing Render, Neon PostgreSQL, API-Football and payment configuration code; it does not include or modify any secret environment values.

## Changes made
- Hardened the main navigation so exactly one of Matches, Predictions, Standings, Premium or Account is visible at a time. Both the CSS hidden class and the native `hidden` property are updated.
- Kept the match guide, FAQ and responsible-use content inside the Matches view, so they disappear when another view is selected.
- Reloads predictions when the Predictions view is opened and shows a clear empty state when no predictions have been published (the app does not invent picks).
- Automatically selects the first available current competition and requests its standings when Standings is opened.
- Refreshes payment instructions when Premium is opened and refreshes account state when Account is opened.
- Adds accessible `aria-hidden` and `aria-current` state to the view navigation.

## Validation performed
- `npm run check` (Node syntax check for `server.js`)
- Parsed all inline browser scripts with Node's JavaScript parser
- Checked the HTML for duplicate IDs and confirmed all five view containers exist

These are static/code checks. A live end-to-end test still requires the Render deployment, Neon database, API-Football credentials and a browser session.

## Deploy
1. Extract this ZIP.
2. Replace the corresponding files in the existing GitHub repository with the files in this package.
3. Commit and push to the branch connected to Render, or use Render's Manual Deploy.
4. Keep the existing Render environment variables unchanged: `DATABASE_URL`, `ADMIN_PASSWORD`, `API_FOOTBALL_KEY`, and `NODE_ENV`.

Do not upload `.env` files or secret keys to GitHub. This package intentionally contains no credentials.
