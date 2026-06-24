# Recomp Studio+ v2.1 — stability hotfix

## What was fixed

The previous update could fail during startup when the browser already contained:

- workout history,
- an unfinished workout,
- or data imported from an earlier version.

The migration code attempted to read the new application state before that state had finished initializing. The visible result was:

- an empty Today screen,
- navigation buttons that did not respond,
- and no workout cards.

Version 2.1 normalizes existing sessions using the program being loaded, without reading an uninitialized global state.

## Cache update

The service worker now uses a network-first strategy for same-origin files. This reduces the chance that GitHub Pages continues showing an older broken JavaScript file after an update.

## Uploading the fix

Upload and replace:

- `app.js`
- `service-worker.js`
- `README.md`

After GitHub finishes publishing:

1. Close the installed web app completely.
2. Open the GitHub Pages URL in Safari or Chrome.
3. Refresh it twice.
4. Reopen the Home Screen app.

Existing history and settings should remain intact.
