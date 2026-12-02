---
work_package_id: WP05
title: Offline-mode checks expect v2 headers
dependencies:
- WP01
- WP04
requirement_refs:
- FR-008
- FR-009
- FR-013
planning_base_branch: feat/console-format-v2
merge_target_branch: feat/console-format-v2
branch_strategy: Planning artifacts for this mission were generated on feat/console-format-v2. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into feat/console-format-v2 unless the human explicitly redirects the landing branch.
base_branch: kitty/mission-console-format-v2-01M8ST2B
base_commit: 339d56d0dcd0ce7b6edc90b8fff9059094bbf2c1
created_at: '2026-12-02T22:38:31.512069+00:00'
subtasks:
- T018
- T019
- T020
- T021
phase: Phase 3 - Checks
agent: ''
history:
- at: '2026-12-01T22:24:36Z'
  actor: system
  action: Prompt generated via /spec-kitty.tasks
agent_profile: frontend-freddy
authoritative_surface: e2e/offline-mode.spec.ts
create_intent: []
execution_mode: code_change
model: ''
owned_files:
- e2e/offline-mode.spec.ts
role: implementer
tags: []
task_type: implement
tracker_refs: []
---

# Work Package Prompt: WP05 – Offline-mode checks expect v2 headers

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

Make `e2e/offline-mode.spec.ts` test what the v2 runtime now writes: the **whole visible header**, `Quadrano · ` label included, for the 7 playground buttons (before step 8) and the after-step-8 coupon case (FR-008), with **every message line exactly as before** (FR-013). Then prove each changed assertion fails against v1 output (FR-009).

**Done when**:

- `groups()` renders each `startGroupCollapsed` record by the Console's own rule (each `%c` dropped with its argument, each `%s` filled) and no longer reads a fixed argument index or matches the marker.
- `EXPECTED_SCENARIOS[*].group` and the coupon test's expectation are the v2 headers from [`contracts/console-output.md`](../contracts/console-output.md), typed verbatim.
- Every `details` array is byte-for-byte unchanged.
- The header comment points at this mission's `console-output.md` (and still at demo-shop `datalayer-pushes.md` for push shapes, if it mentions shapes).
- `pnpm exec playwright test e2e/offline-mode.spec.ts --project=offline` passes with 0 failed and 0 skipped (the whole offline project also needs WP03, and WP08 runs it; see Context).
- With the v1 fixtures restored temporarily, both header tests fail on the missing `Quadrano · ` label; the evidence is in the Activity Log; the break is reverted and never committed.

## Context & Constraints

- **Research R-06**: the old `groups()` takes the marker from `^%c([✓✗⚠])` and the header from `args[3]`. Both are v1-specific. Against v2 it would fall back to Playwright's unsubstituted `text()`. Hard-coding `args[5]` is rejected: it would still pass if the label vanished from the format text, so it could not catch a return to v1.
- **This file's design**: "The expected Console groups and lines are the shop's own contract, verbatim … not a copy of the runtime's wording." So expected strings are typed from the contract, unlike `results.spec.ts`, which derives them from captured arguments.
- **FR-013**: the five broken-scenario messages and the coupon line are unchanged. Do not touch the `details` arrays or `detailLines()`.
- **`mentionsQuadrano()`** (`/Quadrano|[✓✗⚠]/` on `record.text`) is a negative check used where no runtime runs. It stays as it is and remains correct for v2.
- **Fixtures**: WP04 has regenerated both fixtures as v2. `SNIPPET_*` in `e2e/snippets.ts` reads them; `snippets.ts` does not change.
- **The `offline` Playwright project** runs `offline-mode.spec.ts` and `results-offline.spec.ts`. The latter exercises the capture script (WP03). If your lane does not include WP03 yet, run `offline-mode.spec.ts` alone (`pnpm exec playwright test e2e/offline-mode.spec.ts --project=offline`) and say so in the Activity Log; WP08 runs the whole project on the merged tree.
- **Do not edit** `e2e/results-helpers.ts` (owned by no WP; it is unchanged by plan) — import from it instead.
- **C-005 / FR-017 lint** applies to `site/**`, not `e2e/**`, so typed `✓`/`✗` in this test file are fine (they already exist).

## Branch Strategy

- **Planning base branch**: `feat/console-format-v2`
- **Final merge target**: `feat/console-format-v2`
- Execution worktrees are allocated per computed lane from `lanes.json`.

```bash
spec-kitty agent action implement WP05 --agent <name> --mission console-format-v2-01M8ST2B
```

## Subtasks & Detailed Guidance

### Subtask T018 – Rewrite `groups()` to render the full header

**Purpose**: Compare the whole visible line, so a missing label fails the check.

**Steps**:
1. Import the existing renderer: `import { consoleText } from './results-helpers.ts';`. It implements exactly the rule needed (`%c` dropped, `%s` filled, from `args[0]`).
2. Replace `groups()` (currently lines 116–137):
   ```ts
   /**
    * The visible group line, rendered by the Console's own rule (each `%c`
    * dropped with its argument, each `%s` filled). Playwright's `text()` does
    * not substitute `%c`, so the line is rendered from the captured arguments.
    */
   function groups(records: ConsoleRecord[]): string[] {
     return records
       .filter((record) => record.type === 'startGroupCollapsed')
       .map((record) => (record.args.length > 0 ? consoleText(record.args) : record.text));
   }
   ```
3. `captureConsole` already stringifies each argument (`String(value)` for non-strings). The style arguments are strings, so `consoleText` sees the same values the runtime passed.

**Files**: `e2e/offline-mode.spec.ts`

**Validation**:
- [ ] No `args[3]`, `args[5]` or marker regex remains in `groups()`.
- [ ] `pnpm lint` passes (typescript-eslint strict settings apply to `e2e/`).

**Edge cases**:
- A record with no arguments (should not happen for the runtime) falls back to `record.text`, as before.
- The "no snippet" and "production build" tests expect `groups(records)` to be `[]`; the filter keeps that true.

### Subtask T019 – Expected headers to v2

**Purpose**: The test's expectations equal contract 1.2's v2 text (FR-008).

**Steps** — change only the `group` values and the coupon expectation:

| Button | Old `group` | New `group` |
|---|---|---|
| `add_to_cart` | `✓ add_to_cart` | `Quadrano · ✓ add_to_cart` |
| `purchase · Correct` | `✓ purchase` | `Quadrano · ✓ purchase` |
| `purchase · 1 · Missing value` | `✗ purchase · 1 error` | `Quadrano · ✗ purchase · 1 error` |
| `purchase · 2 · Value as text` | `✗ purchase · 1 error` | `Quadrano · ✗ purchase · 1 error` |
| `purchase · 3 · Wrong-case key` | `✗ purchase · 1 error, 1 warning` | `Quadrano · ✗ purchase · 1 error, 1 warning` |
| `purchase · 4 · Lower-case currency` | `✗ purchase · 1 error` | `Quadrano · ✗ purchase · 1 error` |
| `purchase · Spare · Bad transaction ID` | `✗ purchase · 1 error` | `Quadrano · ✗ purchase · 1 error` |

After-step-8 test (currently line 249): `['✗ purchase · 1 error']` → `['Quadrano · ✗ purchase · 1 error']`.

All `·` are U+00B7 with one ASCII space each side. Copy from `contracts/console-output.md` rather than retyping.

**Validation**:
- [ ] `git diff e2e/offline-mode.spec.ts` shows no change to any `details` line or `detailLines()`.
- [ ] Each new header equals the contract's table cell (a reviewer can grep each one in the contract).

### Subtask T020 – Contract pointer in the header comment

**Steps**:
1. The file comment (lines 12–23) says the expected groups and lines are the shop's contract verbatim, citing `kitty-specs/demo-shop-01M5QW5Y/contracts/datalayer-pushes.md`. Change the citation for Console text to `kitty-specs/console-format-v2-01M8ST2B/contracts/console-output.md` (Console output format v2). Keep the sentence's meaning ("not a copy of the runtime's wording").
2. Leave the FR-021 / `demo-shop-offline-mode.md` reference as it is.

**Validation**:
- [ ] No comment in the file presents format v1 as current.

### Subtask T021 – Run green, then prove the changed assertions fail on v1

**Purpose**: FR-009 / charter "a check that can never fail is removed".

**Steps**:
1. Green run:
   ```bash
   pnpm exec playwright test e2e/offline-mode.spec.ts --project=offline
   ```
   (or `pnpm test:e2e --project=offline` if WP03 is in your lane). Expect 0 failed, 0 skipped. Record the summary line.
2. Break (quickstart §3a) — restore the v1 fixtures **temporarily**:
   ```bash
   git show d007de3:e2e/fixtures/offline-snippet-before-step8.txt > e2e/fixtures/offline-snippet-before-step8.txt
   git show d007de3:e2e/fixtures/offline-snippet-after-step8.txt  > e2e/fixtures/offline-snippet-after-step8.txt
   pnpm exec playwright test e2e/offline-mode.spec.ts --project=offline
   git checkout -- e2e/fixtures/
   git status --short                      # must be clean of fixture changes
   ```
   Expected: `before-step-8 snippet: each button logs its contract line` and `after-step-8 snippet: purchase · Correct logs the coupon line only` fail, each on a header comparison showing `✓ add_to_cart` (or `✗ purchase · 1 error`) received where `Quadrano · …` was expected. The other tests pass.
3. Record in the Activity Log: the command, the failing test names, `failed/expected` (e.g. `2 failed / 2 expected`), and the first assertion diff of each.
4. `pnpm gates` green, then commit (stage the file by name):
   ```
   test(WP05): offline-mode checks expect Console output format v2 headers

   groups() renders the whole header by the Console's own rule, so a missing
   "Quadrano · " label fails. Headers follow console-format-v2 contracts/
   console-output.md; every message line is unchanged (FR-013). Shown to fail
   against the v1 fixtures (FR-009).

   Agent: <name>
   ```

**Validation**:
- [ ] Green summary and break evidence recorded.
- [ ] Fixtures reverted; the commit contains only `e2e/offline-mode.spec.ts`.

## Test Strategy

This WP *is* test work. Test count for this file stays the same (no test added or removed); the NFR-002 count is checked in WP06/WP08.

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Renderer reads a fixed index and passes without the label | Use `consoleText` on the whole call; the v1 break proves it |
| A detail line changes | Diff review; FR-013 |
| A break is committed | `git checkout -- e2e/fixtures/` then `git status`; reviewer checks `git show --stat` |
| Duplicating `consoleText` | Import it from `results-helpers.ts` |

## Review Guidance

- Re-run the green run and the v1-fixture break yourself; expect exactly the two header tests to fail.
- Confirm only `group` strings, `groups()`, the import and the comment changed.
- Compare each header with `contracts/console-output.md`.

## Activity Log

- 2026-12-01T22:24:36Z – system – Prompt created.
