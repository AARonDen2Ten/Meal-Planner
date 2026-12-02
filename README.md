# TasteBuds — repaired design draft

Upload index.html, icon.png, manifest.json and sw.js to the root of the existing GitHub Pages repository after backing up the repository and existing meal data. Keep the original hosting URL to retain browser localStorage. The storage key and Firebase database path are unchanged. No sample menu is injected into this deployment; the separate preview has sample meals only.

## Changes
- Repaired invalid JavaScript strings, regular expressions and inline click handlers.
- Added the supplied fork/calendar icon, animated startup drawing and particle dissolve (tap logo to replay).
- Mobile layout, numbered day pills, direct Smart Paste, recipe detail cards and existing navigation.
- Added export/import backups, destructive-action confirmations and offline app-shell service worker.
- Firebase is opt-in for this draft. Settings > Connect existing Firebase can load the remote menu and subsequent edits attempt conditional writes with Firebase ETags. Export a backup first; only connect if database rules and authentication are secured. If a conflict occurs, local edits remain saved; export them before reconnecting. Remote sync, security rules, and iOS offline installation have not been validated. The original bundle used an unauthenticated REST endpoint; this draft does not implement login or claim production-ready multi-device sync.

## Test notes
JavaScript syntax checked with Node. Browser DOM test at 390px with mocked localStorage and no external network verified initial render, day selection, recipe detail, favorites, Smart Paste, builder assignment, library navigation, theme change, replay and zero horizontal overflow. Real clipboard, storage persistence, service-worker install and Firebase need live-device testing.
