---
work_package_id: WP06
title: 'Results and layout checks: v2 stand-ins and v1 rejection'
dependencies:
- WP01
- WP03
- WP04
requirement_refs:
- FR-003
- FR-004
- FR-005
- FR-006
- FR-008
- FR-009
- NFR-002
- NFR-003
- SC-001
planning_base_branch: feat/console-format-v2
merge_target_branch: feat/console-format-v2
branch_strategy: Planning artifacts for this mission were generated on feat/console-format-v2. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into feat/console-format-v2 unless the human explicitly redirects the landing branch.
base_branch: kitty/mission-console-format-v2-01M8ST2B
base_commit: c3ea0d5c921a8bb0f5c766282b6e8718fa4e7eeb
created_at: '2026-12-02T22:53:16.838016+00:00'
subtasks:
- T022
- T023
- T024
- T025
- T026
phase: Phase 3 - Checks
agent: ''
history:
- at: '2026-12-01T22:24:36Z'
  actor: system
  action: Prompt generated via /spec-kitty.tasks
agent_profile: frontend-freddy
authoritative_surface: e2e/
create_intent: []
execution_mode: code_change
model: ''
owned_files:
- e2e/results.spec.ts
- e2e/layout.spec.ts
- e2e/results-offline.spec.ts
- e2e/results-setting.spec.ts
role: implementer
tags: []
task_type: implement
tracker_refs: []
---

# Work Package Prompt: WP06 – Results and layout checks: v2 stand-ins and v1 rejection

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

Bring the Results view checks to format v2 and add the checks that would catch a return to v1:

1. The banner wait in the view-on/view-off test waits for `Console format v2` (FR-008).
2. Every stand-in runtime group in `results.spec.ts` and `layout.spec.ts` uses the v2 6-argument call shape, and its expected header gains the `Quadrano · ` label (FR-008).
3. New tests, each with a **positive control in the same test**:
   - a v1-shaped group adds no row; the next v2 group does (FR-005);
   - a v1-shaped banner leaves "Quadrano hasn't loaded" and adds no row; a v2 banner afterwards sets loaded (FR-005, FR-004);
   - a look-alike group (v2 text, wrong argument count) adds no row; the runtime's own group does (FR-006);
   - an event name holding `%c` and `Quadrano · ` is shown verbatim in the header (spec edge case).
4. Comment pointers in the four spec files name this mission's contracts where they describe recognised shapes or Console text.
5. The full suite passes with 0 failed, 0 skipped and a test count ≥ the `d007de3` baseline (NFR-002), and each changed or new assertion is shown to fail against v1 output (FR-009).

**Done when** all of the above hold, the three breaks in T026 are recorded in the Activity Log, and the commit contains only owned files.

## Context & Constraints

- **Recognition rules**: [`contracts/results-recognition.md`](../contracts/results-recognition.md). Its "Checks (e2e)" table lists exactly what this WP must prove. WP03 implemented the behaviour.
- **This suite's rule** (`results.spec.ts` header): expected text comes from Console arguments captured in the same run, never from strings typed into the test. The only typed strings are the shop's own copy, button names, and **text the test itself wrote to the Console**. Stand-in headers are text the test wrote, so typing `Quadrano · ? x` is allowed; runtime headers must still be derived via `expectedResults(calls)`.
- **Charter, Verification that proves something**: a check that can never fail is removed; every negative check is paired with a positive control in the same test.
- **Stand-in shape**: `console.groupCollapsed('%cQuadrano%c · %c?%c %s', '', '', '', '', text)` renders as `Quadrano · ? {text}` (contract Examples, row 2). `?` is a neutral marker; never use `✓`/`✗`/`⚠` in a stand-in, so the test never looks like a shop verdict.
- **v1 shapes for the negative tests** (history, from the on-page-results-mirror contract and the v1 runtime):
  - group: `console.groupCollapsed('%c✓%c %s', 'color:#070', '', 'purchase')` (4 arguments);
  - banner: `console.info('%cQuadrano%c · Specification %s · Version %s · Console format v1 · watching %s', 'font-weight:bold', '', 'abcd2345efgh', 'local', 'dataLayer')`.
- **v2 banner** for controls: the same call with `Console format v2`.
- **`e2e/results-helpers.ts` and `e2e/snippets.ts` do not change** (plan, Project Structure). `waitForBanner()` reads `bannerSeen`, which WP03 now sets only for v2.
- **Fixtures**: WP04's v2 fixtures are served by `serveSnippetAsGtm()`.
- **Do not edit** `e2e/offline-mode.spec.ts` (WP05) or `e2e/playground.spec.ts` (occurrence map: `do_not_change`; it asserts push shapes only).
- **Lint**: `pnpm lint` covers `e2e/**` with typescript-eslint; keep the file's existing style (`must()`, explicit types).

## Branch Strategy

- **Planning base branch**: `feat/console-format-v2`
- **Final merge target**: `feat/console-format-v2`
- Execution worktrees are allocated per computed lane from `lanes.json`; this WP's lane includes WP03 and WP04.

```bash
spec-kitty agent action implement WP06 --agent <name> --mission console-format-v2-01M8ST2B
```

## Subtasks & Detailed Guidance

### Subtask T022 – Banner wait and contract pointers

**Steps**:
1. `e2e/results.spec.ts` line ~443, in `the Console records for the 7 presses are equal with the view on and off`:
   ```ts
   message.type() === 'info' && message.text().includes('Console format v1'),
   ```
   → `'Console format v2'`. Playwright's `text()` keeps the format text, so `Console format v2` is present verbatim.
2. Header comments:
   - `results.spec.ts` lines 26–28 cite `contracts/results-view.md, contracts/console-capture.md`. Add `console-format-v2-01M8ST2B contracts/results-recognition.md` as the source of recognised shapes. Keep `results-view.md` (view behaviour) and `console-capture.md` (placement and page interface still govern).
   - `results-setting.spec.ts` line 26 and `results-offline.spec.ts` line 17: these tests are about the setting, the link and capture placement, which `console-capture.md` still governs. Change a pointer **only** where the comment is about recognised shapes or Console text; otherwise leave it and note "pointer still current" in the Activity Log. (Plan: "comment-only edits"; R-04 explains which parts still govern.)
   - `layout.spec.ts`: no contract pointer at planning time; none needed.

**Validation**:
- [ ] `rg -n "format v1" e2e/` returns only the deliberately v1-shaped banner calls inside the new Test B (T024). Those are Console text the test writes to prove rejection, not current-behaviour text; WP08's NFR-005 sweep accounts for them.

### Subtask T023 – Stand-ins to the v2 shape

**Purpose**: Every stand-in that should become a row must now be in the v2 shape, or the view would (correctly) ignore it.

**Occurrences** (line numbers at planning time):

| File | Line | Old | New |
|---|---|---|---|
| `results.spec.ts` | 341 | `console.groupCollapsed('%c?%c %s', '', '', 'outer header');` | `console.groupCollapsed('%cQuadrano%c · %c?%c %s', '', '', '', '', 'outer header');` |
| `results.spec.ts` | 352 | `toHaveText('? outer header')` | `toHaveText('Quadrano · ? outer header')` |
| `results.spec.ts` | 472 | `console.groupCollapsed('%c?%c %s', '', '', \`entry ${n}\`);` | 6-argument form with the same text |
| `results.spec.ts` | 479–480 | `'? entry 51'`, `'? entry 2'` | `'Quadrano · ? entry 51'`, `'Quadrano · ? entry 2'` |
| `results.spec.ts` | 491 | `console.groupCollapsed('%c?%c %s', '', '', 'before mount');` | 6-argument form |
| `results.spec.ts` | 500–501 | `'? before mount'` (header and `#results-status`) | `'Quadrano · ? before mount'` |
| `layout.spec.ts` | 164 | `console.groupCollapsed('%c?%c %s', '', '', text);` | 6-argument form |
| `layout.spec.ts` | 174 | `` expect(header).toBe(`? ${'?'.repeat(400)}`); `` | `` expect(header).toBe(`Quadrano · ? ${'?'.repeat(400)}`); `` |

**Steps**:
1. Find every stand-in with `rg -n "'%c\?%c %s'" e2e/` and convert each. The table is the expected set; if `rg` finds more, convert those too and list them in the Activity Log.
2. `#results-status` (line 501) shows the newest header; it gets the label too because it repeats the row's header.
3. In the `layout.spec.ts` long-text test, the header length grows by 11 characters (`Quadrano · `). The test asserts no horizontal overflow; that must still hold (it wraps). Do not change the overflow assertions.

**Validation**:
- [ ] `rg -n "'%c\?%c %s'" e2e/` returns nothing.
- [ ] `pnpm exec playwright test e2e/results.spec.ts e2e/layout.spec.ts --project=chromium` passes.

### Subtask T024 – New tests: v1 group and v1 banner add nothing

**Purpose**: FR-005 with controls. These are the checks that fail if someone restores v1 recognition.

**Test A** (`results.spec.ts`):
```ts
test('a v1-shaped group adds no row; the next v2 group does', async ({ page }) => {
  await openWithResults(page);
  await openMenu(page);

  await page.evaluate(() => {
    console.groupCollapsed('%c✓%c %s', 'color:#070', '', 'purchase');
    console.log('a v1 line');
    console.groupEnd();
  });
  expect(await rowCount(page)).toBe(0);

  // Control: the same content in the v2 call shape is a row.
  await page.evaluate(() => {
    console.groupCollapsed('%cQuadrano%c · %c?%c %s', '', '', '', '', 'v2 control');
    console.groupEnd();
  });
  await expect(page.locator('li.results__row')).toHaveCount(1);
  await expect(page.locator('summary.results__header').nth(0)).toHaveText('Quadrano · ? v2 control');
});
```
Note the v1 call uses `✓` only because that is the literal v1 shape being rejected; it is Console text the test writes, not a shop verdict (the FR-017 lint covers `site/**` only). Placing the 0-row check *before* the control matters: if the v1 group had become a row, the count would be 1 before the control and 2 after.

**Test B**:
```ts
test('a v1-shaped banner is not "loaded" and adds no row; a v2 banner is', async ({ page }) => {
  await openWithResults(page);          // empty gtm.js stub: no runtime
  await openMenu(page);
  await expect(page.locator('p.results__empty')).toHaveText(BANNER_NOT_SEEN);

  await page.evaluate(() => {
    console.info('%cQuadrano%c · Specification %s · Version %s · Console format v1 · watching %s',
      'font-weight:bold', '', 'abcd2345efgh', 'local', 'dataLayer');
  });
  expect(await page.evaluate(() => window.__demoShopResults?.bannerSeen)).toBe(false);
  await expect(page.locator('p.results__empty')).toHaveText(BANNER_NOT_SEEN);
  expect(await rowCount(page)).toBe(0);

  // Control: the v2 banner turns the state into "No output yet", with no row.
  await page.evaluate(() => {
    console.info('%cQuadrano%c · Specification %s · Version %s · Console format v2 · watching %s',
      'font-weight:bold', '', 'abcd2345efgh', 'local', 'dataLayer');
  });
  await expect(page.locator('p.results__empty')).toHaveText(NO_OUTPUT_YET);
  expect(await rowCount(page)).toBe(0);

  // Once loaded, a later v1 banner still adds no row.
  await page.evaluate(() => {
    console.info('%cQuadrano%c · Specification %s · Version %s · Console format v1 · watching %s',
      'font-weight:bold', '', 'abcd2345efgh', 'local', 'dataLayer');
  });
  expect(await rowCount(page)).toBe(0);
});
```
Wait for any asynchronous render before asserting "still empty": the menu updates through the `listen` callback, which runs synchronously inside the Console wrapper, so the `bannerSeen` read is reliable immediately. If you find the DOM lags, assert on `bannerSeen` and the empty text with `expect(...).toHaveText` (which retries), never with a sleep.

**Validation**:
- [ ] Both tests pass with WP03's capture script.
- [ ] Both fail with `d007de3`'s capture script (T026 break b).

### Subtask T025 – New tests: look-alike group and hostile event name

**Test C** (FR-006 with control; extend or sit beside the existing "another script's Console output stays out of Results"):
```ts
test('a group that imitates the v2 text but not the call shape adds no row', async ({ page }) => {
  await serveSnippetAsGtm(page);
  await openWithResults(page);
  await waitForBanner(page);
  await openMenu(page);

  await page.evaluate(() => {
    console.groupCollapsed('Quadrano · ✓ purchase');                         // 1 argument
    console.groupEnd();
    console.groupCollapsed('%cQuadrano%c · %c✓%c %s', '', '', '', 'purchase'); // 5 arguments
    console.groupEnd();
  });
  expect(await rowCount(page)).toBe(0);

  // Control: the runtime's own group for the next press does appear.
  const calls = await recordConsole(page, async () => {
    await page.getByRole('button', { name: 'add_to_cart', exact: true }).click();
    await expect(page.locator('li.results__row')).toHaveCount(1);
  });
  const results = expectedResults(calls);
  expect(results).toHaveLength(1);
  expectRowMatches(await readRow(page, 0), must(results[0], 'expected result'));
});
```

**Test D** (spec edge case: `%c`, `%s` or `Quadrano · ` inside an event name):
```ts
test('an event name holding %c and "Quadrano · " is shown verbatim', async ({ page }) => {
  await openWithResults(page);
  await page.evaluate(() => {
    console.groupCollapsed('%cQuadrano%c · %c?%c %s', '', '', '', '', '%cQuadrano · %s');
    console.groupEnd();
  });
  await openMenu(page);
  await expect(page.locator('li.results__row')).toHaveCount(1);
  await expect(page.locator('summary.results__header').nth(0)).toHaveText('Quadrano · ? %cQuadrano · %s');
});
```
The positive outcome (one row with the exact text) is itself the control; a broken renderer would either drop the row or eat the `%c`.

Optionally, if it is cheap, add a runtime-driven variant pushing `{ event: '%cQuadrano · %s' }` with the served snippet; the runtime will not find an Event Definition, so it writes an info line rather than a group. Only add it if it proves something Test D does not.

**Validation**:
- [ ] Tests C and D pass.
- [ ] Test C fails if the arg-count check is removed (covered by T026 break b, since v1's script accepts 4 arguments only — record whether C fails there; if it does not, add a note and rely on the reviewer's inspection, because C targets FR-006, which v1 also met).

### Subtask T026 – Full run, count, and prove-fail runs

**Steps**:
1. Full suite:
   ```bash
   pnpm gates
   pnpm test:e2e          # chromium, container-x10, offline
   ```
   Expect 0 failed, 0 skipped. If `offline-mode.spec.ts` (WP05) is not in your lane yet and fails on v1 headers, record that and run `pnpm test:e2e --project=chromium --project=container-x10` plus `pnpm exec playwright test e2e/results-offline.spec.ts --project=offline`; WP08 runs everything on the merged tree.
2. NFR-002 count (quickstart §2):
   ```bash
   BASE="$(mktemp -d)/shop-d007de3"
   git worktree add --detach "$BASE" d007de3
   (cd "$BASE" && pnpm install --frozen-lockfile && pnpm exec playwright test --list | tail -1)
   git worktree remove --force "$BASE"
   pnpm exec playwright test --list | tail -1
   ```
   The new total must be ≥ the baseline (it should be baseline + 4 × the number of projects that run `results.spec.ts`).
3. **Break b — v1 capture script** (quickstart §3b):
   ```bash
   git show d007de3:site/src/results/console-mirror.ts > site/src/results/console-mirror.ts
   pnpm exec playwright test e2e/results.spec.ts e2e/layout.spec.ts --project=chromium
   git checkout -- site/src/results/console-mirror.ts
   ```
   Expected failures: Test A (v1 group became a row), Test B (v1 banner set loaded), and every served-snippet test that waits for the banner (v1 script waits for `Console format v1`, so `bannerSeen` never turns true against the v2 fixtures), plus every converted stand-in test (the v1 script rejects 6-argument groups).
4. **Break c — v1 stand-ins** (quickstart §3c): temporarily rewrite each converted stand-in back to `'%c?%c %s', '', '', x` (a `sed` over the two files, or by hand), run the same command, then `git checkout -- e2e/results.spec.ts e2e/layout.spec.ts` **only after** saving your real edits elsewhere — safer: commit your real work first, make the break on top, run, then `git checkout -- e2e/`. Expected: each converted stand-in test fails (no row, or header mismatch).
5. **Break a — v1 fixtures** for the banner wait and served-snippet row tests (quickstart §3a):
   ```bash
   git show d007de3:e2e/fixtures/offline-snippet-before-step8.txt > e2e/fixtures/offline-snippet-before-step8.txt
   pnpm exec playwright test e2e/results.spec.ts --project=chromium -g "equal with the view on and off|playground press|own container|banner"
   git checkout -- e2e/fixtures/
   ```
   Expected: the view-on/off test times out waiting for `Console format v2`; served-snippet tests time out in `waitForBanner`.
6. For each break, record in the Activity Log: command, failing test names, `failed/expected`. WP08 re-runs these on the merged tree for `docs/release-checks.md`.
7. Confirm `git status` is clean apart from your intended edits; commit (stage by name):
   ```
   test(WP06): Results view checks expect Console output format v2

   Stand-ins use the v2 6-argument call shape; the view-on/off test waits for
   the v2 banner. New checks: a v1 group and a v1 banner add nothing, a
   look-alike group adds nothing, and a hostile event name renders verbatim,
   each with a control. Shown to fail against v1 output (FR-009).

   Agent: <name>
   ```

**Validation**:
- [ ] Full-suite summary, baseline count and new count recorded.
- [ ] Three break records.
- [ ] No break committed (`git show --stat HEAD` lists only owned files).

## Test Strategy

This WP is the durable test coverage for FR-003–FR-006 and NFR-003. Every new negative assertion has a positive control in the same test. Every changed assertion has a recorded v1 failure.

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| A negative test that can never fail | Each is run against `d007de3`'s capture script (break b) |
| Typed runtime text creeps in | Runtime headers come only from `expectedResults(calls)`; typed text is limited to stand-ins the test wrote |
| A converted stand-in missed | `rg "'%c\?%c %s'" e2e/` must be empty |
| Losing real edits while reverting a break | Commit first, break on top, `git checkout -- e2e/` |
| Test count drops | NFR-002 baseline comparison |
| Flaky "still empty" checks | Use `bannerSeen` reads and retrying `toHaveText`, never sleeps |

## Review Guidance

- Re-run the full suite and at least break b yourself.
- Check each new test has its control in the same test body and the control would fail if the behaviour broke.
- Check the stand-in table above against the diff.
- Confirm comment pointer changes are comment-only and consistent with R-04's split.

## Activity Log

- 2026-12-01T22:24:36Z – system – Prompt created.
