---
work_package_id: WP02
title: Contract hand-over lines
dependencies:
- WP01
requirement_refs:
- FR-011
- FR-012
planning_base_branch: feat/console-format-v2
merge_target_branch: feat/console-format-v2
branch_strategy: Planning artifacts for this mission were generated on feat/console-format-v2. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into feat/console-format-v2 unless the human explicitly redirects the landing branch.
subtasks:
- T005
- T006
- T007
phase: Phase 1 - Rulebook
agent: ''
history:
- at: '2026-12-01T22:24:36Z'
  actor: system
  action: Prompt generated via /spec-kitty.tasks
agent_profile: architect-alphonso
authoritative_surface: kitty-specs/
create_intent: []
execution_mode: planning_artifact
model: ''
owned_files:
- kitty-specs/demo-shop-01M5QW5Y/contracts/datalayer-pushes.md
- kitty-specs/on-page-results-mirror-01M78JHF/contracts/console-capture.md
role: architect
tags: []
task_type: implement
tracker_refs: []
---

# Work Package Prompt: WP02 – Contract hand-over lines

## ⚡ Do This First: Load Agent Profile

Use the `/spk-charter-profile-load` skill to load the agent profile specified in the frontmatter, and behave according to its guidance before parsing the rest of this prompt.

- **Profile**: `architect-alphonso`
- **Role**: `architect`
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

Give the expected Console text and the Results view's recognised shapes **one current home** each, without rewriting history (FR-011, FR-012, Decision Moment `DM-01M8ST6HP56GWZ2XF7PWENMTEA`).

This mission already owns the two new contracts:
- [`contracts/console-output.md`](../contracts/console-output.md) — the expected v2 Console output per scenario;
- [`contracts/results-recognition.md`](../contracts/results-recognition.md) — the v2 shapes the Results view recognises.

This WP adds **exactly one line** to each of the two old v1 contracts in finished missions, saying which parts are superseded and which parts still govern. Their v1 text stays exactly as it is.

**Done when**:

- Each old contract has one new line directly under its title (the `# …` heading), with one blank line around it, and nothing else changed.
- `git diff --numstat` for each file reports `2 0` at most (the line plus one blank separator line) and no `-` lines; see T007 for the exact check.
- No other file under `kitty-specs/demo-shop-01M5QW5Y/`, `kitty-specs/on-page-results-mirror-01M78JHF/` or `kitty-specs/byo-gtm-container-01M64PAZ/` changes.

## Context & Constraints

- **Research R-04** gives the exact text of each line and why each is scoped rather than superseding the whole contract: the demo-shop contract still governs push shapes, sequence and invariants (`pnpm verify:scenarios` and `e2e/playground.spec.ts` rely on it); the console-capture contract still governs placement, ES5 safety, on/off behaviour and the page interface (the build checks and `vite.config.ts` comments cite it).
- **Precedent**: charter 1.1.0, where demo-shop FR-003 was superseded by FR-001 of mission `byo-gtm-container-01M64PAZ`.
- **Occurrence map**: both files are `manual_review` exceptions listed *before* their missions' `do_not_change` globs. That ordering is what lets these two lines through; everything else in those missions stays blocked.
- **Execution mode**: `planning_artifact`. All owned files are under `kitty-specs/`.
- **C-006**: Conventional Commits scoped to this WP, `Agent:` trailer, stage files by name.

## Branch Strategy

- **Planning base branch**: `feat/console-format-v2`
- **Final merge target**: `feat/console-format-v2`
- Execution worktrees are allocated per computed lane from `lanes.json`.

```bash
spec-kitty agent action implement WP02 --agent <name> --mission console-format-v2-01M8ST2B
```

## Subtasks & Detailed Guidance

### Subtask T005 – Supersede line in demo-shop `contracts/datalayer-pushes.md`

**Purpose**: Hand the expected Console groups and lines to this mission's `console-output.md`, while push shapes stay here.

**Steps**:
1. Open `kitty-specs/demo-shop-01M5QW5Y/contracts/datalayer-pushes.md`. Find the title (the first `# ` line).
2. Directly below it, insert one blank line (if there isn't one) and this line, verbatim, as a Markdown blockquote:
   ```markdown
   > Superseded by `kitty-specs/console-format-v2-01M8ST2B/contracts/console-output.md` for every expected Console group and line (Console output format v2, published-artefact contract 1.2); the push shapes, sequence and invariants below still govern.
   ```
3. Keep exactly one blank line between the new line and whatever followed the title before.

**Files**: `kitty-specs/demo-shop-01M5QW5Y/contracts/datalayer-pushes.md` (+1 line, plus a blank separator if needed)

**Validation**:
- [ ] The line matches R-04 character for character (backticked path, U+002C commas, the semicolon).
- [ ] No v1 header, banner or message in the file changed.

### Subtask T006 – Supersede line in on-page-results-mirror `contracts/console-capture.md`

**Purpose**: Hand "Shapes recognised" to this mission's `results-recognition.md`, while placement, ES5, on/off behaviour, never-does and page interface stay here.

**Steps**:
1. Open `kitty-specs/on-page-results-mirror-01M78JHF/contracts/console-capture.md`. Find the title.
2. Directly below it, insert:
   ```markdown
   > Superseded by `kitty-specs/console-format-v2-01M8ST2B/contracts/results-recognition.md` for "Shapes recognised" (Console output format v2); placement, the on/off behaviour, what the script never does, the page interface and the checks below still govern.
   ```
3. Same blank-line rule as T005.

**Files**: `kitty-specs/on-page-results-mirror-01M78JHF/contracts/console-capture.md` (+1 line)

**Validation**:
- [ ] The line matches R-04 exactly.
- [ ] The v1 "Shapes recognised" table is unchanged.

### Subtask T007 – Prove each file gained exactly one line and nothing else changed

**Purpose**: The bulk-edit review gate and FR-012 both depend on these being pure additions.

**Steps**:
1. Run:
   ```bash
   git diff --numstat -- kitty-specs/demo-shop-01M5QW5Y kitty-specs/on-page-results-mirror-01M78JHF kitty-specs/byo-gtm-container-01M64PAZ
   ```
   Expected: exactly two rows, one per file, each with `0` in the deleted column and `1` or `2` in the added column (2 only if a blank separator line was needed).
2. Run `git diff -U0` on the two files and confirm the only non-blank `+` line is the supersede line.
3. Check that both target paths in the lines resolve:
   ```bash
   test -f kitty-specs/console-format-v2-01M8ST2B/contracts/console-output.md && test -f kitty-specs/console-format-v2-01M8ST2B/contracts/results-recognition.md && echo targets-ok
   ```
4. Commit:
   ```
   docs(WP02): mark the v1 Console contracts superseded by console-format-v2

   Adds one scoped "Superseded by …" line to demo-shop datalayer-pushes.md and
   on-page-results-mirror console-capture.md (FR-011). Their v1 text is kept as
   history (FR-012); push shapes and capture placement still govern there.

   Agent: <name>
   ```

**Validation**:
- [ ] numstat output pasted into the Activity Log.
- [ ] `targets-ok` printed.

## Test Strategy

No tests; this WP changes two documents. The numstat check is the proof.

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| "Tidying" a finished mission's file | numstat must show 0 deletions; the occurrence map blocks other files |
| Superseding the whole contract by accident | Use R-04's scoped text verbatim |
| Line placed somewhere other than under the title | Reviewer checks position; the line is the first thing a reader sees |

## Review Guidance

- Re-run the numstat command; expect two rows, 0 deletions each.
- Compare each line with research R-04 character for character.
- Confirm no other file in the three finished missions changed.

## Activity Log

- 2026-12-01T22:24:36Z – system – Prompt created.
