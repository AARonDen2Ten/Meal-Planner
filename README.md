# TasteBuds v1.1 — Live Sync

Upload index.html, icon.png, manifest.json and sw.js to the root of your existing GitHub Pages repo, replacing existing versions. Back up existing app data first (Settings > Export backup) and retain the same Pages URL. README is optional. No build command is required.

The existing four-week planner, Smart Paste, favorites, recipe tools and startup animation remain. Firebase has been removed from the app. Supabase uses the public project URL and publishable key provided by the owner, persistent email/password sign-in, the already-created tastebuds table and household access rules. No database password or service role key is embedded.

## First launch
1. Open the updated site in Safari on the phone with the meal plan you want to share. Refresh after GitHub deployment. In Settings, sign in with the account created in Supabase. The first connected device seeds the empty cloud row from its local state (including starter recipes if no previous state exists).
2. On the second phone, sign in with the other household account. If asked to choose a copy, export a backup and select Use shared copy to receive the first phone's plan. Do not publish the second phone's copy unless you intend to replace the shared plan.
3. Check for Live in the header. Edit a test meal on one phone and check the other, then reverse the test. Synced means database reachable but realtime subscription not confirmed; periodic polling is enabled. Offline edits stay on device. If both copies changed, Settings asks which copy to keep instead of overwriting silently; this release does not merge conflicting edits automatically.

Old Firebase data is not automatically migrated. Import a previously exported TasteBuds JSON backup on the first phone if necessary. Keep Firebase until all desired data has been preserved, and restrict its old public access.

Tests: Node JavaScript syntax and mocked two-device database logic. Browser navigation blocked in the current test environment. Real Supabase login, websocket subscription, clipboard, iPhone installation, offline service worker behavior and deployed GitHub site require device testing. The app loads the Supabase JS SDK from a CDN when online; the core local planner remains available if the SDK is unreachable. Signing out leaves local data on the device.
