---
work_package_id: WP08
title: Release evidence
dependencies:
- WP02
- WP05
- WP06
- WP07
requirement_refs:
- FR-009
- SC-002
- SC-004
- NFR-001
- NFR-002
- NFR-003
- NFR-005
- C-002
- C-006
planning_base_branch: feat/console-format-v2
merge_target_branch: feat/console-format-v2
branch_strategy: Planning artifacts for this mission were generated on feat/console-format-v2. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into feat/console-format-v2 unless the human explicitly redirects the landing branch.
base_branch: kitty/mission-console-format-v2-01M8ST2B
base_commit: 4c0cd4d1db1b8f7b0f567a8b3cab5c0a917d242c
created_at: '2026-12-03T05:55:23.649570+00:00'
subtasks:
- T031
- T032
- T033
- T034
- T035
phase: Phase 4 - Docs and evidence
agent: ''
history:
- at: '2026-12-01T22:24:36Z'
  actor: system
  action: Prompt generated via /spec-kitty.tasks
agent_profile: implementer-ivan
authoritative_surface: docs/
create_intent: []
execution_mode: code_change
model: ''
owned_files:
- docs/release-checks.md
role: implementer
tags: []
task_type: implement
tracker_refs: []
---

# Work Package Prompt: WP08 – Release evidence

## ⚡ Do This First: Load Agent Profile

Use the `/spk-charter-profile-load` skill to load the agent profile specified in the frontmatter, and behave according to its guidance before parsing the rest of this prompt.

- **Profile**: `implementer-ivan`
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

On the tree that has all of WP01–WP07, record the evidence only a run can give, in **one new dated section appended** to `docs/release-checks.md`:

- the 4 gates green and unchanged (NFR-001); `verify:*` green;
- the full e2e suite with 0 failed, 0 skipped, and a test count ≥ the mission's spec commit `d007de3` (same code and tests as `main` at `eb53265`) (NFR-002);
- the view-on/view-off Console equality test passing (NFR-003);
- FR-009: **every** changed or new assertion shown to fail against v1 output, one record per break (SC-004: 100%);
- the NFR-005 stale-text sweep, with every remaining hit accounted for;
- a **pending** SC-002 entry for the Product Owner's desktop-Chrome `Quadrano` filter check, ready for them to fill in.

**Done when**:

- `git diff docs/release-checks.md` shows only added lines, after the file's current last line. No earlier section changes: T051 (line ~304–386), T046 (~442) and every v1 record stay word for word (FR-012).
- Each break record names the command, the failing test names and `failed/expected`.
- The SC-002 row says "pending — Product Owner" and holds no result the agent did not observe.
- `pnpm gates` passes on the commit.

## Context & Constraints

- **Plan IC-06**, **research R-07** (the three breaks and what each must fail), **quickstart §2, §3, §6**.
- **No break is ever committed.** Make each in this WP's worktree, run, record, revert, and check `git status` before the next.
- **SC-002 cannot be done by an agent**: it needs the Product Owner in desktop Chrome with a v2 snippet (quickstart §4). Write the entry's frame and leave the result for them. Do not mark this WP blocked for it; the Product Owner completes it before merging (C-003: they sign off by approving and merging).
- **Occurrence map**: `docs/release-checks.md` is a `manual_review` exception, append-only.
- **Existing house style**: look at the `on-page-results-mirror-01M78JHF — gates, device check and page speed (WP08)` section (from line ~387) and mirror its structure: a `##` mission heading, `###` per check, a sign-off table, and "Text for the pull request description".
- **C-002 scope check**: confirm the mission diff touches nothing in quadrano-gtm-template or quadrano-web, no data layer push, scenario or Event Definition, no `site/src/container/**`, and not the FR-017 lint or its exception.
- **C-006**: Conventional Commits, `Agent:` trailer, no prior venture named anywhere in the mission diff or commit messages.

## Branch Strategy

- **Planning base branch**: `feat/console-format-v2`
- **Final merge target**: `feat/console-format-v2`
- Execution worktrees are allocated per computed lane from `lanes.json`; this WP's worktree must contain all of WP01–WP07. Confirm with `git log --oneline` that each WP's commit is present before running anything.

```bash
spec-kitty agent action implement WP08 --agent <name> --mission console-format-v2-01M8ST2B
```

## Subtasks & Detailed Guidance

### Subtask T031 – Merged tree: gates, verifies, full e2e, count

**Steps**:
```bash
git log --oneline feat/console-format-v2..HEAD     # WP01–WP07 commits present (or check against the lane base)
pnpm gates                                          # lint, build, no-secrets, provenance
git diff d007de3 --stat -- scripts/ package.json    # NFR-001: no gate script or setting changed (expect empty)
pnpm verify:scenarios && pnpm verify:container && pnpm verify:offline && pnpm verify:results
pnpm exec playwright install chromium               # only if browsers are missing
pnpm test:e2e                                       # chromium, container-x10, offline
```
Then the NFR-002 count (quickstart §2):
```bash
BASE="$(mktemp -d)/shop-d007de3"
git worktree add --detach "$BASE" d007de3
(cd "$BASE" && pnpm install --frozen-lockfile && pnpm exec playwright test --list | tail -1)
git worktree remove --force "$BASE"
pnpm exec playwright test --list | tail -1
```

**Record**: each command's summary line; baseline and new totals; the name of the NFR-003 test (`the Console records for the 7 presses are equal with the view on and off`) and its pass.

**If anything fails**: stop. Do not fix code in this WP (you own only `docs/release-checks.md`). Report which WP's surface failed and move this WP back with a structured note (QDR-006; three failed attempts → block).

### Subtask T032 – FR-009 prove-fail runs (three breaks and an unbroken control)

**Purpose**: SC-004 — 100% of changed checks fail against v1 output, recorded on the merged tree.

Run each break, record, revert, check `git status --short` is clean before the next:

| # | Break | Command | Must fail |
|---|---|---|---|
| a | v1 fixtures (`git show d007de3:e2e/fixtures/<file>` for both) | `pnpm test:e2e --project=offline` and `pnpm exec playwright test e2e/results.spec.ts e2e/layout.spec.ts --project=chromium` | offline-mode's two header tests (missing `Quadrano · `); the view-on/off test (no `Console format v2` banner); served-snippet row tests (`waitForBanner` times out) |
| b | v1 capture script (`git show d007de3:site/src/results/console-mirror.ts`) | `pnpm exec playwright test e2e/results.spec.ts e2e/layout.spec.ts e2e/results-offline.spec.ts --project=chromium --project=offline` | the v1-group and v1-banner rejection tests; the converted stand-in tests; banner-dependent tests |
| c | v1-shaped stand-ins (rewrite each `'%cQuadrano%c · %c?%c %s', '', '', '', '', x` → `'%c?%c %s', '', '', x` in `results.spec.ts` and `layout.spec.ts`) | `pnpm exec playwright test e2e/results.spec.ts e2e/layout.spec.ts --project=chromium` | every converted stand-in test (no row or header mismatch) |
| d | Control: the merged tree unbroken | `pnpm test:e2e` | nothing (this is the passing reference for a–c) |

For break c, a careful `sed` is fine because you will revert with `git checkout -- e2e/`:
```bash
sed -i "s/'%cQuadrano%c · %c?%c %s', '', '', '', '',/'%c?%c %s', '', '',/g" e2e/results.spec.ts e2e/layout.spec.ts
git diff --stat                                    # confirm the expected number of lines changed
# run
git checkout -- e2e/
```

**Coverage check**: list every assertion that changed or was added in WP05 and WP06 (from `git diff d007de3 -- e2e/*.spec.ts`) and map each to at least one break where it failed. Any changed assertion that fails under none of a–c is a check that can never fail: record it and send it back to its WP rather than writing it up as passing.

**Record per break**: command, the list of failing test titles, `failed/expected` (expected = the number of tests you predicted would fail), and one representative assertion diff.

### Subtask T033 – NFR-005 stale-text sweep

**Steps** (quickstart §6):
```bash
rg -n "Console format v1|format v1|contract v1\.0|\(v1\.0\)" --glob '!node_modules' --glob '!.worktrees'
rg -n "'%c[^Q]?%c %s'|\"%c[^Q]?%c %s\"" e2e site
rg -nP "(?<!· )[✓✗⚠] (add_to_cart|purchase|newsletter_signup)" README.md e2e site .kittify/charter
```
For each hit, record which occurrence-map entry covers it:
- `do_not_change` history (`docs/spike/**`, the briefing, the three finished missions);
- `manual_review` append-only/one-line entries (`docs/release-checks.md` earlier sections; the two old contracts);
- amendment-log rows in `charter.md` (1.0.1 and the new 2.0.0 row);
- this mission's own artefacts;
- `e2e/results.spec.ts`'s deliberate v1-shaped rejection-test inputs (WP06 T024).

Any hit not covered is a finding: record it and route it to the owning WP. Do not fix it here.

### Subtask T034 – Write the new dated section

**Steps**:
1. Append to the end of `docs/release-checks.md` (after the last existing line, with a `---` separator if the file's style uses one):
   ```markdown
   ## console-format-v2-01M8ST2B — Console output format v2 (WP08)

   Checked on 2026-MM-DD against `<short SHA>` (all of WP01–WP07). Quadrano runtime: quadrano-web `809caf0f`, published-artefact contract 1.2.

   ### Gates, verifies and e2e (NFR-001, NFR-002, NFR-003)
   …commands and summary lines; baseline vs new test count…

   ### FR-009 — each changed check fails against v1 (SC-004)
   | Break | Command | Failing tests | Failed / expected |
   |---|---|---|---|
   | a · v1 fixtures | … | … | n / n |
   | b · v1 capture script | … | … | n / n |
   | c · v1-shaped stand-ins | … | … | n / n |
   Coverage: every assertion changed or added in WP05 and WP06 failed under at least one break (list).

   ### NFR-005 — stale v1 text
   …each remaining hit and the occurrence-map entry that keeps it…

   ### SC-002 — `Quadrano` Console filter in desktop Chrome (Product Owner)
   Steps: quickstart §4.
   | Date | Chrome version | Container path | Banner + 7 groups visible, other output hidden? | PO initials |
   |---|---|---|---|---|
   | pending | | | | |
   ```
2. Use the real date and short SHA of the tree you ran on.
3. Write facts only: numbers and names you saw. Where something is pending (SC-002), say "pending".

### Subtask T035 – Sign-off table and pull request text

**Steps**:
1. Add a sign-off table at the end of the new section, following the existing pattern:
   | Check | Status | PO initials |
   |---|---|---|
   | Gates, verifies, e2e on the merged tree | ✅ / ⚠ with numbers | |
   | FR-009 prove-fail (SC-004) | ✅ n of n changed checks failed against v1 | |
   | NFR-005 sweep | ✅ every remaining hit is covered by an occurrence-map entry (list) | |
   | SC-002 Chrome filter | ⏳ pending — Product Owner | |
   | Charter 2.0.0 (C-003) | ⏳ Product Owner approves and merges the pull request | |
2. Add "Text for the pull request description" in a fenced `markdown` block: a 4–6 line summary of the change (v2 only, no v1 support — C-001), the evidence pointer (this section), and the two Product Owner actions (SC-002 check; approve and merge as the Charter 2.0.0 sign-off). End it with the line `🤖 Generated with [Claude Code](https://claude.com/claude-code)` only if the agent writing it is Claude Code.
3. `pnpm gates`, confirm `git diff --numstat docs/release-checks.md` shows `N 0` (additions only), then commit:
   ```
   docs(WP08): record Console output format v2 release evidence

   Gates, verifies and e2e on the merged tree; FR-009 prove-fail runs against
   v1 fixtures, the v1 capture script and v1-shaped stand-ins; NFR-005 sweep;
   SC-002 left pending for the Product Owner.

   Agent: <name>
   ```

## Test Strategy

No test files change. This WP runs the suite and records results.

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Editing an earlier record (FR-012) | numstat must show 0 deletions |
| A break left in the tree or committed | `git status --short` clean before each next step and before commit |
| Writing up a check that never failed | T032 coverage check; route it back instead |
| Claiming SC-002 | Row stays "pending" until the Product Owner fills it |
| Fixing code from this WP | Out of scope; route to the owning WP |

## Review Guidance

- Re-run `pnpm gates`, `pnpm test:e2e` and at least one break (b is the quickest decisive one).
- Confirm the diff to `docs/release-checks.md` is additions only, at the end.
- Spot-check the coverage list against `git diff d007de3 -- e2e/*.spec.ts`.
- Confirm SC-002 is pending, not filled in.

## Activity Log

- 2026-12-01T22:24:36Z – system – Prompt created.
