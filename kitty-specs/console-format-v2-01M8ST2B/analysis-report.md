---
schema_version: 1
artifact_type: spec-kitty.analysis-report
command: /spec-kitty.analyze
mission_slug: console-format-v2-01M8ST2B
mission_id: 01M8ST2B3VPTT0SWCW2QM4F85G
generated_at: '2026-12-02T06:03:02.934389+00:00'
analyzer_agent: unknown
input_artifacts:
  spec.md:
    path: kitty-specs\console-format-v2-01M8ST2B\spec.md
    sha256: f7365bb740409ce09f6e519ef636f35de7e9783bb404c0df8715012f3b402df3
  plan.md:
    path: kitty-specs\console-format-v2-01M8ST2B\plan.md
    sha256: bb7b8e06d39d4459025e3a65fbacf12c99aaf7efa893aec3a008b5037609d8dd
  tasks.md:
    path: kitty-specs\console-format-v2-01M8ST2B\tasks.md
    sha256: bb03735def11a9ba107fb0ad25194b256ea28f1719c97cd054090d05e7e99f5e
  charter:
    path: .kittify\charter\charter.yaml
    sha256: 05a45ade07d0cae3ef42b1e6dad8ffb9a1d9c5be787e21bc5b018c8698c846ba
verdict: blocked
issue_counts:
  medium: 2
  high: 1
  low: 6
  critical: 0
  info: 0
findings:
- id: H1
  severity: high
  category: inconsistency
  summary: The prescribed 2.0.0 amendment-log row contains 'contract v1.0 (format v1)', but WP01's agreement check and WP08 T033 allow v1 hits only in rows dated before 2.0.0, so both checks fail as written.
- id: M1
  severity: medium
  category: inconsistency
  summary: NFR-005 allows leftover v1 text only under 'keep as history' entries, but the deliberate v1 text in results.spec.ts rejection inputs, the 2.0.0 log row and this mission's artefacts sits under manual_review entries; T033 uses a wider list than the spec.
- id: M2
  severity: medium
  category: coverage
  summary: FR-013 maps only to WP05, but its scope includes the newsletter_signup line and README paraphrases, which no offline check exercises and WP07 does not list FR-013.
- id: L1
  severity: low
  category: inconsistency
  summary: WP05's independent test (pnpm test:e2e --project=offline) needs WP03 because the offline project also runs results-offline.spec.ts, but WP05 depends only on WP01 and WP04 (the prompt has a workaround).
- id: L2
  severity: low
  category: inconsistency
  summary: d007de3 is called 'main at the mission's start' but is the mission's spec commit on the feature branch (main eb53265 + scaffold + spec docs); the code is the same, so only the wording is wrong.
- id: L3
  severity: low
  category: inconsistency
  summary: T032, WP08 and research R-07 say 'four breaks', but there are three distinct breaks (v1 fixtures, v1 capture script, v1 stand-ins) plus an unbroken control.
- id: L4
  severity: low
  category: inconsistency
  summary: Plan Scale/Scope says '4 e2e files' but lists 5 plus vite.config.ts; the plan tree marks vite.config.ts CHANGED while T011 makes it conditional.
- id: L5
  severity: low
  category: ambiguity
  summary: The amendment fixes 'amended 2026-12-01' and the log date, but the Charter is ratified on merge; QDR-007 says to update the date, so it may be stale by the time it merges.
- id: L6
  severity: low
  category: ambiguity
  summary: contracts/charter-amendment.md commit template uses the placeholder 'docs(WPxx)'; WP01's prompt resolves it to WP01.
---

## Specification Analysis Report

Mission: `console-format-v2-01M8ST2B` · change mode `bulk_edit` · analysed 2026-12-02 against spec.md, plan.md, tasks.md, tasks/WP01–WP08, contracts/, occurrence_map.yaml, lanes.json and Charter 1.2.0.

| ID | Category | Severity | Location(s) | Summary | Recommendation |
|----|----------|----------|-------------|---------|----------------|
| H1 | Inconsistency | HIGH | contracts/charter-amendment.md (2.0.0 row; "Agreement check"); tasks.md L67; tasks/WP01 L82, L176–178; tasks/WP08 T033 | The 2.0.0 row reads "…instead of contract v1.0 (format v1)". `rg -n "v1\.0\|format v1" .kittify/charter/` will hit it, but the checks allow hits only in rows "dated before 2.0.0". WP01's acceptance check cannot pass as written, and WP08's sweep would report the row as uncovered. SC-003 itself is fine, because it allows the whole amendment log. | Change the wording of the checks in the contract, tasks.md WP01, WP01 L82/L178 and WP08 T033 to "amendment-log rows only (including the 2.0.0 row's 'instead of' clause)". Or reword the 2.0.0 row so it avoids the literal strings, for example "instead of the earlier contract and format". |
| M1 | Inconsistency | MEDIUM | spec.md NFR-005; occurrence_map.yaml exceptions; tasks/WP08 T033 | NFR-005 permits leftover v1 text only "outside the occurrence map's 'keep as history' entries". The rejection-test inputs in `e2e/results.spec.ts`, the 2.0.0 log row, this mission's own artefacts and the new release-checks evidence are deliberate, but they are under `manual_review` entries, not history. T033 already uses the wider list, so tasks and spec disagree. | Reword NFR-005 to "…outside entries the occurrence map exempts (history, and the listed manual_review exceptions)". The verifiable count is then the same in spec and tasks. |
| M2 | Coverage | MEDIUM | spec.md FR-013; tasks.md coverage table; WP07 | FR-013 covers the `newsletter_signup` line and the README paraphrases. The coverage table maps it to WP05 only. WP05's offline checks cover the 7 buttons and the coupon case, not newsletter_signup, and WP07 lists only FR-010, FR-011 and NFR-005, although its risks mention FR-013. | Add FR-013 to WP07's requirements, with a check that the README text after each `—` is byte-identical (for example, `git diff` shows only header-prefix changes on those lines). State that the newsletter_signup line is guarded only by contracts/console-output.md. |
| L1 | Inconsistency | LOW | tasks.md WP05 "Independent test"; lanes.json lane-d | The `offline` project also runs `results-offline.spec.ts`, which needs WP03. WP05 (lane-d) does not depend on lane-b. The WP05 prompt (L86, L175) has a workaround, but tasks.md does not mention it. | Scope tasks.md's WP05 independent test to `e2e/offline-mode.spec.ts --project=offline`. |
| L2 | Inconsistency | LOW | plan.md IC-06; tasks.md WP06/WP08; WP08 T031 | `d007de3` is called "`main` at the mission's start", but it is the spec commit on `feat/console-format-v2` (main `eb53265` + scaffold + spec docs). The code and test count are the same, so the baseline is still valid. | Say "the spec commit `d007de3` (same code as `main` `eb53265`)". |
| L3 | Inconsistency | LOW | tasks.md T032; WP08 T032 heading; research.md R-07 | The text says "four breaks", but the table has breaks a–c plus an unbroken control d. R-07's four rows use three breaks. | Say "three breaks plus a control". |
| L4 | Inconsistency | LOW | plan.md Scale/Scope and Project Structure; tasks.md T011 | Scale/Scope says "4 e2e files" but lists 5 plus vite.config.ts. The plan tree marks `vite.config.ts` CHANGED, the occurrence table says to add a pointer, and T011 says "only if it describes shapes". | Decide whether vite.config.ts changes, and make the count match. |
| L5 | Ambiguity | LOW | contracts/charter-amendment.md (version line, log row) | The amendment date is fixed at 2026-12-01, but ratification happens when the PR merges. QDR-007 says to update the date. | Allow WP01, or the final WP, to set the date to the merge-PR date, or state that 2026-12-01 is the intended amendment date. |
| L6 | Ambiguity | LOW | contracts/charter-amendment.md commit template | The template has the placeholder `docs(WPxx)`. WP01's prompt uses `docs(WP01)`. | Replace it with `WP01` in the contract. |

**Coverage Summary Table:**

| Requirement Key | Has Task? | Task IDs | Notes |
|-----------------|-----------|----------|-------|
| FR-001 charter-rules-name-format-v2 | Yes | WP01 (T001, T003, T004) | |
| FR-002 major-charter-amendment-recorded | Yes | WP01 (T002, T004) | See H1 for the check wording |
| FR-003 results-view-shows-v2-groups | Yes | WP03 (T010), WP06 (T023, T026) | |
| FR-004 results-view-recognises-v2-banner | Yes | WP03 (T009), WP06 (T022) | |
| FR-005 results-view-recognises-v2-only | Yes | WP03 (T009, T010), WP06 (T024) | |
| FR-006 other-scripts-stay-out | Yes | WP03, WP06 (T025) | Ratchet with a positive control |
| FR-007 fixtures-regenerated-as-v2 | Yes | WP04 (T013–T017) | |
| FR-008 e2e-checks-expect-v2 | Yes | WP05 (T018, T019), WP06 (T022, T023) | |
| FR-009 changed-checks-proven-to-fail | Yes | WP05 (T021), WP06 (T026), WP08 (T032) | See L3 |
| FR-010 readme-describes-v2 | Yes | WP07 (T027–T029) | |
| FR-011 mission-contracts-supersede-v1 | Yes | WP02 (T005–T007), WP03 (T011), WP05 (T020), WP06 (T022), WP07 (T030) | |
| FR-012 dated-history-kept | Yes | WP02 (T007), WP08 (T033, T034) | Ratchet via occurrence map |
| FR-013 lines-inside-group-unchanged | Partial | WP05 (T019) | See M2 |
| NFR-001 gates-green-unchanged | Yes | All WPs; WP08 (T031) | |
| NFR-002 e2e-suite-whole | Yes | WP06 (T026), WP08 (T031) | |
| NFR-003 results-view-invisible-in-console | Yes | WP06 (T022), WP08 (T031) | |
| NFR-004 capture-inline-safe | Yes | WP03 (T012) | |
| NFR-005 no-stale-current-text | Yes | WP07 (T030), WP08 (T033) | See M1 |
| C-001 no-v1-support | Yes | WP03 | |
| C-002 scope-boundary | Yes | WP08 | |
| C-003 charter-amendment-process | Yes | WP01 | |
| C-004 no-quadrano-web-dependency | Yes | WP04 | |
| C-005 no-verdict-in-shop | Yes | WP03 | |
| C-006 repository-discipline | Yes | All WPs; WP08 | |
| SC-001 … SC-004 | Yes | WP06, WP08 (SC-002 is pending for the Product Owner), WP01, WP08 | SC-002 cannot be completed by an agent, by design |

**Charter Alignment Issues:** None. QDR-005 is handled as a major amendment with Product Owner sign-off at merge (C-003). QDR-007 is met: the Architect proposes it, md and yaml agree, the reasoning is in the commit, a log row is added and the mechanism changes in the same PR. Charter 1.2.0's "shop never judges" rule is kept (C-005). "A check that can never fail is removed" is enforced by FR-009 and WP08's coverage check. The e2e suite is red between WP03/WP04 and WP05/WP06. That does not conflict with QDR-003, because e2e is a non-gate check and the four gates stay green on every commit.

**Issue references:** `Quadrano-Ltd/quadrano-web#69` is cited as "Parent: see" (context only) and `PR #77` is a PR reference. Neither needs an issue-matrix row.

**Unmapped Tasks:** None. All 35 subtasks map to at least one requirement.

**Occurrence-map spot check:** The current v1 hits outside history paths (`README.md`, `docs/release-checks.md`, `e2e/results.spec.ts`, both fixtures, `site/src/results/console-mirror.ts`) and the four `'%c?%c %s'` stand-ins (`results.spec.ts` ×3, `layout.spec.ts` ×1) all fall under a classified entry and an owning WP. `e2e/a11y.spec.ts` uses `waitForBanner` but has no v1 text, so it needs no edit. It turns green once WP03 and WP04 land.

**Metrics:**

- Total Requirements: 24 (13 FR, 5 NFR, 6 C), plus 4 success criteria
- Total Tasks: 35 subtasks in 8 work packages
- Coverage: 100% of requirements have at least one task (FR-013 is only partly covered; see M2)
- Ambiguity Count: 2
- Duplication Count: 0
- Critical Issues Count: 0

## Next Actions

- **Fix H1 before `/spec-kitty.implement` on WP01.** Change the wording of the agreement check in `contracts/charter-amendment.md`, tasks.md WP01, tasks/WP01 and tasks/WP08 T033, or reword the 2.0.0 row. As written, WP01's own acceptance check fails.
- Medium: reword NFR-005 in spec.md (M1). Add FR-013 to WP07 with a paraphrase-unchanged check (M2).
- Low: the tidy-ups in L1–L6 can be done in the same edit pass.
- Re-run `/spec-kitty.analyze` after editing, because any change to the spec, plan or tasks makes this report stale.
