---
work_package_id: WP03
title: Results view recognises v2 only
dependencies:
- WP01
requirement_refs:
- FR-003
- FR-004
- FR-005
- FR-006
- C-001
- C-005
- NFR-004
planning_base_branch: feat/console-format-v2
merge_target_branch: feat/console-format-v2
branch_strategy: Planning artifacts for this mission were generated on feat/console-format-v2. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into feat/console-format-v2 unless the human explicitly redirects the landing branch.
base_branch: kitty/mission-console-format-v2-01M8ST2B
base_commit: 4760f3679d2c68798e1071d19b2e9ff8d7367c83
created_at: '2026-12-02T22:17:20.842245+00:00'
subtasks:
- T008
- T009
- T010
- T011
- T012
phase: Phase 2 - Mechanism
agent: ''
history:
- at: '2026-12-01T22:24:36Z'
  actor: system
  action: Prompt generated via /spec-kitty.tasks
agent_profile: frontend-freddy
authoritative_surface: site/src/results/
create_intent: []
execution_mode: code_change
model: ''
owned_files:
- site/src/results/console-mirror.ts
- vite.config.ts
role: implementer
tags: []
task_type: implement
tracker_refs: []
---

# Work Package Prompt: WP03 – Results view recognises v2 only

## ⚡ Do This First: Load Agent Profile

Use the `/spk-charter-profile-load` skill to load the agent profile specified in the frontmatter, and behave according to its guidance before parsing the rest of this prompt.

- **Profile**: `frontend-freddy`
- **Role**: `implementer`
- **Agent/tool**: `claude`

If no profile is specified, run `spec-kitty agent profile list` and select the best match for this work package's `task_type` and `authoritative_surface`.

---

## ⚠️ IMPORTANT: Review Feedback

- **Has review feedback?** Check the `review_ref` field in the event log (`spec-kitty agent tasks status --mission console-format-v2-01M8ST2B`) or the Activity Log below.
- **You must address all feedback** before your work is complete.
- **Report progress** in the Activity Log as you address each item.

---

## Markdown Formatting

Wrap HTML/XML tags in backticks. Use language identifiers in code blocks.

---

## Objectives & Success Criteria

Change the inline capture script `site/src/results/console-mirror.ts` so the Results view:

- opens a row **only** for a `groupCollapsed` call in the v2 shape: **exactly 6 arguments**, first argument matching `/^%cQuadrano%c · %c[\s\S]%c %s$/` (FR-003);
- treats **only** a banner containing ` · Console format v2 · ` as "Quadrano has loaded" (FR-004);
- does **nothing** for a banner naming any other format (no row, `bannerSeen` unchanged) and nothing for a v1 4-argument group (FR-005, C-001);
- keeps other scripts' output out, as today (FR-006).

The authority is [`contracts/results-recognition.md`](../contracts/results-recognition.md). Its "Shapes recognised" and "Examples" tables are the acceptance tests for this WP.

**Done when**:

- Every row of the contract's Examples table gives the stated result (T012's throwaway run).
- `pnpm gates` passes, including the build's existing inline-safety check (no imports, no exports, no closing script tag, ES5-safe syntax) with 0 findings (NFR-004).
- `pnpm verify:results` passes (the no-console lint exception is still one file wide).
- There is no v1 code path: no `length === 4`, no `Console format v1`, no "either format" branch (C-001).
- No constant or regex holds a verdict mark (`✓`, `✗`, `⚠`) or verdict wording (C-005, demo-shop FR-017 lint).

## Context & Constraints

- **Runtime calls at quadrano-web `809caf0f`** (research R-01; contract 1.2 §5):
  ```js
  console.info("%cQuadrano%c · Specification %s · Version %s · Console format v2 · watching %s", brand, "", specId, version, dataLayerName)
  console.groupCollapsed("%cQuadrano%c · %c" + marker + "%c %s", brand, "", verdictStyle, "", header)   // 6 arguments
  ```
  Lines inside a group (`console.log(line)`, `console.log("Pushed:", obj)`, `groupEnd`) are unchanged from v1, so `copyLog`, `copyGroup` and `copyGroupEnd` do not change.
- **Research R-02** (group rule), **R-03** (banner order and why a v1 banner must not fall through to "plain line"), **data-model.md** (banner state transitions: `NotLoaded → Loaded` only on v2; `Loaded` never reverts).
- **ES5-safe and self-contained**: the `quadrano-gtm` Vite plugin inlines this file first in `<head>`. Keep `var`, function expressions, no arrow functions, no `let`/`const`, no template literals, no `includes`/`startsWith` (use `indexOf`), no spread. The existing eslint-disable comment explains this.
- **C-005**: the marker is matched as `[\s\S]` (any one UTF-16 code unit). Never match on `✓`, `✗` or `⚠`.
- **NFR-003**: the wrappers call the original method first and copy afterwards inside `try/catch`. Do not change `wrap()`.
- **Text building is unchanged**: `textOf` reads only the format string; a `%c`, `%s` or `Quadrano · ` inside an event name arrives as an argument and is printed as text. Do not change `textOf`.
- **Occurrence map**: `code_symbols: rename`. `vite.config.ts` comments cite `console-capture.md` for placement and ES5 safety; those pointers are still correct and stay (plan, Occurrence classification, last row).

### Expected state of the e2e suite during this WP

The committed e2e checks still expect v1 (stand-ins in the 4-argument shape, a `Console format v1` banner wait, v1 fixtures). After this change they **will fail** until WP04 (fixtures) and WP06 (checks) land. That is expected and is not a reason to keep any v1 path. e2e is a non-gate check; `pnpm gates` must still pass on every commit (NFR-001). Do not edit any `e2e/` file in this WP; they belong to WP05/WP06.

## Branch Strategy

- **Planning base branch**: `feat/console-format-v2`
- **Final merge target**: `feat/console-format-v2`
- Execution worktrees are allocated per computed lane from `lanes.json`.

```bash
spec-kitty agent action implement WP03 --agent <name> --mission console-format-v2-01M8ST2B
```

## Subtasks & Detailed Guidance

### Subtask T008 – Replace the recognition constants

**Purpose**: Hold the v2 shapes in named constants that a reviewer can compare with the contract's Constants table.

**Steps**:
1. In `console-mirror.ts` (currently lines 55–58):
   ```ts
   // Product and format names; none is a verdict (FR-014).
   var BRAND = '%cQuadrano%c · ';
   var BANNER_MARK = 'Console format v1';
   var GROUP_SHAPE = /^%c[\s\S]%c %s$/;
   ```
   becomes:
   ```ts
   // Product and format names; none is a verdict (demo-shop FR-017).
   // Shapes: kitty-specs/console-format-v2-01M8ST2B/contracts/results-recognition.md
   var BRAND = '%cQuadrano%c · ';
   var BANNER_MARK = ' · Console format v2 · ';
   var ANY_BANNER = ' · Console format ';
   var GROUP_SHAPE = /^%cQuadrano%c · %c[\s\S]%c %s$/;
   ```
2. Keep the `·` as U+00B7 MIDDLE DOT with one ASCII space each side. Do not escape it as `·` unless the existing file does; it currently uses the literal character.
3. Check the existing `(FR-014)` reference in that comment: it referred to the on-page-results-mirror mission's requirement. If you change the comment, cite the rule by its stable name (demo-shop FR-017, the "shop never judges" rule, as the Charter's enforcement table does). If unsure, keep the original reference and only add the shapes pointer.
4. Literal regex, not one built from `BRAND` (R-02 leaves this to you; a literal is easier to review against the contract).

**Files**: `site/src/results/console-mirror.ts`

**Validation**:
- [ ] Constants equal the contract's Constants table character for character.
- [ ] `rg -n "[✓✗⚠]" site/src/results/console-mirror.ts` returns nothing.

### Subtask T009 – Banner handling in `copyInfoWarn`

**Purpose**: Only a v2 banner sets "loaded"; a banner in any other format has no effect at all (FR-004, FR-005). Without step 2 below, a v1 banner starts with `BRAND`, misses `BANNER_MARK`, and falls through to "plain line", becoming a row — that would break FR-005 (R-03 finding).

**Steps** — order matters:
```ts
function copyInfoWarn(args: IArguments): void {
  var first: unknown = args[0];
  if (typeof first !== 'string') {
    return;
  }
  if (first.indexOf(BRAND) !== 0) {
    return;
  }
  if (first.indexOf(BANNER_MARK) !== -1) {
    if (!results.bannerSeen) {
      results.bannerSeen = true;
      notify();
    }
    return;
  }
  if (first.indexOf(ANY_BANNER) !== -1) {
    // A banner in another format: no row, not loaded (C-001, FR-005).
    return;
  }
  if (open === null) {
    addEntry({ kind: 'line', text: textOf(args) });
  }
}
```

**Notes**:
- The check reads the **format string** (`args[0]`) only. A data-layer name or Specification ID is an argument, so it cannot inject ` · Console format ` into the check.
- `Console format` appears only in the runtime's banner format text (contract 1.2 §5.4, message type 1). The noEventDefinition, secondSpecification, dataLayerMissing and checkFailed texts never contain it, so plain lines are unaffected.
- `bannerSeen` never goes back to false.

**Validation** (T012 runs these):
- [ ] v2 banner → `bannerSeen === true`, 0 entries.
- [ ] v1 banner → `bannerSeen === false`, 0 entries.
- [ ] `%cQuadrano%c · No Event Definition for "%s".` → one plain entry `Quadrano · No Event Definition for "x".`

### Subtask T010 – Push group recognition in `copyGroupCollapsed`

**Purpose**: Open a result only for the v2 call shape (FR-003, FR-005, FR-006).

**Steps**:
1. Change the condition (currently line 149) from `args.length === 4` to `args.length === 6`. Keep `typeof first === 'string' && GROUP_SHAPE.test(first)`.
2. Leave the `open !== null → foreignDepth += 1` branch as it is: a nested group inside a result is still a foreign group.
3. The header is still `textOf(args)`, which yields `Quadrano · ✓ purchase` for the runtime's call (the label comes from the format text, the two empty styles drop out).

**Why exactly 6 and not "≥ 4"**: accepting 4 would be v1 support (C-001). Checking the style arguments' values is rejected too (contract §5.1: styles are cosmetic and not part of the contract).

**Validation** (T012):
- [ ] `groupCollapsed('%cQuadrano%c · %c✗%c %s', b, '', v, '', 'purchase · 1 error, 1 warning')` → row header `Quadrano · ✗ purchase · 1 error, 1 warning`.
- [ ] `groupCollapsed('%c✓%c %s', v, '', 'purchase')` (v1) → nothing.
- [ ] `groupCollapsed('Quadrano · ✓ purchase')` (look-alike) → nothing.
- [ ] `groupCollapsed('%cQuadrano%c · %c✓%c %s', b, '', v, '', '%cQuadrano · %s')` → header `Quadrano · ✓ %cQuadrano · %s`.

### Subtask T011 – Comment pointers

**Purpose**: Point readers at the current contract for shapes, and keep the still-current pointers.

**Steps**:
1. File header comment (lines 1–7): it lists the on-page-results-mirror FRs. Add one line naming this mission, e.g. ` * Recognises Console output format v2 only (console-format-v2-01M8ST2B, contracts/results-recognition.md).` Keep the ES5/inline sentence.
2. Line 8's eslint-disable comment cites `contracts/console-capture.md` for ES5 safety. **Keep it**: that contract still governs ES5 safety (R-04).
3. `vite.config.ts` lines 8, 81, 157 cite `console-capture.md` for placement and ES5 safety. **Leave them** unless one of them describes recognised shapes (none does at planning time). If you change nothing in `vite.config.ts`, say so in the Activity Log; that is the expected outcome.

**Files**: `site/src/results/console-mirror.ts`, possibly `vite.config.ts` (comments only, never build logic)

**Validation**:
- [ ] `git diff vite.config.ts` is empty or comments-only.
- [ ] No comment says "format v1" as current behaviour.

### Subtask T012 – Verify

**Purpose**: Prove the contract's Examples table, gates and inline safety before review, without touching `e2e/` files owned by other WPs.

**Steps**:
1. `pnpm gates` — all 4 gates pass. The build step runs the existing inline-safety check on this file (NFR-004).
2. `pnpm verify:results` — passes.
3. **Throwaway contract run (never committed).** Create `e2e/zz-wp03-throwaway.spec.ts` that, for each case, opens the page with `?results=on` (use `openWithResults` from `./results-helpers.ts`), runs the calls with `page.evaluate`, and reads `window.__demoShopResults` (`bannerSeen`, `entries`). Cover every row of the contract's Examples table plus:
   - v2 banner after a v1 banner → loaded;
   - a v1 banner after a v2 banner → still loaded, no row;
   - a foreign `console.group('x')` nested inside a v2 result is dropped and the result's own lines kept.
   Sketch:
   ```ts
   import { expect, test } from './fixtures.ts';
   import { openWithResults } from './results-helpers.ts';

   test('wp03: v1 group adds nothing, v2 group adds a row', async ({ page }) => {
     await openWithResults(page);
     const entries = await page.evaluate(() => {
       console.groupCollapsed('%c✓%c %s', 'color:#070', '', 'purchase');
       console.groupEnd();
       console.groupCollapsed('%cQuadrano%c · %c✓%c %s', 'font-weight:bold', '', 'color:#070', '', 'purchase');
       console.groupEnd();
       return window.__demoShopResults?.entries.map((e) => (e.kind === 'group' ? e.header : e.text));
     });
     expect(entries).toEqual(['Quadrano · ✓ purchase']);
   });
   ```
   Run it with `pnpm exec playwright test e2e/zz-wp03-throwaway.spec.ts --project=chromium`. Paste the pass summary into the Activity Log, then **delete the file** and confirm `git status` does not list it.
4. Optional: run the committed `e2e/results.spec.ts` and note which tests fail and why (v1 stand-ins, v1 banner wait). Record that as expected-red for WP06, not as a defect.
5. Commit:
   ```
   feat(WP03): Results view recognises Console output format v2 only

   Push groups open only in the v2 call shape (6 arguments,
   %cQuadrano%c · %c<marker>%c %s); only a "Console format v2" banner counts as
   loaded; a banner in any other format is dropped. No v1 path (C-001).

   Agent: <name>
   ```

**Validation**:
- [ ] Gates and `verify:results` green.
- [ ] Throwaway run green, file deleted.

## Test Strategy

The durable e2e coverage for this behaviour is written in WP06 (v1 rejection, look-alike, hostile event name, nested foreign group) and WP05 (fixture headers). This WP proves behaviour with a throwaway run against the contract's Examples so the reviewer can see it works before WP06 exists.

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| ES5-unsafe syntax breaks the inline build check | Keep the file's existing style (`var`, `indexOf`); `pnpm gates` runs the check |
| v1 banner becomes a plain row | `ANY_BANNER` branch before the plain-line branch (T009) |
| Matching on the marker | `[\s\S]`; grep for `✓✗⚠` returns nothing |
| Throwaway spec committed | Delete it; reviewer checks `git show --stat` |
| Changing `textOf`/`wrap` and breaking NFR-003 | Both are out of scope; diff should not touch them |

## Review Guidance

- Compare the constants and the two changed functions with `contracts/results-recognition.md` line by line.
- Confirm no v1 code path exists (`rg -n "length === 4|format v1" site/`).
- Re-run `pnpm gates` and `pnpm verify:results`.
- Optionally re-create the throwaway spec from the Activity Log and run it.
- Accept a red committed e2e suite in this WP only where the failure is a v1 expectation that WP05/WP06 own.

## Activity Log

- 2026-12-01T22:24:36Z – system – Prompt created.
