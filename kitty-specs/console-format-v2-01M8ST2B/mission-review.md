# Mission Review Report: console-format-v2-01M8ST2B

**Reviewer**: Claude (post-merge mission review, `spec-kitty-mission-review`)
**Date**: 2026-12-03
**Mission**: `console-format-v2-01M8ST2B` — Console output format v2
**Baseline commit used**: `eb53265` (merge-base with `main`; see RISK-1 for why not `meta.json`'s `1b689f2`)
**HEAD at review**: `09eaead` (`feat/console-format-v2`)
**WPs reviewed**: WP01..WP08 (all `done`, 1 review cycle each, 0 rejections, 0 forced transitions, 0 `ReviewerSelfApproval`)

---

## Gate Results

### Gates 1–3 — Contract, Architectural, Cross-repo E2E
- Not applicable. These gates target the spec-kitty repository (`tests/contract/`, `tests/architectural/`, `spec-kitty-end-to-end-testing/scenarios/`), and this repository has none of them.
- Project equivalents, re-run by the reviewer on HEAD:
  - `pnpm gates`: exit 0, **all 4 passed** (lint, build, no-secrets 0 findings, provenance 0 findings).
  - `pnpm exec playwright test`: **287 passed, 0 failed, 0 skipped** (1.2 m). The count is at least the `d007de3` baseline of 283 (NFR-002). The first attempt through `pnpm test:e2e` crashed before any test ran, with Windows exit `0xC0000409` in the process wrapper. That crash was environmental, and the retry was clean.
  - HEAD's code is identical to `8b35c9b`, the commit WP08's evidence was recorded against (`git diff 8b35c9b..HEAD` outside `kitty-specs/` and `docs/release-checks.md` is empty).

### Gate 4 — Issue Matrix
- File: `kitty-specs/console-format-v2-01M8ST2B/issue-matrix.json`
- Rows at review: 1 (`#77`, verdict `not-applicable`, auto-classified `pr_or_commit_ref`)
- `#77`: valid. The review first flagged `not-applicable` as outside the allow-list. That allow-list in the skill is out of date: spec-kitty 4.0.0rc7's `agent issue-verdict` accepts `not-applicable` as a terminal verdict for "a PR/commit reference, no work owed", and `#77` is quadrano-web's release PR.
- Missing row at review: **Quadrano-Ltd/quadrano-web#69**, the parent issue named in spec.md.
- Result at review: **FAIL** on the missing `#69` row.
- **Resolved 2026-12-03**: `#69` was added with verdict `fixed` and `repo: Quadrano-Ltd/quadrano-web`. The issue's quadrano-gtm-template item is already ticked. The only open item on it is the demo-shop work this mission delivered, so `deferred-with-followup` would have been wrong. The issue should be ticked and closed once the PR to `main` merges. Result now: **PASS**.

---

## FR Coverage Matrix

| FR | Brief | WP | Evidence | Adequacy | Finding |
|---|---|---|---|---|---|
| FR-001 | Charter rules name v2 / 1.2 | WP01 | `charter.md` diff matches `contracts/charter-amendment.md` word for word in all 6 locations; `charter.yaml` QDR-005 says the same in different line wrapping; SC-003 filter prints nothing | ADEQUATE | — |
| FR-002 | 2.0.0 major amendment row | WP01 | Version line and date updated, 2.0.0 row appended, rows 1.0.0–1.2.0 untouched | ADEQUATE | — |
| FR-003 | One row per v2 group | WP03/WP06 | `results.spec.ts` "each playground press adds one row…" (served) and `results-offline.spec.ts` (pasted). Expected text comes from captured args | ADEQUATE | — |
| FR-004 | v2 banner = loaded | WP03/WP06 | "the banner swaps the empty state…"; v2 control in the v1-banner test | ADEQUATE | — |
| FR-005 | v1 group/banner → nothing | WP03/WP06 | Two new tests with same-test v2 controls; both fail against `main`'s capture script (break b) | ADEQUATE | — |
| FR-006 | Foreign output stays out | WP03/WP06 | Look-alike test (1- and 5-arg) plus the nested-foreign-group test | PARTIAL | RISK-3 |
| FR-007 | Fixtures regenerated as v2 | WP04 | Both fixtures say `Console format v2` and contain 0 `v1`; the runtime calls `groupCollapsed` with 6 args; provenance names `809caf0f`, date, command, `builtAt` | ADEQUATE | RISK-4 (note) |
| FR-008 | E2E expects v2 | WP05/WP06 | `offline-mode.spec.ts` renders the full header via `consoleText` (no `args[N]` index); banner wait and all stand-ins moved to v2 | ADEQUATE | — |
| FR-009 | Changed checks fail on v1 | WP05/06/08 | `docs/release-checks.md`: breaks a/b/c 26/26, 30/30, 6/6, plus an unbroken control | ADEQUATE | RISK-3 |
| FR-010 | README describes v2 | WP07 | Stage loop, table, `newsletter_signup` beat, plain filter, Q&A, all changed | ADEQUATE | DRIFT-1 |
| FR-011 | New contracts supersede v1 | WP02/WP07 | Both mission contracts exist; one `> Superseded by …` line in each old contract (+1/−0); README link repointed | ADEQUATE | RISK-1 (hidden from baseline diff) |
| FR-012 | Dated history kept | WP02/WP08 | `release-checks.md` +156/−0 after its last line; no diff under `docs/spike/`, the briefing, or finished missions except FR-011's two lines | ADEQUATE | — |
| FR-013 | In-group lines unchanged | WP05/WP07 | Offline checks assert every detail line; the `newsletter_signup` templates (`true or false`, `No Event Definition for "%s".`) are byte-identical in the v1 and v2 runtimes | ADEQUATE | — |

**NFRs**:
- NFR-001: gates re-run green; no `scripts/` or `package.json` change.
- NFR-002: 287 ≥ 283.
- NFR-003: the view-on/off equality test passed in the re-run.
- NFR-004: the inline-safety check passes inside `build`.
- NFR-005: the reviewer's own sweep found only hits the occurrence map allows (`results.spec.ts:340,369` deliberate v1 inputs; the `offline-snippets.source.md:28` provenance note).

All pass.

**Constraints**:
- C-001 holds: no v1 path, no `length === 4`, no v1 fixture.
- C-005 holds: the marker is still `[\s\S]`, and the runtime's markers `✓`, `⚠` and `✗` are each a single UTF-16 code unit.
- C-002 scope is clean: 13 files changed, all expected by the plan.

---

## Drift Findings

### DRIFT-1: README says "every line" Quadrano writes carries the label; lines inside a group don't

**Type**: PUNTED-FR (accuracy) · **Severity**: LOW · **Spec reference**: FR-010, US3, spec Context ("Everything else is unchanged: the lines inside a group…")
**Evidence**:
- `README.md` §"Finding Quadrano's output": "In Console output format v2, every line Quadrano writes starts with `Quadrano ·`…"
- `README.md` Q&A answer: "Every line Quadrano writes, including each push result, starts with `Quadrano ·`."
- `contracts/console-output.md` Notation: lines inside a group are "unchanged from format v1". Error lines and `Pushed:` carry no label.

**Analysis**: The listed items (banner, push group headers, info lines, warnings) are correct. "Every line" is not. A presenter repeating the Q&A line on stage would be wrong about the expanded group contents. Suggested wording: "every push group header and every line outside a group". Separately, whether the in-group lines stay visible under a `Quadrano` filter is something the pending SC-002 Chrome check should observe and record.

---

## Risk Findings

### RISK-1: `meta.json` `baseline_merge_commit` post-dates mission work, hiding WP02 from baseline diffs

**Type**: CROSS-WP-INTEGRATION (tooling/audit) · **Severity**: MEDIUM
**Location**: `kitty-specs/console-format-v2-01M8ST2B/meta.json` → `"baseline_merge_commit": "1b689f2…"`
**Trigger condition**: Any diff or tool anchored on that field.

**Analysis**:
- `1b689f2` is "Finalize acceptance artifacts" (2026-12-03 06:45).
- WP02 committed `6ac89ce` straight onto `feat/console-format-v2` at 2026-12-02 22:22, so it is an ancestor of the "baseline".
- `git diff 1b689f2..HEAD` therefore shows 11 files and omits both `Superseded by …` lines.
- The true pre-mission point is `eb53265` (merge-base with `main`, and the `main` the plan names).
- Anything that scopes by this field would miss the two `manual_review` files: the bulk-edit diff-compliance check, a later audit, or this review if it had trusted the field.
- WP02's own reviewer checked the files directly, so the delivery is fine. The record is what's wrong.
- **Resolved 2026-12-03**: `baseline_merge_commit` set to `eb532654cf37057e0464aed3279ea25fe3f663ce`. The upstream cause remains: the field appears to be written at acceptance time, which is a spec-kitty bug worth logging.

### RISK-2: Issue matrix incomplete (see Gate 4)

**Type**: PROCESS · **Severity**: MEDIUM. The parent `#69` was not tracked, because the detector picked up the bare `#77` but not `Quadrano-Ltd/quadrano-web#69`.
- **Resolved 2026-12-03**: row added.
- Tooling note: `spec-kitty agent issue-verdict` has no `--repo` option. Given `--issue "Quadrano-Ltd/quadrano-web#69"`, it wrote the key `#Quadrano-Ltd/quadrano-web#69`. The row was normalised by hand to key `#69` with `repo` set.

### RISK-3: The look-alike assertion has never been seen to fail for its own reason

**Type**: BOUNDARY-CONDITION (test strength) · **Severity**: LOW
**Location**: `e2e/results.spec.ts`, "a group that imitates the v2 text but not the call shape adds no row"
**Trigger condition**: A future edit loosens recognition, for example by dropping `args.length === 6`.

**Analysis**:
- WP08 counts this test as failing under breaks a and b, and WP06's review says break b proves "all four new tests".
- In both breaks it fails at `waitForBanner` (the v1 fixture or v1 script never sets `bannerSeen`), before reaching `rowCount === 0`.
- The assertion can fail: without the arg-count check, the 5-argument look-alike matches `GROUP_SHAPE` and becomes a row. The evidence just doesn't show it.
- FR-006 is marked ratchet / no-op passable with a positive control, so this is not a spec breach.
- Cheap fix: one throwaway mutation (remove `args.length === 6 &&`), run that test, record the failure.

### RISK-4 (note): the regenerated runtime differs from v1 by more than the Console label

**Type**: ASSUMPTION · **Severity**: LOW
**Evidence**: The word diff of `offline-snippet-before-step8.txt` (`eb53265..HEAD`) has about 64 changed tokens. Most are minifier renames, but some change checker logic: a new `if(void 0!==n.v){…}` branch, and the integer test `n%1==0` became `Math.floor(n)===n`.
**Analysis**: The spec says the only difference from v1 is the label. That is true of the Console text (all 8 fixture outputs are asserted unchanged, and the `newsletter_signup` templates are identical), so there is no regression. But the shop now runs a runtime whose checker moved between `c15b3af` and `809caf0f`. Worth one line in the PR description so the Product Owner signs off knowing it.

### RISK-5 (note): Thin independent-review trail

**Type**: PROCESS · **Severity**: LOW
- Every WP was implemented and reviewed by the same tool (`copilot`) under different profiles.
- Each `review-cycle-1.md` body is only "Approved by copilot: approval:WPxx". The substantive review notes exist only as status-event annotations.
- `acceptance-matrix.json` criteria are scaffold text (`"notes": "TODO: replace with a real acceptance criterion"`).
- No self-approval events and no forced transitions. This mission review is the first independent pass.

---

## Silent Failure Candidates

| Location | Condition | Silent result | Spec impact |
|---|---|---|---|
| `console-mirror.ts` `wrap()` | `copy()` throws | swallowed by design | None. The contract requires the copy step never to reach the caller (NFR-003) |
| `console-mirror.ts` `copyInfoWarn` | banner in any non-v2 format | dropped, `bannerSeen` unchanged | Intended (FR-005, C-001). A future `Console format v3` would also read as "not loaded", the same known risk as the spec's style-argument assumption |

No new `catch` blocks were introduced by this mission.

## Security Notes

| Finding | Location | Risk class | Recommendation |
|---|---|---|---|
| Event names (page-controlled) flow into row text | `console-mirror.ts` `textOf` → Results view | Injection | None needed. `%s` substitution is not rescanned (test "event name holding %c and 'Quadrano · '"), and `site/src` has no `innerHTML`/`insertAdjacentHTML`/`eval`/`new Function` |

No subprocess, network, credential or file I/O changes.

---

## Final Verdict

**PASS WITH NOTES** (updated 2026-12-03). The verdict at review was FAIL on Gate 4 only. The missing row has since been added, and the baseline has been corrected.

### Verdict rationale

Every FR traces to merged code and to tests that constrain real behaviour, not synthetic fixtures. I re-ran the gates and the full suite myself: 4/4 gates and 287/287 tests. The charter matches its amendment contract word for word. Recognition implements the contract exactly, with no v1 path, and the regenerated fixtures confirm the runtime's 6-argument call shape. No locked decision or non-goal was breached, and dated history is intact. The one hard-gate failure was the missing parent issue `#69` in the issue matrix, which is now fixed. No CRITICAL or HIGH finding exists.

### Before the pull request to `main` (next stage)

1. ~~Fix `issue-matrix.json`~~: done. `#69` was added as `fixed`, and `#77` was already valid as `not-applicable`.
2. ~~Correct `meta.json` `baseline_merge_commit`~~: done (`eb53265…`). The spec-kitty bug that wrote it at acceptance time is still worth logging.
3. Product Owner: run SC-002 in desktop Chrome and fill in its row in `docs/release-checks.md`, noting whether in-group lines remain visible under the filter (DRIFT-1). Merging the PR is the C-003 Charter 2.0.0 sign-off.
4. After the PR merges: tick the demo-shop box on quadrano-web#69 and close it.

### Open items (non-blocking)

- DRIFT-1: tighten the README's "every line" wording.
- RISK-3: one throwaway mutation run to prove the look-alike assertion.
- RISK-4: mention the wider runtime delta in the PR description.
- RISK-5: replace the acceptance-matrix TODO criteria with real ones, or accept them as scaffold.

## Retrospective Reminder

The canonical post-merge sequence is **mission review → author or verify retrospective → surface findings**.

- The record exists: `kitty-specs/console-format-v2-01M8ST2B/retrospective.yaml` (commit `bf724e2`).
- `spec-kitty retrospect summary`: cross-mission aggregation (read-only).
- `spec-kitty agent retrospect synthesize --mission console-format-v2-01M8ST2B`: inspect proposals (dry-run). Add `--apply` to apply them.
- Candidate retro inputs from this review: the baseline field written at acceptance time (RISK-1), the issue-reference detector missing `owner/repo#N` (RISK-2), and break evidence recorded per test rather than per assertion (RISK-3).
