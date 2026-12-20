# FileBrowser Quantum, change log

Patch repo: https://github.com/RaysCars/filebrowser-quantum-rayscars
Base version: upstream FileBrowser Quantum v2.1.0-stable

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
