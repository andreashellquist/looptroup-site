# looptroup.com static site

Privacy policy pages for the store listings, generated from each game's `store/PRIVACY.md`.

Host on any static host (GitHub Pages, Netlify, Cloudflare Pages) at looptroup.com. Privacy URL per app: `https://looptroup.com/privacy/<game>/`.

## Web games and app links
- `play/<game>/` holds a game's web build (e.g. Wobblehands challenge and room links open here when the app isn't installed). Regenerate from the game: `npm run build:site`.
- `.well-known/apple-app-site-association` and `.well-known/assetlinks.json` let links open the installed app. They must be served at exactly those paths as `application/json` (`_headers` does this on Cloudflare Pages/Netlify; `.nojekyll` makes GitHub Pages serve the dot-folder). Fill the placeholders by rerunning `build:site` with `APPLE_TEAM_ID` and `ANDROID_SHA256` (Play Console → App integrity → App signing key SHA-256).
