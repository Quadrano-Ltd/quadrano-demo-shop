# Research: Console output format v2

Phase 0 for [plan.md](plan.md). Each item gives the decision, why it was made, and the alternatives considered. The source of truth for all v2 text is published-artefact contract 1.2 §5, read at quadrano-web `809caf0f` (merge of PR #77, 2026-12-01).

## R-01 — What the runtime actually writes at `809caf0f`

**Finding.** In the compiled GTM runtime (`packages/quadrano/compiler/src/generated/runtime.min.ts` at `809caf0f`):

```js
// banner
console.info("%cQuadrano%c · Specification %s · Version %s · Console format v2 · watching %s", z, "", specId, versionLabel, dataLayerName)
// push group: G(marker, verdictStyle, header)
console.groupCollapsed("%cQuadrano%c · %c" + marker + "%c %s", z, "", verdictStyle, "", header)
// info and warnings: unchanged from v1, e.g.
console.info('%cQuadrano%c · No Event Definition for "%s".', z, "", name)
```

`z` is `font-weight:bold`. The verdict styles are `color:#070` / `#c60` / `#c00` for `✓` / `⚠` / `✗`. The header is the escaped event name, followed by ` · {n} error(s)` and `, {m} warning(s)` where they apply. The lines inside a group (`console.log` once per line, then `console.log("Pushed:", obj)`, then `groupEnd`) are unchanged from v1.

**Decision.** Recognition and the e2e stand-ins use this exact call shape: 6 arguments, with format text `%cQuadrano%c · %c` + marker + `%c %s`.
**Rationale.** Contract 1.2 §5.1 fixes the text and states that the label and the marker are format text and the event name is the `%s` argument. The argument count follows from that, plus the four `%c` segments the contract describes (brand and verdict, each followed by a reset).
**Alternatives considered.** Matching on the rendered text only (`Quadrano · ` + any character + space): rejected, because a foreign `console.groupCollapsed('Quadrano · ✓ x')` would then become a row (spec edge case "imitates the v2 text but not the runtime's call shape").

## R-02 — Push group recognition rule

**Decision.** A `groupCollapsed` call opens a result only when:
- no result is open,
- `arguments.length === 6`, and
- `typeof arguments[0] === 'string'` and it matches `/^%cQuadrano%c · %c[\s\S]%c %s$/`.

`[\s\S]` is exactly one UTF-16 code unit, so any one marker is accepted, as it is today (C-005). The header text comes from the existing `textOf` (each `%c` is dropped and its argument skipped, each `%s` is replaced by `String(argument)`), which gives `Quadrano · ✓ purchase`.
**Rationale.** This is the smallest change from the v1 rule (`length === 4`, `/^%c[\s\S]%c %s$/`). The regex holds the brand and the format name, neither of which is a verdict, so the verdict-wording lint is not affected (`demo-shop-01M5QW5Y#FR-017`). `textOf` only ever reads the format string, so a `%c`, `%s` or `Quadrano · ` inside an event name (which arrives as an argument) is printed as text and cannot move arguments or fool the shape check (spec edge case).
**Alternatives considered.**
- Accepting both 4 and 6 arguments: rejected, because that is dual-format support (C-001).
- Checking the style arguments: rejected, because contract §5.1 says styles are cosmetic and not part of the contract. Checking them would tie recognition to something the contract does not promise.
- Building the regex from `BRAND`: kept as an option for the implementer. A literal regex is easier to read and to review against the contract.

## R-03 — Banner recognition, and dropping banners in other formats

**Finding.** In v1 the banner was recognised as "starts with `%cQuadrano%c · ` and contains `Console format v1`". If only the mark is changed to `v2`, a v1 banner still starts with the brand, so it falls through to "plain line" and **becomes a row**. That breaks FR-005 ("a v1-shaped banner … produce[s] no row and no 'loaded' state").

**Decision.** An `info`/`warn` call whose first argument starts with `%cQuadrano%c · ` is handled in this order:
1. If it contains ` · Console format v2 · `, it is the banner: set `bannerSeen` (once) and add no row.
2. Otherwise, if it contains ` · Console format `, it is a banner in another format: do nothing (no row, no state).
3. Otherwise, if no group is open, it is a plain line (unchanged).

**Rationale.** This meets FR-005 without any v1 code path: there is no v1 detection, fallback or mode. The words `Console format` only ever appear in the runtime's banner format text (contract §5.4, message type 1). The noEventDefinition, secondSpecification, dataLayerMissing and checkFailed texts never contain them, and a page-supplied name arrives as an argument, not as format text.
**Alternatives considered.**
- Treating any `Console format` banner as loaded: rejected, because that is v1 support (C-001).
- Leaving the v1 banner as a plain row: rejected, because it breaks FR-005.
- Matching the full v2 banner format string exactly: rejected as brittle. The check on the ` · Console format v2 · ` segment is the same one the runtime's own tests use (`console-v2.ts`, `V2_SEGMENT`).

## R-04 — How far each "Superseded by …" line reaches

**Decision.** Each old contract gets one line, placed directly under its title. Each line names only the parts this mission replaces:

- `kitty-specs/demo-shop-01M5QW5Y/contracts/datalayer-pushes.md`:
  > Superseded by `kitty-specs/console-format-v2-01M8ST2B/contracts/console-output.md` for every expected Console group and line (Console output format v2, published-artefact contract 1.2); the push shapes, sequence and invariants below still govern.
- `kitty-specs/on-page-results-mirror-01M78JHF/contracts/console-capture.md`:
  > Superseded by `kitty-specs/console-format-v2-01M8ST2B/contracts/results-recognition.md` for "Shapes recognised" (Console output format v2); placement, the on/off behaviour, what the script never does, the page interface and the checks below still govern.

**Rationale.** The Decision Moment says push shapes stay governed by the demo-shop contract. The console-capture contract also holds rules that do not change: placement, ES5 safety and the page interface. The build checks and the comments in `vite.config.ts` cite those rules, so the old contract remains their correct pointer. Scoping each line keeps one current home for each rule, as charter 1.1.0 did for demo-shop FR-003.
**Alternatives considered.** Superseding each whole contract: rejected. It would leave push shapes and placement rules with no current home, unless this mission copied them, and a copy would drift from the original.

## R-05 — Building the v2 fixtures (DM-01M8STRG1YQNNEBCKB9FVTHP53)

**Finding.** The local quadrano-web checkout is on `main` at `c44ace3d`, which does not contain `809caf0f`, and it has an uncommitted edit to `apps/web/AGENTS.md`. The `809caf0f` commit object is present locally. The v1 generator (`tests/generate-offline-snippets.test.ts`) was deleted after use and appears in no commit in either repo. The public entry point at `809caf0f` is `compileSnippet` in `packages/quadrano/compiler/src/snippet.ts`.

**Decision (Product Owner, 2026-12-01).**
1. Run `git -C ../quadrano-web worktree add --detach <scratch>/qw-809caf0f 809caf0f`, with the scratch folder outside both repos.
2. Run `pnpm install --frozen-lockfile` in that worktree.
3. Re-author the transient generator in `packages/quadrano/compiler/tests/` of the worktree. Its inputs come from the provenance record:
   - the GA4 Event Catalogue's `add_to_cart` and `purchase`;
   - `ecommerce.transaction_id` tightened to `^T-[0-9]{6}$`;
   - for the after-step-8 fixture, `coupon` (a required string) added to `purchase`'s `ecommerce`;
   - `specId` `abcd2345efgh`, version label `local`, and the fixed `builtAt` `2026-12-01T00:00:00.000Z`.
4. Run the generator, copy the two outputs into `e2e/fixtures/`, then run `git worktree remove` and `git worktree prune`. The Product Owner's checkout is never modified.

**Verification that the Specification did not change.**
- Each new fixture's serialised rule table is byte-identical to the old fixture's. The implementer extracts and compares both and records the result.
- A diff of old against new shows only the runtime body and the `builtAt` value changing.
- Each new fixture contains ` · Console format v2 · ` and does not contain `Console format v1`.
- `specIdOf()` still returns `abcd2345efgh`.

**Rationale.** This leaves the Product Owner's working tree and its local edit untouched, pins the exact released commit, and matches how the v1 fixtures were made (C-004, QDR-001).
**Alternatives considered.** Fast-forwarding the Product Owner's `main` first: rejected by the Product Owner in favour of the worktree.

## R-06 — Reading headers in `offline-mode.spec.ts`

**Finding.** `groups()` takes the marker from `^%c([✓✗⚠])` and the header from `args[3]`. Both are v1-specific. Against v2 it would fall back to Playwright's unsubstituted `text()`.

**Decision.** `groups()` renders each `startGroupCollapsed` record by the Console's own rule (drop each `%c` with its argument, fill each `%s`), the same rule `consoleText` in `e2e/results-helpers.ts` uses. It then compares the result with the full v2 header text from [contracts/console-output.md](contracts/console-output.md). The expected strings are typed into the test from the contract, which is the existing design of that file ("the shop's own contract, verbatim … not a copy of the runtime's wording").
**Rationale.** A generic renderer compares the whole visible line, label included, so a return to v1 fails on the missing `Quadrano · ` label (FR-009).
**Alternatives considered.** Hard-coding `args[5]` as the header: rejected, because it would still pass if the label were removed from the format text.

## R-07 — Proving each changed check fails against v1 (FR-009)

**Decision.** Each changed or new assertion is run once against v1 output, using the break that fits it:

| Assertion kind | v1 break used | Expected failure |
|---|---|---|
| Fixture-driven header expectations (`offline-mode.spec.ts`: 7 buttons and the coupon case) | Old v1 fixtures restored temporarily with `git show d007de3:e2e/fixtures/<file>` | Each header assertion differs, showing the missing `Quadrano · ` label |
| Banner wait (`results.spec.ts` "equal with the view on and off") and served-snippet row tests | The same v1 fixtures | The wait for `Console format v2` times out, or `bannerSeen` stays false |
| Stand-in tests (`results.spec.ts`, `layout.spec.ts`) | Stand-in temporarily written in the v1 4-argument shape | No row appears, so the row-count or header assertion fails |
| New v1-rejection tests (v1 group and v1 banner add nothing) | `main`'s `console-mirror.ts` at `d007de3` restored temporarily | A v1 group adds a row, or a v1 banner sets "loaded", so the test fails |

Each break is made in the worktree, run, and reverted, and is never committed. For each break, the recorded evidence gives the command, the failing test names, and the count of failed against expected. It goes in a new dated section of `docs/release-checks.md` (IC-06).
**Rationale.** This meets the charter rule "a check that can never fail is removed" with a concrete run per assertion (SC-004: 100% of changed checks).
**Alternatives considered.** Mutation tooling: rejected, because it would add a dependency (QDR-002) and is heavier than three targeted breaks.

## R-08 — Occurrence map and the bulk-edit review gate

**Finding.** The review gate classifies each changed file by path, and the first matching rule wins:
- `fixtures?/` → tests_fixtures
- `.md`, `docs/`, `README` → user_facing_strings
- `.yaml` / `.json` → serialized_keys
- `.ts` → code_symbols

`e2e/*.spec.ts` therefore classifies as code_symbols, and `.kittify/charter/charter.yaml` as serialized_keys. Exceptions are checked first, in list order, and the first match wins.

**Decision.**
- **Categories.** code_symbols, tests_fixtures and user_facing_strings are set to `rename` / `rename_if_user_visible`. serialized_keys, cli_commands and logs_telemetry stay `do_not_change`. filesystem_paths is `manual_review`, and import_paths is `rename` (no imports change).
- **Exceptions, in order:**
  - `manual_review` for `charter.yaml`, the two old contracts (one added line each), `docs/release-checks.md` (append only) and this mission's own directory;
  - then `do_not_change` for `docs/spike/**`, the briefing, and the three finished missions' directories.

**Rationale.** Without the `charter.yaml` exception, the review gate would block FR-001's yaml change. Placing the two contract exceptions before their missions' `do_not_change` globs is what lets FR-011's one line through while everything else in those missions stays blocked.
**Alternatives considered.** Setting serialized_keys to `rename`: rejected, because it would also let through any JSON or YAML change, such as `package.json`, which NFR-001 forbids touching.

## Adversarial evidence

The plan makes no dependency decision: nothing is added, upgraded or removed in this repo, and the throwaway fixture build uses quadrano-web's own frozen lockfile. No adversarial-squad pass is required, and there are no contested findings to record.
