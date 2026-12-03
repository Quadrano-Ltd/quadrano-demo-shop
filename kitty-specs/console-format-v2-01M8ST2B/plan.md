# Implementation Plan: Console output format v2

**Branch**: `feat/console-format-v2` (planning base and merge target; reaches `main` by pull request) | **Date**: 2026-12-01 | **Spec**: [spec.md](spec.md)
**Input**: Mission specification from `kitty-specs/console-format-v2-01M8ST2B/spec.md`

Planning decisions: `DM-01M8STRG1YQNNEBCKB9FVTHP53` (the fixtures are built in a temporary detached worktree of quadrano-web at `809caf0f`, leaving the Product Owner's own checkout untouched). Specify decision `DM-01M8ST6HP56GWZ2XF7PWENMTEA` (this mission's contracts supersede the two v1 contracts, each of which gets one "Superseded by …" line). The Product Owner confirmed the engineering alignment on 2026-12-01.

This is a bulk edit (`change_mode: bulk_edit`). [occurrence_map.yaml](occurrence_map.yaml) classifies every place v1 text appears before any edit is made (see [Occurrence classification](#occurrence-classification)).

## Summary

Quadrano's runtime at quadrano-web `809caf0f` (published-artefact contract 1.2 §5) writes Console output format v2. Every push group header now starts with the label `Quadrano · `, and the banner reads `Console format v2`. The runtime makes these calls (checked in the compiled runtime at that commit):

```js
console.info("%cQuadrano%c · Specification %s · Version %s · Console format v2 · watching %s", brand, "", specId, version, dataLayerName)
console.groupCollapsed("%cQuadrano%c · %c" + marker + "%c %s", brand, "", verdictStyle, "", header)   // 6 arguments (v1: 4)
```

The shop changes in five places, all in one pull request:

1. **Charter 2.0.0 (major).** Every current rule that names the Console format names format v2 and contract 1.2. The amendment-log row names the mechanism changed in the same pull request.
2. **Results view recognition** (`site/src/results/console-mirror.ts`).
   - A push group is recognised only in the v2 call shape.
   - Only a `Console format v2` banner counts as "Quadrano has loaded".
   - A banner-shaped line that names any other format is dropped: it adds no row and does not count as loaded.
   - There is no v1 path (C-001).
3. **Fixtures.** Both snippet fixtures are rebuilt from `809caf0f` with the same `specId` and a fixed `builtAt`.
4. **e2e checks.**
   - They expect v2 headers and the v2 banner.
   - Every stand-in runtime group moves to the 6-argument shape.
   - New checks prove that v1 output adds nothing.
   - Each changed assertion is run once against v1 output and seen to fail (FR-009).
5. **README and this mission's contracts.** The README describes v2 as current behaviour and the Console filter becomes the plain word `Quadrano`. This mission's two contracts become the current home of the expected text and the recognised shapes, and each old contract gets one "Superseded by …" line.

```mermaid
flowchart LR
  subgraph Runtime["Quadrano runtime @809caf0f (contract 1.2 §5)"]
    B["info: banner<br/>… Console format v2 …"]
    G["groupCollapsed: 6 args<br/>%cQuadrano%c · %c✓%c %s"]
  end
  subgraph Capture["console-mirror.ts (inline, first in head)"]
    RB{"banner-shaped?"}
    RG{"6 args and<br/>v2 group shape?"}
  end
  B --> RB
  RB -- "names v2" --> L["bannerSeen = true"]
  RB -- "names any other format" --> X["dropped: no row,<br/>not loaded"]
  G --> RG
  RG -- yes --> R["open result → row<br/>'Quadrano · ✓ purchase'"]
  RG -- "no (v1 4-arg, foreign)" --> N["no row"]
```

## Technical Context

**Language/Version**: TypeScript 5.9.3 (erasable syntax only), with scripts run by Node 24.15.0 (`.node-version`). The capture script stays ES5-safe TypeScript because it is inlined first in `<head>`.
**Primary Dependencies**:
- Vite 8.3.4. Its existing `quadrano-gtm` plugin inlines the capture script and checks that it stays ES5-safe; that plugin does not change.
- @playwright/test 1.64.1 and @axe-core/playwright 4.14.0 (dev-only).
- No dependency is added, upgraded or removed.
- Fixture build only, in a temporary worktree outside this repo: quadrano-web's `@quadrano/compiler` (`compileSnippet`) at `809caf0f`. This repo never imports it (C-004).

**Storage**: N/A. The shop keeps its existing `sessionStorage` key `demo-shop:results-view` and its in-memory results (at most 50), both unchanged.
**Testing**:
- The 4 gates (`pnpm gates`: lint, build, no-secrets, provenance) are unchanged (NFR-001).
- Non-gate checks: `pnpm test:e2e` (default and `offline` projects) and `pnpm verify:results`.
- FR-009 proof: each changed assertion is run once against v1 output (the v1 fixtures, a v1-shaped stand-in, or `main`'s capture script) and seen to fail. That break is never committed, and the evidence goes in `docs/release-checks.md`.
- Manual: the Product Owner's `Quadrano` filter check in desktop Chrome (SC-002).

**Target Platform**: a static site on Cloudflare Pages at `demo.quadrano.com`, for evergreen desktop and mobile browsers (Chrome is used for the Console filter check).
**Project Type**: single (a static multi-page web site).
**Performance Goals**: none new. The capture script stays about 1 KB inline and makes no request. Recognition adds one argument-count check and one regex test per `groupCollapsed` call.
**Constraints**:
- v2 only: no dual-format code and no v1 fixture (C-001).
- No verdict mark or verdict wording in recognition (C-005).
- The Console records are identical with the view on and off (NFR-003).
- The capture script stays inline-safe (NFR-004).
- Gates and gate settings are untouched (NFR-001).
- The 13 lines inside groups keep their exact text (FR-013).
- Dated history is left as it is (FR-012).
- The amendment follows QDR-007 (C-003).

**Scale/Scope**:
- Changed in place: 1 source file; 3 e2e files with assertion changes (`offline-mode.spec.ts`, `results.spec.ts`, `layout.spec.ts`) and 2 with comment-only edits (`results-offline.spec.ts`, `results-setting.spec.ts`); `vite.config.ts` only if a comment describes recognised shapes (none does at planning time); and 3 fixture files (2 rebuilt snippets and the provenance record).
- Documents: 2 charter files, README, `docs/release-checks.md` (a new section only), and one line added to each of 2 old contracts.
- Mission documents: 3 new contracts and 1 occurrence map.
- Tests: about 5 new e2e tests, with 0 removed.

## Charter Check

*GATE: Must pass before Phase 0 research. Re-checked after Phase 1 design.*

| Rule | Status | How the plan holds it |
|---|---|---|
| QDR-001 Provenance | Pass | All shop code is original. The fixtures are Quadrano's own compiler output, built by a throwaway generator that is never committed (as recorded in `e2e/fixtures/offline-snippets.source.md`). No prior venture is named. |
| QDR-002 Approved stack | Pass | The shop is still a static site with one container per page. Nothing in `site/src/container/**` changes, and no dependency is added. |
| QDR-003 Minimal gates | Pass | The gate set, order and settings are unchanged (NFR-001). |
| QDR-004 No secrets | Pass | No container ID is written anywhere. The fixtures carry only the spec ID `abcd2345efgh`, as they do today. |
| QDR-005 Contract | **Pass after amendment** | The contract the shop depends on moves from v1.0 to 1.2. This is a major amendment, and the Product Owner signs it off by approving and merging the pull request (C-003). |
| QDR-006 Escalation | Pass | The fixture route was put to the Product Owner and resolved (DM-01M8STRG1YQNNEBCKB9FVTHP53). |
| QDR-007 Amendments | Pass | Major 2.0.0, proposed here by the Architect (role table). It updates the version and date, keeps `charter.yaml` in agreement, explains its reasoning in the commit, adds an amendment-log row, and changes the mechanism (recognition, e2e checks, fixtures) in the same pull request. The text is in [contracts/charter-amendment.md](contracts/charter-amendment.md). |
| Terminology Canon | Pass | No new domain term. "Console output format v2", "push group header", "banner" and "Results view" are names from the spec's Domain Language, not canon terms. |
| No shop verdicts (`demo-shop-01M5QW5Y#FR-017`, 1.2.0) | Pass | Recognition holds the brand label and the format name, neither of which is a verdict. The marker is still matched as "any one character" (C-005). The lint and its single exception are unchanged (C-002). |
| Verification that proves something | Pass | Every changed assertion gets recorded proof that it fails against v1 output (FR-009, SC-004). Every new negative check is paired with a positive control in the same test. |
| Bulk-edit discipline (Regression Vigilance) | Pass | [occurrence_map.yaml](occurrence_map.yaml) covers all 8 categories, plus exceptions for history and for the two one-line notes. |
| DIRECTIVE_051 Supply chain | Not applicable | No dependency is added, upgraded or removed in this repo. The fixture build runs quadrano-web's own frozen lockfile (`pnpm install --frozen-lockfile`) in a throwaway worktree, and nothing from it is installed here. No adversarial pass is needed because no dependency decision is made. |

**Post-design re-check (after Phase 1):** no new violations. Two points for review:

1. Dropping a non-v2 banner is not v1 support. It adds no row and no state, and has no v1 code path, so C-001 holds.
2. In each old contract, the "Superseded by …" line covers only the parts this mission replaces. The demo-shop contract keeps governing push shapes, and the console-capture contract keeps governing placement, ES5 safety and the page interface (research R-04).

## Project Structure

### Documentation (this mission)

```
kitty-specs/console-format-v2-01M8ST2B/
├── spec.md
├── plan.md                  # this file
├── research.md              # Phase 0: R-01 … R-08
├── data-model.md            # Phase 1: banner, push group, recognition rules, fixtures
├── quickstart.md            # Phase 1: build fixtures, run, prove-fail, Chrome check
├── occurrence_map.yaml      # bulk-edit classification (DIRECTIVE_035)
├── contracts/
│   ├── console-output.md        # expected v2 Console output per scenario (supersedes the
│   │                            #   expected-text parts of demo-shop contracts/datalayer-pushes.md)
│   ├── results-recognition.md   # v2 shapes the Results view recognises (supersedes
│   │                            #   "Shapes recognised" in on-page-results-mirror contracts/console-capture.md)
│   └── charter-amendment.md     # Charter 2.0.0 text and mechanism
└── tasks.md                 # /spec-kitty.tasks (not created here)
```

FR-011's "two contracts" are `console-output.md` and `results-recognition.md`. `charter-amendment.md` sets out the wording of a change, as the on-page-results-mirror mission's file of the same name did; it is not a Console-text contract.

### Source Code (repository root)

```
.kittify/charter/charter.md, charter.yaml      # CHANGED: 2.0.0 (major)
site/src/results/console-mirror.ts             # CHANGED: v2 group shape (6 args), v2 banner, drop other-format banners
e2e/
├── fixtures/
│   ├── offline-snippet-before-step8.txt       # REGENERATED at 809caf0f (v2)
│   ├── offline-snippet-after-step8.txt        # REGENERATED at 809caf0f (v2)
│   └── offline-snippets.source.md             # CHANGED: new commit, date, command, builtAt
├── offline-mode.spec.ts                       # CHANGED: v2 headers; groups() renders the full header text
├── results.spec.ts                            # CHANGED: v2 banner wait; v2 stand-ins; new v1-rejection and edge tests
├── layout.spec.ts                             # CHANGED: v2 stand-in and its expected header
├── results-offline.spec.ts, results-setting.spec.ts   # CHANGED: contract pointers in comments only
└── results-helpers.ts, snippets.ts            # unchanged (text is derived from captured arguments)
vite.config.ts                                 # EXPECTED UNCHANGED: its pointers to console-capture.md stay current; edit only a comment that describes shapes
README.md                                      # CHANGED: v2 headers, plain Quadrano filter, Q&A, contract link
docs/release-checks.md                         # CHANGED: one new dated section (FR-009 evidence, SC-002); history untouched
kitty-specs/demo-shop-01M5QW5Y/contracts/datalayer-pushes.md              # +1 "Superseded by …" line
kitty-specs/on-page-results-mirror-01M78JHF/contracts/console-capture.md  # +1 "Superseded by …" line
```

**Structure Decision**: The single static site stays as it is. No file moves and no new source file. The only behaviour change is in `console-mirror.ts`; everything else is checks, fixtures, rules and docs.

## Occurrence classification

The pre-edit review searched the repo for `Console format v1`, `format v1`, `contract v1.0` / `(v1.0)`, v1-style headers (`✓ {event}`, `✗ {event} · …`), the v1 call shape (`'%c?%c %s'` with 4 arguments), and `BANNER_MARK` / `GROUP_SHAPE`. It found 75 format/contract hits in 30 files and 91 header-glyph hits in 13 files. Classification:

| Where | What | Decision |
|---|---|---|
| `.kittify/charter/charter.md` | Policy Summary, QDR-005, Verification, Checklist 6, Regression Vigilance, enforcement table | **Change** to v2 / 1.2 |
| `.kittify/charter/charter.md` | amendment-log rows 1.0.1 and 1.2.0 (v1 wording) | **Keep** (history); add a 2.0.0 row |
| `.kittify/charter/charter.yaml` | QDR-005 `(v1.0)` | **Change** to 1.2 |
| `site/src/results/console-mirror.ts` | `BANNER_MARK`, `GROUP_SHAPE`, arg count, comments | **Change** |
| `e2e/offline-mode.spec.ts` | 7 + 1 expected headers, `groups()` parser, contract pointer | **Change** headers and parser; **keep** every detail line (FR-013) |
| `e2e/results.spec.ts`, `e2e/layout.spec.ts` | `Console format v1` wait; `'%c?%c %s'` stand-ins and the `'? …'` expectations | **Change** |
| `e2e/fixtures/*.txt`, `offline-snippets.source.md` | compiled v1 runtime; provenance | **Regenerate** / **change** |
| `README.md` | lines 49, 54–59, 81, 89–97, 61 (link) | **Change**; line 7 (`every ✓ or ✗ verdict`) is unchanged and still true |
| `docs/release-checks.md` | T051 banner (line 330), result tables (337–365), T046 `⚠` | **Keep** (history); append a new section only |
| `docs/spike/**`, `quadrano-demo-shop-briefing.md` | v1 banner, contract v1.0 | **Keep** (history) |
| `kitty-specs/demo-shop-01M5QW5Y/**`, `on-page-results-mirror-01M78JHF/**`, `byo-gtm-container-01M64PAZ/**` | v1 text in finished missions | **Keep**, except one added line in each of the two named contracts (FR-011) |
| `e2e/playground.spec.ts` line 5 | pointer to `datalayer-pushes.md` for the hero item | **Keep**: push shapes stay governed by that contract |
| `vite.config.ts`, `console-mirror.ts` line 8 | pointers to `console-capture.md` for placement and ES5 safety | **Keep** that pointer, which is still current for those parts. Add a pointer to `results-recognition.md` where shapes are described. |

The bulk-edit review checks the diff against these decisions by path. [occurrence_map.yaml](occurrence_map.yaml) holds the machine form.

## Complexity Tracking

No Charter Check violations to justify.

## Implementation Concern Map

### IC-01 — Charter 2.0.0 and contract hand-over

- **Purpose**: Make every current rule name format v2 and contract 1.2, and give the expected text one current home, so that v2 output is not judged a regression.
- **Relevant requirements**: FR-001, FR-002, FR-011 (the two "Superseded by …" lines), FR-012, C-003, C-006, SC-003
- **Affected surfaces**:
  - `.kittify/charter/charter.md`, `.kittify/charter/charter.yaml`
  - `kitty-specs/demo-shop-01M5QW5Y/contracts/datalayer-pushes.md` (+1 line)
  - `kitty-specs/on-page-results-mirror-01M78JHF/contracts/console-capture.md` (+1 line)
- **Sequencing/depends-on**: none. It must be reviewed first, because the other concerns are reviewed against its rules (spec, Dependencies).
- **Risks**:
  - The section headings Spec Kitty injects must stay exactly as they are.
  - The amendment-log rows 1.0.1 and 1.2.0 keep their v1 wording.
  - `charter.yaml` must agree with `charter.md`.
  - The commit message explains the reasoning (QDR-007).
  - Exact text: [contracts/charter-amendment.md](contracts/charter-amendment.md).

### IC-02 — Results view recognises v2 only

- **Purpose**: Turn the runtime's v2 calls into rows and the "loaded" state, and turn everything else (v1 output, other scripts, look-alikes) into nothing.
- **Relevant requirements**: FR-003, FR-004, FR-005, FR-006, C-001, C-005, NFR-003, NFR-004
- **Affected surfaces**: `site/src/results/console-mirror.ts`, and `vite.config.ts` only if a comment describes recognised shapes
- **Sequencing/depends-on**: IC-01
- **Risks**:
  - The script must stay ES5-safe and self-contained (the build check is unchanged).
  - Recognition must not match on the marker character.
  - Text is still built from the format string only, so a `%c` or `Quadrano · ` inside an event name (an argument) cannot change the shape check or the row text.
  - A non-v2 banner must not fall through to "plain line".
  - Exact rules: [contracts/results-recognition.md](contracts/results-recognition.md).

### IC-03 — v2 snippet fixtures

- **Purpose**: Give the offline and served-snippet checks real v2 snippets for the same Specification.
- **Relevant requirements**: FR-007, C-004, QDR-001
- **Affected surfaces**:
  - `e2e/fixtures/offline-snippet-before-step8.txt`
  - `e2e/fixtures/offline-snippet-after-step8.txt`
  - `e2e/fixtures/offline-snippets.source.md`
- **Sequencing/depends-on**: none for the build itself. It lands with IC-02 and IC-04 so that the e2e suite is never left expecting one format while running the other.
- **Risks**:
  - The fixtures are built in a temporary detached worktree of quadrano-web at `809caf0f`, outside both repos, and the worktree is removed afterwards. The Product Owner's checkout (on `main` at `c44ace3d`, with a local edit) is never touched (DM-01M8STRG1YQNNEBCKB9FVTHP53).
  - The generator is re-authored from the provenance record because the original was never committed. Two checks confirm the same Specification: the rebuilt rule table is byte-identical to the old one, and the old and new fixtures differ only in the runtime body and `builtAt`.
  - Steps: [quickstart.md](quickstart.md#1-rebuild-the-fixtures).

### IC-04 — e2e checks expect v2 and reject v1

- **Purpose**: Make the suite test what the runtime now writes, and prove that each changed check would catch a return to v1.
- **Relevant requirements**: FR-005, FR-006, FR-008, FR-009, FR-013, NFR-002, NFR-003, SC-001, SC-004
- **Affected surfaces**: `e2e/offline-mode.spec.ts`, `e2e/results.spec.ts`, `e2e/layout.spec.ts`, and comments in `e2e/results-offline.spec.ts` and `e2e/results-setting.spec.ts`
- **Sequencing/depends-on**: IC-02, IC-03
- **Risks**:
  - The old `groups()` helper finds the marker with `^%c([✓✗⚠])` and the header at `args[3]`. Both are v1-specific, so it must render the whole header from the call the same way `consoleText` does.
  - The test count must not fall below `main`'s (NFR-002).
  - Every new negative test needs a positive control in the same test.
  - The deliberate v1 runs are never committed; only their recorded output is (IC-06).

### IC-05 — README describes v2

- **Purpose**: Make what a presenter reads match what they see on stage.
- **Relevant requirements**: FR-010, FR-011 (README link), FR-013, NFR-005
- **Affected surfaces**: `README.md`
- **Sequencing/depends-on**: IC-01
- **Risks**:
  - Remove the regex tip completely, and replace it with the plain `Quadrano` filter.
  - The Q&A answer describes v2 as current behaviour.
  - The README's paraphrases of the message lines are kept as they are.
  - The "exact text" link points to [contracts/console-output.md](contracts/console-output.md).

### IC-06 — Release evidence

- **Purpose**: Record the evidence that only a run can give: FR-009's failures against v1, the Product Owner's Chrome filter check (SC-002), and the final sweep.
- **Relevant requirements**: FR-009, SC-002, SC-004, NFR-001, NFR-002, NFR-005
- **Affected surfaces**: `docs/release-checks.md` (one new dated section appended; existing sections untouched)
- **Sequencing/depends-on**: IC-01 … IC-05
- **Risks**:
  - SC-002 needs the Product Owner in desktop Chrome with a v2 snippet, so an agent cannot complete it.
  - The NFR-005 sweep must account for every remaining v1 hit by an occurrence-map "keep" entry.
  - The test count is compared with the mission's spec commit `d007de3` (same code and tests as `main` at `eb53265`).
