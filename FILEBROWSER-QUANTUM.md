# FileBrowser Quantum, change log

Patch repo: https://github.com/RaysCars/filebrowser-quantum-rayscars
Base version: upstream FileBrowser Quantum v2.1.0-stable

## v2.1.0-rescan.4, 2026-12-21

- Duplicate Finder: user set hash cache life in a "Keep hashes for" field beside the SHA-256 checkbox, any whole number plus m for minutes, h for hours, or d for days, default 1h, a bad value stops the search with an error
- Duplicate Finder: progress tracker while a search runs, files hashed out of the size matched total, current file, groups found so far, and elapsed time
- Duplicate Finder: fixed a stock bug where the search stayed blocked after a restart reporting indexing in progress while the source showed Ready, the finder now checks the same computed index status the sidebar shows
- Duplicate Finder: compact layout, Minimum Size and Keep hashes for on one row with their labels inside the boxes

## v2.1.0-rescan.3, 2026-12-21

- Real folder based rescan progress, the percent comes from the folder counts of the previous scan, with the current folder and elapsed time shown
- Stop button on the Rescan page, the folder being scanned finishes and the rest are skipped
- Duplicate Finder, new Use SHA-256 hash checkbox, files are grouped by size first, then only the size matched files get a full SHA-256 hash and are grouped by that hash, no filename or type matching
- Stop button on the Duplicate Finder while a search runs, it returns the groups found so far

## v2.1.0-rescan.2, 2026-12-19

- Reindex button in Advanced Search, beside the Search button, red and bold, admins only
- It rescans the sources picked in the SOURCES list, or all sources when all are picked

## v2.1.0-rescan, 2026-12-19

- Rescan index page in Settings, one card per source with status, file count, Last Scanned, and a live progress bar while a scan runs
- Rescan now button per source, and Rescan all sources
- Admin-only POST /settings/rescan endpoint that starts a scan on demand
- Red spinning icon at the top right of every page while a scan is running, clicking it opens the Rescan index page
- Rescan index menu item at the bottom of the Settings menu, red and bold

## First patch, 2026-12-19

- Full path under each result in Advanced Search, with a sortable Path column
- Clicking the search box opens Advanced Search, with typing focus in the Search Terms field
