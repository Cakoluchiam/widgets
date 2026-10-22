# Tech Debt Register — widgets

This file tracks ongoing maintenance items using a structured catalog format. Items are numbered sequentially and persist forever (for stable references); carrying an item across multiple triage runs marks it `(carried)`, and items marked `(carried)` again on a subsequent triage become `(stale — fix or close)` candidates.

**Format:** One entry per open item in the `## Open Items` section with full writeup + status line. The `## Triage Log` records dated deltas only (new, carried, resolved entries). `## Resolved` lists closed items as one-liners. Full narratives for resolved items are recorded in commit messages or project notes, not here.

## Open Items

### 1. Vector-stroke storage optimization (research)
`filed: 2026-05-28 · marker: (stale — fix or close) · last-triaged: 2026-07-29`
- `finger_paint/js/canvas.js:843` — TODO: investigate vector-stroke storage as an alternative to raster
- Current flow: strokes rendered to canvas as raster bitmap during drawing
- Optimization: explore vector-based stroke storage (curves, points, properties) to reduce re-render cost on revisions
- Trade-off: increased implementation complexity; potential precision/smoothness issues at scale
- Effort: ~2 hrs (research + prototyping)
- Status: carried 4 times since first filing (2026-05-28); promoted to stale. Recommend prioritizing or closing.

## Triage Log

- **2026-07-29 — migrated to catalog format.** Previous entries (dated 2026-05-28 through 2026-07-13) consolidated; history archived below. One open item carried forward.
- **2026-07-13** — item stale (4th carry): "Vector-stroke storage optimization (`finger_paint/js/canvas.js:843`)"
- **2026-07-12** — carry
- **2026-07-06** — carry + size warnings (app.js 1779 → 1637 lines, canvas.js new warning 843 lines)
- **2026-06-26** — stale (2nd carry): "Vector-stroke storage optimization"
- **2026-06-05** — carry (1st)
- **2026-05-28** — filed item #1

## Resolved

(none yet)

---

## Archive — Historical Triage Entries

```
## 2026-07-13

No new findings via source-code scan (0 TODO/FIXME/HACK lines added). Existing item from 2026-05-28 completing 4th carry.

1. **Vector-stroke storage optimization** (`finger_paint/js/canvas.js:843`) — TODO: investigate vector-stroke storage as an alternative to raster. Effort: ~2 hrs (research + prototyping). (stale — fix or close)

### Size Warnings

- `finger_paint/js/app.js` (1637 lines) — consider extracting modal/state logic into separate modules if not already separated.
- `finger_paint/js/canvas.js` (843 lines) — coordinate/event handling may benefit from abstraction as file grows.

---

## 2026-07-12

No new findings via source-code scan (0 TODO/FIXME/HACK lines added). Existing item from 2026-05-28 completing 4th carry.

1. **Vector-stroke storage optimization** (`finger_paint/js/canvas.js:843`) — TODO: investigate vector-stroke storage as an alternative to raster. Effort: ~2 hrs (research + prototyping). (stale — fix or close)

### Size Warnings

- `finger_paint/js/app.js` (1637 lines) — consider extracting modal/state logic into separate modules if not already separated.
- `finger_paint/js/canvas.js` (843 lines) — coordinate/event handling may benefit from abstraction as file grows.

---

## 2026-07-06

No new findings via source-code scan (0 TODO/FIXME/HACK lines added since last triage). Existing item remains unresolved.

1. **Vector-stroke storage optimization** (`finger_paint/js/canvas.js:19`) — TODO: investigate vector-stroke storage as an alternative to raster. Effort: ~2 hrs (research + prototyping). (carried)

### Size Warnings

- `finger_paint/js/app.js` (1779 lines) — consider extracting modal/state logic into separate modules if not already separated.

---

## 2026-06-26

1. **Vector-stroke storage optimization** (`finger_paint/js/canvas.js:19`) — TODO: investigate vector-stroke storage as an alternative to raster. Effort: ~2 hrs (research + prototyping). (stale — fix or close)

### Size Warnings

- `finger_paint/js/app.js` (1779 lines) — consider extracting modal/state logic into separate modules if not already separated.

---

## 2026-06-05

1. **Vector-stroke storage optimization** (`finger_paint/js/canvas.js:19`) — TODO: investigate vector-stroke storage as an alternative to raster. Effort: ~2 hrs (research + prototyping). (carried)

---

## 2026-05-28

1. **Vector-stroke storage optimization** (`finger_paint/js/canvas.js:19`) — TODO: investigate vector-stroke storage as an alternative to raster. Effort: ~2 hrs (research + prototyping).
```
