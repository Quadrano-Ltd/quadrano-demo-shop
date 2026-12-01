# Data model: Console output format v2

Phase 1 for [plan.md](plan.md). This mission adds no storage and no new runtime state. It changes the shape of two runtime messages the shop reads, and the fixtures that carry them.

## Banner (runtime message, read only)

| Field | v2 value | Source |
|---|---|---|
| method | `console.info` | contract 1.2 §5.4 (1) |
| format text | `%cQuadrano%c · Specification %s · Version %s · Console format v2 · watching %s` | runtime at `809caf0f` |
| arguments | 6: format, brand style, `""`, specId, version label, data-layer name | as above |
| visible text | `Quadrano · Specification {specId} · Version {version\|local} · Console format v2 · watching {dataLayerName}` | [contracts/console-output.md](contracts/console-output.md) |

**Rule:** only a banner whose format text contains ` · Console format v2 · ` sets `bannerSeen`. A banner naming any other format has no effect ([research R-03](research.md#r-03--banner-recognition-and-dropping-banners-in-other-formats)).

## Push group (runtime message, read only)

| Part | v2 | v1 (history) |
|---|---|---|
| open call | `console.groupCollapsed` with **6** arguments | 4 arguments |
| format text | `%cQuadrano%c · %c{marker}%c %s` | `%c{marker}%c %s` |
| style arguments | brand, `""`, verdict, `""` (cosmetic, not contract) | verdict, `""` |
| header argument | `{event}[ · {n} error(s)][, {m} warning(s)]` | same |
| visible header | `Quadrano · {marker} {header}` | `{marker} {header}` |
| lines | `console.log(line)` per error, unknown Attribute and pattern note | **unchanged** |
| pushed | `console.log("Pushed:", object)` | **unchanged** |
| close | `console.groupEnd()` | **unchanged** |

`{marker}` is one of `✓`, `⚠`, `✗`. The shop never tests which one (C-005).

## Capture state (`window.__demoShopResults`) — unchanged

`bannerSeen: boolean`, `entries: MirrorEntry[]` (at most 50, newest last), `storage: 'ok' | 'unavailable'`, `listen(fn)`. The entry types `MirrorResultGroup { kind: 'group', header, lines, pushed }` and `MirrorPlainLine { kind: 'line', text }` are unchanged. Only the rules that fill them change ([contracts/results-recognition.md](contracts/results-recognition.md)).

### Banner state transitions

```mermaid
stateDiagram-v2
  [*] --> NotLoaded: view on, script installed
  NotLoaded --> Loaded: info/warn with BRAND + " · Console format v2 · "
  NotLoaded --> NotLoaded: info/warn with BRAND + other " · Console format " (dropped)
  Loaded --> Loaded: any banner (no change, no row)
```

`bannerSeen` never goes back to false on a page. Loading a new page starts over at NotLoaded, as it does today.

## Snippet fixture

| Field | Value | Invariant |
|---|---|---|
| file | `e2e/fixtures/offline-snippet-before-step8.txt`, `…-after-step8.txt` | exactly these two; no v1 fixture remains (C-001) |
| quadrano-web commit | `809caf0f` (`809caf0fdcdc96954f5f255f7c1bb2b3f3399c35`) | recorded in `offline-snippets.source.md` |
| specId | `abcd2345efgh` | unchanged; `specIdOf()` returns it |
| builtAt | `2026-12-01T00:00:00.000Z` | fixed, for reproducibility |
| rule table | GA4 `add_to_cart` and `purchase`, `transaction_id` `^T-[0-9]{6}$`; after step 8 also `ecommerce.coupon` required string | byte-identical to the v1 fixture's serialised table |
| runtime | the v2 runtime at `809caf0f` | contains ` · Console format v2 · `, does not contain `Console format v1` |

## Contract hand-over

| Rule area | Current home after this mission | Old home (kept as history) |
|---|---|---|
| Expected Console groups and lines | `console-format-v2-01M8ST2B/contracts/console-output.md` | `demo-shop-01M5QW5Y/contracts/datalayer-pushes.md` (+1 line) |
| Push shapes, sequence, invariants | `demo-shop-01M5QW5Y/contracts/datalayer-pushes.md` | — (unchanged) |
| Shapes the Results view recognises | `console-format-v2-01M8ST2B/contracts/results-recognition.md` | `on-page-results-mirror-01M78JHF/contracts/console-capture.md` "Shapes recognised" (+1 line) |
| Capture placement, ES5, page interface | `on-page-results-mirror-01M78JHF/contracts/console-capture.md` | — (unchanged) |
