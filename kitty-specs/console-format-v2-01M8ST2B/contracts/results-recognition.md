# Contract: Results view recognition (format v2)

Which Console calls the inline capture script (`site/src/results/console-mirror.ts`) turns into Results view rows or state. Covers FR-003, FR-004, FR-005, FR-006, C-001 and C-005.

This contract supersedes "Shapes recognised" in `kitty-specs/on-page-results-mirror-01M78JHF/contracts/console-capture.md`, whose format v1 table is kept there as history. That contract still governs the rest:
- placement, and the inline and ES5 rules the build enforces;
- the behaviour when the view is off and when it is on;
- what the script never does;
- the page interface (`window.__demoShopResults`);
- its checks.

## Constants

| Name | Value | Note |
|---|---|---|
| `BRAND` | `%cQuadrano%c · ` | The start of every runtime line outside a group (unchanged) |
| `BANNER_MARK` | ` · Console format v2 · ` | The banner that means "Quadrano has loaded" |
| `ANY_BANNER` | ` · Console format ` | Any banner, in any format |
| `GROUP_SHAPE` | `/^%cQuadrano%c · %c[\s\S]%c %s$/` | The v2 push group format text. `[\s\S]` is any one marker (C-005) |

None of these is a verdict mark or verdict wording (`demo-shop-01M5QW5Y#FR-017`).

## Shapes recognised

| Call | Condition | Effect |
|---|---|---|
| `info` or `warn` | first argument is a string starting with `BRAND` and containing `BANNER_MARK` | `bannerSeen = true` (notify once); no row |
| `info` or `warn` | first argument starts with `BRAND`, contains `ANY_BANNER`, and does not contain `BANNER_MARK` | **no effect**: no row, `bannerSeen` unchanged (FR-005) |
| `info` or `warn` | first argument starts with `BRAND`, is not banner-shaped, and no group is open | add a plain line |
| `groupCollapsed` | no group open; **exactly 6 arguments**; first is a string matching `GROUP_SHAPE` | open a result; header = text of the call |
| `groupCollapsed` | no group open; any other shape (including the v1 4-argument shape) | no effect |
| `groupCollapsed` or `group` | a result is open | count a foreign group |
| `log` | a result is open, no foreign group; 1 string argument | add a problem line |
| `log` | a result is open, no foreign group; 2 arguments, a string then an object | set the pushed text |
| `groupEnd` | a foreign group is counted | uncount it |
| `groupEnd` | a result is open, no foreign group | close the result and add it |
| anything else | | no effect |

Text is built from the arguments only, as before. Each `%c` in the **format string** is removed and its argument skipped. Each `%s` is replaced by `String(argument)`, and the inserted text is not scanned again. A `%c`, `%s` or `Quadrano · ` inside an event name is therefore shown as text, and it cannot change the shape check, which reads only the first argument and the argument count.

## Examples

| Call | Result |
|---|---|
| `groupCollapsed('%cQuadrano%c · %c✗%c %s', b, '', v, '', 'purchase · 1 error, 1 warning')` | row header `Quadrano · ✗ purchase · 1 error, 1 warning` |
| `groupCollapsed('%cQuadrano%c · %c?%c %s', '', '', '', '', 'x')` (test stand-in) | row header `Quadrano · ? x` |
| `groupCollapsed('%c✓%c %s', v, '', 'purchase')` (v1) | nothing |
| `groupCollapsed('Quadrano · ✓ purchase')` (look-alike, 1 argument) | nothing |
| `groupCollapsed('%cQuadrano%c · %c✓%c %s', b, '', v, '', '%cQuadrano · %s')` | row header `Quadrano · ✓ %cQuadrano · %s` |
| `info('%cQuadrano%c · Specification %s · Version %s · Console format v2 · watching %s', …)` | loaded; no row |
| `info('%cQuadrano%c · Specification %s · Version %s · Console format v1 · watching %s', …)` | nothing: not loaded, no row |
| `info('%cQuadrano%c · No Event Definition for "%s".', b, '', 'x')` | plain row `Quadrano · No Event Definition for "x".` |

## Checks (e2e)

| Check | Proves |
|---|---|
| Each of the 7 presses adds one row equal to its Console group, both with the snippet served as the container and pasted offline | FR-003 |
| The v2 banner turns the empty state into "no output yet" without a reload | FR-004 |
| A v1-shaped group adds no row; the next v2 group in the same test does | FR-005 with its control |
| A v1-shaped banner leaves "Quadrano hasn't loaded" and adds no row; a v2 banner afterwards in the same test sets loaded | FR-005 with its control |
| A look-alike group (v2 text, wrong argument count) adds no row; the runtime's own group does | FR-006 with its control |
| A foreign group nested inside a result is dropped, and the result's own lines are kept | FR-006 |
| An event name containing `%c` and `Quadrano · ` is shown verbatim in the header | spec edge case |
| The Console records for the 7 presses are equal with the view on and off | NFR-003 |
