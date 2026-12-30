# Money Plan

A weekly budgeting app for people paid weekly. Log your hours, split each payday into bills, food, fun, savings and debt, see which cards to pay off first, and keep a running bank balance.

Everything you enter is saved only in your own browser. Nothing is sent anywhere, and this repo holds no personal data.

**Use it:** open the GitHub Pages link in Safari, tap Share, then Add to Home Screen.

**Moving devices:** use Export backup and Import backup under Pay & pocket settings.

## Releasing an update

Bump the version in three places so phones pick it up: `APP_VERSION` and the version label in `index.html`, `version.json`, and `CACHE` in `sw.js`. Add a line to `CHANGELOG.md` and to the in-app history.

## Assistant (optional)

The assistant (the round chat button in the bottom right corner) uses your own API key for Google Gemini (free tier) or Claude, entered in the app. The key is stored only in your browser, is never included in backups, and requests go straight from your device to the AI provider.
