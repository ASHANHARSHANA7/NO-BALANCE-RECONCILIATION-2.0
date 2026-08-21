# Fix checklist

- [x] Support spreadsheet clipboard payloads and multi-cell tab/newline paste into the grid.
- [x] Keep plain text paste working inside a single cell.
- [x] Prevent `localStorage` quota errors from crashing the application.
- [x] Add a compact-storage fallback and clear user-facing persistence status.
- [x] Run TypeScript/build checks and capture a final preview.
- [x] Save and deliver a new checkpoint.
- [x] Permanently configure the supplied Firebase project as the app default.
- [x] Enable Analytics and connect Firestore Cloud Save/Load to the configured project.
- [x] Validate Firebase initialization, build, and deployed preview.

## Dashboard metrics revision

- [x] Recalculate FN matched percentage using only active FN lines and Sticker Report matches.
- [x] Show active FN lines that are missing from the Sticker Report.
- [x] Add a top date-range filter for monthly performance and apply it consistently to metrics and rows.
- [x] Validate the revised dashboard and save a checkpoint.

## Grouped FN closure revision

- [x] Mark a Sticker Sheet entry Closed only when every matching FN line is GRN Discrepancy Completed.
- [x] Keep mixed groups active when any matching FN line has another status.
- [x] Validate the four-line example pattern and save a checkpoint.

## Group-wide status and theme revision

- [x] Apply one status to every Sticker Report row sharing the same entry key when any matching FN line is active.
- [x] Add a top-bar Dark/Light theme toggle and preserve the current dark theme.
- [x] Validate the four-line mixed-status case, theme switch, and save a checkpoint.
