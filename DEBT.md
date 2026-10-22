# Tech Debt Register

This file is maintained by the automated tech-debt-triage routine. Items are added as they're discovered via code inspection (grep for TODO/FIXME/HACK/XXX/TK markers, file-size warnings, and project-specific notes). Items carried across multiple runs are marked `(carried)` and promoted to `(stale — fix or close)` if they persist for 2+ runs without resolution.

## 2026-05-28

1. **Vector-stroke storage optimization** (`finger_paint/js/canvas.js:19`) — TODO: investigate vector-stroke storage as an alternative to raster. Effort: ~2 hrs (research + prototyping).

## Size Warnings

- `finger_paint/js/app.js` (1779 lines) — consider extracting modal/state logic into separate modules if not already separated.

---

## 2026-06-05

1. **Vector-stroke storage optimization** (`finger_paint/js/canvas.js:19`) — TODO: investigate vector-stroke storage as an alternative to raster. Effort: ~2 hrs (research + prototyping). (carried)

---

## 2026-06-26

1. **Vector-stroke storage optimization** (`finger_paint/js/canvas.js:19`) — TODO: investigate vector-stroke storage as an alternative to raster. Effort: ~2 hrs (research + prototyping). (stale — fix or close)

### Size Warnings

- `finger_paint/js/app.js` (1779 lines) — consider extracting modal/state logic into separate modules if not already separated.

---

## 2026-07-06

No new findings via source-code scan (0 TODO/FIXME/HACK lines added since last triage). Existing item remains unresolved.

1. **Vector-stroke storage optimization** (`finger_paint/js/canvas.js:19`) — TODO: investigate vector-stroke storage as an alternative to raster. Effort: ~2 hrs (research + prototyping). (carried)

### Size Warnings

- `finger_paint/js/app.js` (1779 lines) — consider extracting modal/state logic into separate modules if not already separated.
