# Work Packages: Console output format v2

**Inputs**: Design documents from `kitty-specs/console-format-v2-01M8ST2B/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, quickstart.md, contracts/, occurrence_map.yaml

**Mission**: `console-format-v2-01M8ST2B` · `change_mode: bulk_edit` · planning base and merge target `feat/console-format-v2` (reaches `main` by pull request).

**Tests**: The spec asks for them (User Story 4, FR-008, FR-009, SC-004), so e2e changes and the prove-fail runs are first-class work.

**Organisation**: 8 work packages, one per concern in the plan's Implementation Concern Map (IC-01 is split in two because `kitty-specs/` edits must live in their own planning-artifact WP). Every WP depends on WP01: until the Charter names format v2, reviews would judge v2 output against v1 rules (spec, Dependencies).

**Bulk edit**: every edit must match [occurrence_map.yaml](occurrence_map.yaml). The review gate checks the diff against it by path. Dated history (FR-012) is never edited.

**Subtask tracking**: rows below are reference rows. Record completion with `spec-kitty agent tasks mark-status T001 T002 --status done`; there are no checkboxes to tick.

---

## Subtask Index

| ID | Description | WP | Parallel |
|----|-------------|----|----------|
| T001 | Apply the six current-rule replacements in `charter.md` | WP01 | |
| T002 | Bump the version line to 2.0.0 and append the 2.0.0 amendment-log row | WP01 | |
| T003 | Change QDR-005's description in `charter.yaml` to contract 1.2 | WP01 | |
| T004 | Agreement check, charter context check, gates, commit with QDR-007 reasoning | WP01 | |
| T005 | Add the "Superseded by …" line to demo-shop `contracts/datalayer-pushes.md` | WP02 | [P] |
| T006 | Add the "Superseded by …" line to on-page-results-mirror `contracts/console-capture.md` | WP02 | [P] |
| T007 | Prove each old contract gained exactly one line and nothing else changed | WP02 | |
| T008 | Replace the recognition constants (`BANNER_MARK`, `ANY_BANNER`, `GROUP_SHAPE`) | WP03 | |
| T009 | Banner handling in `copyInfoWarn`: v2 sets loaded, other formats are dropped | WP03 | |
| T010 | Push group recognition in `copyGroupCollapsed`: exactly 6 arguments, v2 shape | WP03 | |
| T011 | Comment pointers in `console-mirror.ts` (and `vite.config.ts` only if it describes shapes) | WP03 | |
| T012 | Verify: gates, `verify:results`, inline-safe build check, throwaway contract-example run | WP03 | |
| T013 | Create the detached quadrano-web worktree at `809caf0f` outside both repos and install | WP04 | |
| T014 | Re-author the transient fixture generator from the provenance record | WP04 | |
| T015 | Run the generator, copy both snippets into `e2e/fixtures/`, remove the worktree | WP04 | |
| T016 | Prove the Specification did not change (rule table byte-identical, v2 present, v1 absent) | WP04 | |
| T017 | Update `offline-snippets.source.md` provenance (commit, date, command, `builtAt`) | WP04 | |
| T018 | Rewrite `groups()` to render the full header by the Console's own rule | WP05 | |
| T019 | Expected headers to v2 for the 7 buttons and the after-step-8 coupon case | WP05 | |
| T020 | Point the file's contract comment at this mission's `console-output.md` | WP05 | |
| T021 | Run the offline project green, then prove each changed assertion fails on the v1 fixtures | WP05 | |
| T022 | Banner wait to `Console format v2`; contract pointers in the four spec comments | WP06 | |
| T023 | Move every stand-in runtime group to the 6-argument v2 shape and its expected header | WP06 | |
| T024 | New tests: v1-shaped group and v1-shaped banner add nothing (each with a v2 control) | WP06 | |
| T025 | New tests: look-alike group (with control) and event name holding `%c` / `Quadrano · ` | WP06 | |
| T026 | Full suite green, test count ≥ baseline, prove-fail runs (v1 mirror, v1 stand-ins, v1 fixtures) | WP06 | |
| T027 | Stage-loop `add_to_cart` line and the scenario table to v2 headers | WP07 | [P] |
| T028 | `newsletter_signup` beat to v2 headers | WP07 | [P] |
| T029 | Replace the regex tip with the plain `Quadrano` filter; Q&A describes v2 as current | WP07 | |
| T030 | Point the "exact text" link at `contracts/console-output.md`; NFR-005 sweep of `README.md` | WP07 | |
| T031 | Merged tree: gates, `verify:*`, full e2e, test count vs `d007de3` | WP08 | |
| T032 | FR-009 prove-fail runs on the merged tree (three breaks and an unbroken control), recorded | WP08 | |
| T033 | NFR-005 stale-text sweep, every remaining hit accounted for by the occurrence map | WP08 | |
| T034 | Write the new dated section in `docs/release-checks.md`, including the SC-002 entry for the Product Owner | WP08 | |
| T035 | Pull request description text and sign-off table | WP08 | |

---

## Phase 1 — Rulebook (must land first)

### WP01 — Charter 2.0.0 (Priority: P1) 🎯 MVP gate

**Prompt**: [tasks/WP01-charter-2-0-0.md](tasks/WP01-charter-2-0-0.md) · **Profile**: architect-alphonso · **Est. prompt size**: ~300 lines

**Goal**: Every current Charter rule names Console output format v2 and published-artefact contract 1.2, in both `charter.md` and `charter.yaml`, recorded as major amendment 2.0.0 proposed by the Architect (User Story 2).
**Independent test**: `spec-kitty charter context --action implement --json` and `--action review --json` show format v2 / contract 1.2 in Policy Summary, Checklist item 6 and Regression Vigilance; `rg -n "v1\.0|format v1" .kittify/charter/` hits only amendment-log rows (the 2.0.0 row included), so the filtered check in the contract prints nothing.
**Requirements**: FR-001, FR-002, C-003, SC-003

Included subtasks:

T001 Apply the six current-rule replacements in `charter.md` (WP01)
T002 Bump the version line to 2.0.0 and append the 2.0.0 amendment-log row (WP01)
T003 Change QDR-005's description in `charter.yaml` to contract 1.2 (WP01)
T004 Agreement check, charter context check, gates, commit with QDR-007 reasoning (WP01)

**Implementation sketch**: apply [contracts/charter-amendment.md](contracts/charter-amendment.md) verbatim → yaml → agreement grep → context check → `pnpm gates` → commit with the reasoning message from the contract.
**Dependencies**: none.
**Risks**: rewording the contract text; touching an injected heading; editing an old amendment-log row; yaml/md disagreement.

### WP02 — Contract hand-over lines (Priority: P1)

**Prompt**: [tasks/WP02-contract-hand-over-lines.md](tasks/WP02-contract-hand-over-lines.md) · **Profile**: architect-alphonso · **Est. prompt size**: ~200 lines

**Goal**: Each of the two v1 contracts from finished missions gains exactly one scoped "Superseded by …" line under its title, so the expected text and recognised shapes have one current home (FR-011) while all v1 history stays intact (FR-012).
**Independent test**: `git diff --numstat` shows `1 0` for each of the two files and no other file under the three finished missions changes.
**Requirements**: FR-011, FR-012

Included subtasks:

T005 Add the "Superseded by …" line to demo-shop `contracts/datalayer-pushes.md` (WP02)
T006 Add the "Superseded by …" line to on-page-results-mirror `contracts/console-capture.md` (WP02)
T007 Prove each old contract gained exactly one line and nothing else changed (WP02)

**Implementation sketch**: paste the two lines from research R-04 verbatim → numstat check → commit.
**Dependencies**: WP01.
**Parallel**: can run alongside WP03, WP04 and WP07 once WP01 is approved.
**Risks**: editing anything else in a finished mission (blocked by the occurrence map's `do_not_change` globs).

---

## Phase 2 — Mechanism

### WP03 — Results view recognises v2 only (Priority: P1)

**Prompt**: [tasks/WP03-results-view-recognises-v2-only.md](tasks/WP03-results-view-recognises-v2-only.md) · **Profile**: frontend-freddy · **Est. prompt size**: ~380 lines

**Goal**: The inline capture script turns the runtime's v2 calls into rows and the "loaded" state, and turns everything else (v1 output, other scripts, look-alikes, other-format banners) into nothing (User Story 1).
**Independent test**: a throwaway Playwright file (never committed) runs each row of the [results-recognition.md](contracts/results-recognition.md) Examples table and gets the stated result; `pnpm gates` and `pnpm verify:results` pass.
**Requirements**: FR-003, FR-004, FR-005, FR-006, C-001, C-005, NFR-004

Included subtasks:

T008 Replace the recognition constants (`BANNER_MARK`, `ANY_BANNER`, `GROUP_SHAPE`) (WP03)
T009 Banner handling in `copyInfoWarn`: v2 sets loaded, other formats are dropped (WP03)
T010 Push group recognition in `copyGroupCollapsed`: exactly 6 arguments, v2 shape (WP03)
T011 Comment pointers in `console-mirror.ts` (and `vite.config.ts` only if it describes shapes) (WP03)
T012 Verify: gates, `verify:results`, inline-safe build check, throwaway contract-example run (WP03)

**Implementation sketch**: constants → banner branch order → arg count → comments → verify.
**Dependencies**: WP01.
**Parallel**: with WP02, WP04, WP07.
**Risks**: ES5-unsafe syntax; matching on the marker; a non-v2 banner falling through to "plain line"; the committed e2e suite will be red against this change until WP04 and WP06 land (expected, see prompt).

### WP04 — v2 snippet fixtures (Priority: P1)

**Prompt**: [tasks/WP04-v2-snippet-fixtures.md](tasks/WP04-v2-snippet-fixtures.md) · **Profile**: implementer-ivan · **Est. prompt size**: ~400 lines

**Goal**: Both committed snippet fixtures are real v2 snippets rebuilt from quadrano-web `809caf0f` for the same Specification, with a provenance record that says how (FR-007).
**Independent test**: both fixtures contain ` · Console format v2 · `, neither contains `Console format v1`, each rule table is byte-identical to the v1 fixture's, `specIdOf()` returns `abcd2345efgh`.
**Requirements**: FR-007, C-004

Included subtasks:

T013 Create the detached quadrano-web worktree at `809caf0f` outside both repos and install (WP04)
T014 Re-author the transient fixture generator from the provenance record (WP04)
T015 Run the generator, copy both snippets into `e2e/fixtures/`, remove the worktree (WP04)
T016 Prove the Specification did not change (rule table byte-identical, v2 present, v1 absent) (WP04)
T017 Update `offline-snippets.source.md` provenance (commit, date, command, `builtAt`) (WP04)

**Implementation sketch**: follow [quickstart.md §1](quickstart.md#1-rebuild-the-fixtures) exactly (DM-01M8STRG1YQNNEBCKB9FVTHP53).
**Dependencies**: WP01.
**Parallel**: with WP02, WP03, WP07.
**Risks**: touching the Product Owner's quadrano-web checkout (forbidden); committing the generator anywhere; a drifted rule table; leaving the worktree behind.

---

## Phase 3 — Checks

### WP05 — Offline-mode checks expect v2 headers (Priority: P2)

**Prompt**: [tasks/WP05-offline-mode-checks-v2-headers.md](tasks/WP05-offline-mode-checks-v2-headers.md) · **Profile**: frontend-freddy · **Est. prompt size**: ~300 lines

**Goal**: `e2e/offline-mode.spec.ts` compares the whole visible header (label included) against the v2 text for the 7 buttons and the after-step-8 coupon case, with every message line unchanged (User Story 4, FR-008, FR-013).
**Independent test**: `pnpm exec playwright test e2e/offline-mode.spec.ts --project=offline` passes (the whole offline project also needs WP03, and WP08 runs it); with the v1 fixtures restored temporarily, both header tests fail on the missing `Quadrano · ` label.
**Requirements**: FR-008, FR-009, FR-013

Included subtasks:

T018 Rewrite `groups()` to render the full header by the Console's own rule (WP05)
T019 Expected headers to v2 for the 7 buttons and the after-step-8 coupon case (WP05)
T020 Point the file's contract comment at this mission's `console-output.md` (WP05)
T021 Run the offline project green, then prove each changed assertion fails on the v1 fixtures (WP05)

**Implementation sketch**: renderer (reuse `consoleText`) → typed v2 headers from the contract → comment → run → break → record → revert.
**Dependencies**: WP01, WP04.
**Parallel**: with WP06 and WP07.
**Risks**: hard-coding `args[5]` (would still pass if the label vanished); changing a detail line (FR-013).

### WP06 — Results and layout checks: v2 stand-ins and v1 rejection (Priority: P2)

**Prompt**: [tasks/WP06-results-checks-v2-and-v1-rejection.md](tasks/WP06-results-checks-v2-and-v1-rejection.md) · **Profile**: frontend-freddy · **Est. prompt size**: ~480 lines

**Goal**: The served-snippet and stand-in Results view checks wait for the v2 banner and write stand-ins in the v2 call shape; new tests prove v1 output, look-alikes and hostile event names add nothing or render verbatim, each with a positive control (User Stories 1 and 4).
**Independent test**: `pnpm test:e2e` ends with 0 failed, 0 skipped and a count ≥ the `d007de3` baseline; each of the three v1 breaks makes the named tests fail.
**Requirements**: FR-003, FR-004, FR-005, FR-006, FR-008, FR-009, NFR-002, NFR-003, SC-001

Included subtasks:

T022 Banner wait to `Console format v2`; contract pointers in the four spec comments (WP06)
T023 Move every stand-in runtime group to the 6-argument v2 shape and its expected header (WP06)
T024 New tests: v1-shaped group and v1-shaped banner add nothing (each with a v2 control) (WP06)
T025 New tests: look-alike group (with control) and event name holding `%c` / `Quadrano · ` (WP06)
T026 Full suite green, test count ≥ baseline, prove-fail runs (v1 mirror, v1 stand-ins, v1 fixtures) (WP06)

**Implementation sketch**: banner wait → stand-ins → new negative tests with controls → full run → three breaks → record → revert.
**Dependencies**: WP01, WP03, WP04.
**Parallel**: with WP05 and WP07.
**Risks**: a negative test without a positive control; typing expected runtime text where it should be derived from captured arguments; a check that can never fail.

---

## Phase 4 — Docs and evidence

### WP07 — README describes v2 (Priority: P2)

**Prompt**: [tasks/WP07-readme-describes-v2.md](tasks/WP07-readme-describes-v2.md) · **Profile**: implementer-ivan · **Est. prompt size**: ~260 lines

**Goal**: What a presenter reads matches what they see on stage: v2 headers, a plain `Quadrano` Console filter in place of the regex tip, and a Q&A answer that describes v2 as current (User Story 3).
**Independent test**: `rg -n "✓ |✗ " README.md` shows only v2 headers (or line 7's unchanged sentence); no regex tip; the exact-text link resolves to `contracts/console-output.md`.
**Requirements**: FR-010, FR-011, FR-013, NFR-005

Included subtasks:

T027 Stage-loop `add_to_cart` line and the scenario table to v2 headers (WP07)
T028 `newsletter_signup` beat to v2 headers (WP07)
T029 Replace the regex tip with the plain `Quadrano` filter; Q&A describes v2 as current (WP07)
T030 Point the "exact text" link at `contracts/console-output.md`; NFR-005 sweep of `README.md` (WP07)

**Implementation sketch**: line-by-line edits per the occurrence classification (README lines 49, 54–59, 61, 81, 89–97); keep the paraphrases after each `—`.
**Dependencies**: WP01.
**Parallel**: with WP02–WP06.
**Risks**: changing a message paraphrase (FR-013); leaving any regex fragment; claiming the Chrome filter check happened before the Product Owner records it.

### WP08 — Release evidence (Priority: P2)

**Prompt**: [tasks/WP08-release-evidence.md](tasks/WP08-release-evidence.md) · **Profile**: implementer-ivan · **Est. prompt size**: ~420 lines

**Goal**: Record, on the merged tree, the evidence only a run can give: gates and suite green, test count vs `main`, FR-009's failures against v1 for 100% of changed checks, the NFR-005 sweep, and a ready-to-fill SC-002 entry for the Product Owner's Chrome check.
**Independent test**: the new dated section in `docs/release-checks.md` holds one row per break with command, failing test names and failed/expected, and no earlier section changed (`git diff` shows additions only, after the last existing line).
**Requirements**: FR-009, SC-002, SC-004, NFR-001, NFR-002, NFR-003, NFR-005, C-002, C-006

Included subtasks:

T031 Merged tree: gates, `verify:*`, full e2e, test count vs `d007de3` (WP08)
T032 FR-009 prove-fail runs on the merged tree (three breaks and an unbroken control), recorded (WP08)
T033 NFR-005 stale-text sweep, every remaining hit accounted for by the occurrence map (WP08)
T034 Write the new dated section in `docs/release-checks.md`, including the SC-002 entry for the Product Owner (WP08)
T035 Pull request description text and sign-off table (WP08)

**Implementation sketch**: follow [quickstart.md §2, §3, §6](quickstart.md); append-only to `docs/release-checks.md`.
**Dependencies**: WP02, WP05, WP06, WP07 (and through them WP01, WP03, WP04).
**Risks**: SC-002 needs the Product Owner in desktop Chrome, so the agent leaves it as a pending row and never fills it in; editing T051/T046 or any earlier record (FR-012); committing a break.

---

## Dependency & Execution Summary

```
WP01 ──┬── WP02 ─────────────────────────────┐
       ├── WP03 ──┐                          │
       ├── WP04 ──┼── WP05 ──────────────────┼── WP08
       │          └── WP06 (needs WP03+WP04) ┤
       └── WP07 ─────────────────────────────┘
```

- **Sequence**: WP01 → {WP02, WP03, WP04, WP07 in parallel} → {WP05, WP06} → WP08.
- **MVP**: WP01 (Charter 2.0.0). It unblocks fair review of everything else. The first user-visible fix is WP03 + WP04 + WP06 (the Results view works with a current snippet).
- **e2e is red between WP03/WP04 and WP05/WP06.** That is expected inside the mission branch: e2e is a non-gate check (NFR-001 covers the 4 gates only, which stay green on every commit). The mission reaches `main` as one pull request, so `main` never sees a mixed state.

## Requirements Coverage Summary

| Requirement | Work package(s) |
|---|---|
| FR-001, FR-002 | WP01 |
| FR-003, FR-004, FR-005, FR-006 | WP03 (behaviour), WP06 (checks) |
| FR-007 | WP04 |
| FR-008 | WP05, WP06 |
| FR-009 | WP05, WP06 (local proof), WP08 (recorded on the merged tree) |
| FR-010 | WP07 |
| FR-011 | WP02 (supersede lines), WP07 (README link) |
| FR-012 | WP02 |
| FR-013 | WP05 (message lines in the offline checks), WP07 (README paraphrases); the `newsletter_signup` line is guarded only by `contracts/console-output.md`, because no committed fixture produces it |
| NFR-001 | WP08 (every WP runs `pnpm gates` before commit) |
| NFR-002 | WP06, WP08 |
| NFR-003 | WP06 (check), WP08 (recorded) |
| NFR-004 | WP03 |
| NFR-005 | WP07, WP08 |
| C-001, C-005 | WP03 |
| C-002, C-006 | WP08 (scope and discipline check; all WPs follow) |
| C-003 | WP01 |
| C-004 | WP04 |
| SC-001 | WP06 |
| SC-002 | WP08 (Product Owner fills the entry) |
| SC-003 | WP01 |
| SC-004 | WP08 |
