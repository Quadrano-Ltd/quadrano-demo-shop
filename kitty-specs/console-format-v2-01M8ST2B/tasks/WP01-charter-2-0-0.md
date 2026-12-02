---
work_package_id: WP01
title: Charter 2.0.0
dependencies: []
requirement_refs:
- FR-001
- FR-002
- C-003
- SC-003
planning_base_branch: feat/console-format-v2
merge_target_branch: feat/console-format-v2
branch_strategy: Planning artifacts for this mission were generated on feat/console-format-v2. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into feat/console-format-v2 unless the human explicitly redirects the landing branch.
base_branch: kitty/mission-console-format-v2-01M8ST2B
base_commit: 84cd09b231879fd0fbe6437a0befb5bcdfb26b53
created_at: '2026-12-02T21:56:28.389827+00:00'
subtasks:
- T001
- T002
- T003
- T004
phase: Phase 1 - Rulebook
agent: ''
history:
- at: '2026-12-01T22:24:36Z'
  actor: system
  action: Prompt generated via /spec-kitty.tasks
agent_profile: architect-alphonso
authoritative_surface: .kittify/charter/
create_intent: []
execution_mode: code_change
model: ''
owned_files:
- .kittify/charter/charter.md
- .kittify/charter/charter.yaml
role: architect
tags: []
task_type: implement
tracker_refs: []
---

# Work Package Prompt: WP01 – Charter 2.0.0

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

Amend the Charter from 1.2.0 to **2.0.0 (major)**. Every current rule that names the Console format must name **Console output format v2** and **published-artefact contract 1.2**, in both `charter.md` and `charter.yaml` (FR-001). The change is recorded as a major amendment proposed by the Architect, with an amendment-log row that names the mechanism changed in the same pull request and the two v1 contracts this mission supersedes (FR-002, C-003).

The exact wording was proposed by the Architect in [`contracts/charter-amendment.md`](../contracts/charter-amendment.md). **Apply it as written. Do not reword it.**

**Why this WP is first:** Spec Kitty injects the Charter's *Policy Summary*, *Code Review Checklist* and *Regression Vigilance* into every implement and review prompt. Until this lands, every reviewer is told that format v1 is correct, so correct v2 output in WP03–WP07 would be judged a regression.

**Done when**:

- `charter.md` reads `**Version 2.0.0** · adopted 2026-10-24, amended 2026-12-01 · …` (rest of the line unchanged).
- The six current-rule locations listed in the contract carry the new text word for word.
- A 2.0.0 amendment-log row is appended after the 1.2.0 row, word for word from the contract.
- The amendment-log rows 1.0.0 to 1.2.0 are byte-for-byte unchanged (they are history, FR-012).
- The headings *Policy Summary*, *Terminology Canon*, *Code Review Checklist* and *Regression Vigilance* are unchanged.
- `charter.yaml` QDR-005 names contract 1.2 (Console output format v2), and nothing else in the yaml changes.
- `rg -n "v1\.0|format v1" .kittify/charter/ | rg -v ':\| [0-9]+\.[0-9]+\.[0-9]+ \| 20[0-9]{2}-'` prints nothing: every remaining v1 mention is in an amendment-log row, including the 2.0.0 row's "instead of contract v1.0 (format v1)" (SC-003).
- `pnpm gates` passes.

## Context & Constraints

- **Spec**: User Story 2; FR-001, FR-002; C-003 (QDR-007 process); SC-003.
- **Plan**: IC-01 (Charter 2.0.0 and contract hand-over). The two "Superseded by …" lines are **not** in this WP; they are WP02 (ownership rule: `kitty-specs/` edits live in a planning-artifact WP).
- **Occurrence map**: `.kittify/charter/charter.md` and `charter.yaml` are `manual_review` exceptions. Every line you change must be one the contract names.
- **QDR-007** requires the amendment to: update the version and date; keep `charter.yaml` in agreement; explain its reasoning in the commit message; add an amendment-log row; change the enforcing mechanism in the same pull request. The mechanism (Results view, fixtures, e2e) changes in WP03–WP06 of this same mission pull request, which is why the log row names them.
- **C-006**: Conventional Commits scoped to this WP with the `Agent:` trailer; no blanket staging; no prior venture named anywhere.
- Do **not** change Code Review Checklist item 5. The contract leaves it as it is.

## Branch Strategy

- **Planning base branch**: `feat/console-format-v2`
- **Final merge target**: `feat/console-format-v2` (the mission reaches `main` by one pull request; the Product Owner signs off by approving and merging it, QDR-005)
- Execution worktrees are allocated per computed lane from `lanes.json`; do not pick a base branch by hand.

Start with:

```bash
spec-kitty agent action implement WP01 --agent <name> --mission console-format-v2-01M8ST2B
```

## Subtasks & Detailed Guidance

### Subtask T001 – Apply the six current-rule replacements in `charter.md`

**Purpose**: Make every current rule name format v2 and contract 1.2.

**Steps** — for each row of the contract's "`charter.md` — replacements" table (except the version line, which is T002), find the current text and replace it with the new text exactly:

1. **Policy Summary, 5th bullet** (currently line 18): `The shop depends only on the frozen published-artefact contract (QDR-005); …` → the contract's new text.
2. **QDR-005 section, first paragraph** (currently line 75): replace only the first sentence (`The shop depends only on the frozen published-artefact contract (v1.0) — the Console output format and runtime guarantees it describes are promises we cannot change.`). The following sentence about `quadrano.com` and the section's second paragraph stay as they are.
3. **Verification that proves something, 1st bullet** (currently line 113): the contract abbreviates the unchanged start of the bullet with `…`. Keep `The whole point of the shop is honest signal: a correct push logs ✓, and` and replace from `each broken push logs ✗ …` to the end of the bullet with the contract's text. The result names `mission console-format-v2-01M8ST2B's contract (`contracts/console-output.md`)` and ends `the wording is format v2's.`
4. **Code Review Checklist, item 6** (currently line 128): replace the whole item text after `6. ` with the contract's text, keeping the `**Broken pushes:**` label.
5. **Regression Vigilance, 2nd bullet** (currently line 136): `**Guard the published-artefact contract.** It is frozen; …` → `**Guard the published-artefact contract (version 1.2).** It changes only by a major amendment; …`.
6. **How the Charter is enforced, QDR-005 row** (currently line 151): replace the right-hand cell only. Keep the left cell `Published-artefact contract (QDR-005)`.

**Files**: `.kittify/charter/charter.md`

**Validation**:
- [ ] `rg -n "frozen" .kittify/charter/charter.md` returns nothing outside the amendment log (1.0.1's row says "frozen under QDR-005"; that is history and stays).
- [ ] Each new text is a character-for-character copy of the contract (the `·` is U+00B7; backticks around file paths are kept).
- [ ] No heading line changed: `git diff -U0 .kittify/charter/charter.md | rg "^[-+]#"` returns nothing.

**Edge cases**:
- The contract's table cells contain backticks inside backticks (e.g. `` `contracts/console-output.md` ``). In the Charter, the path is in single backticks as normal Markdown inline code.
- Do not "tidy" neighbouring bullets. The bulk-edit review compares the diff with the map; any extra changed line is a finding.

### Subtask T002 – Bump the version line and append the 2.0.0 amendment-log row

**Purpose**: Record the amendment as QDR-007 requires (FR-002).

**Steps**:
1. Line 3: `**Version 1.2.0** · adopted 2026-10-24, amended 2026-11-13 · ratified when merged to `main` · see the [amendment log](#amendment-log)` → change only `1.2.0` to `2.0.0` and `2026-11-13` to `2026-12-01`.
2. Append the contract's 2.0.0 row as the last row of the amendment-log table, directly after the 1.2.0 row. Copy the Summary cell exactly; it is long and must stay on one table row (no line breaks inside the cell).
3. Leave rows 1.0.0, 1.0.1, 1.1.0, 1.1.1 and 1.2.0 untouched.

**Files**: `.kittify/charter/charter.md`

**Validation**:
- [ ] `git diff .kittify/charter/charter.md` shows the log change as one `+` line only, with no `-` line in the log.
- [ ] The rendered table still has 4 columns on every row (count the unescaped `|` characters: 5 per row).

### Subtask T003 – Change QDR-005's description in `charter.yaml`

**Purpose**: Keep the machine-readable form in agreement (C-003).

**Steps**:
1. In `.kittify/charter/charter.yaml`, directive `QDR-005` (around line 77), the `description` is a folded scalar (`>-`). Its first sentence currently spans two lines:
   ```yaml
       The shop depends only on the frozen published-artefact contract (v1.0),
       not on how quadrano.com is built. Changing the contract is a major
   ```
2. Replace the sentence with `The shop depends only on the published-artefact contract, version 1.2 (Console output format v2), not on how quadrano.com is built.` Re-wrap the folded lines at a similar width (about 76 characters) with the same 6-space indent. Folded scalars join lines with a space, so the parsed string is what matters.
3. Change nothing else in the file: not the rest of the description, not the other directives, not any governance setting.

**Files**: `.kittify/charter/charter.yaml`

**Validation**:
- [ ] The parsed value starts with the new sentence and the remaining sentences are unchanged. Check with Node (no new dependency is needed if the repo already parses YAML somewhere; otherwise compare by eye and run `spec-kitty charter context --action implement --json`, which fails on invalid YAML):
  ```bash
  spec-kitty charter context --action implement --json > /dev/null && echo yaml-ok
  ```
- [ ] `git diff --stat .kittify/charter/charter.yaml` shows only the lines of that one description changing.

### Subtask T004 – Agreement check, context check, gates, commit

**Purpose**: Prove User Story 2's independent test and ship the amendment with its reasoning.

**Steps**:
1. Agreement grep (the contract's "Agreement check"):
   ```bash
   rg -n "v1\.0|format v1" .kittify/charter/ | rg -v ':\| [0-9]+\.[0-9]+\.[0-9]+ \| 20[0-9]{2}-'
   ```
   Expect no output. Also paste the unfiltered `rg -n "v1\.0|format v1" .kittify/charter/` output into the Activity Log, so the reviewer can see the log-row hits (1.0.1 and 2.0.0).
2. Both files name contract 1.2 for QDR-005:
   ```bash
   rg -n "1\.2" .kittify/charter/charter.md .kittify/charter/charter.yaml
   ```
3. Context check:
   ```bash
   spec-kitty charter context --action implement --json
   spec-kitty charter context --action review --json
   ```
   Confirm the injected Policy Summary, Code Review Checklist item 6 and Regression Vigilance show format v2 / contract 1.2, and that no current rule shows format v1 or v1.0. If the context is cached, follow the command's own refresh/sync instruction; do not edit any file outside your owned files to force it.
4. `pnpm gates` (lint, build, no-secrets, provenance) must pass.
5. Commit with the reasoning message from the contract, scoped to this WP:
   ```
   docs(WP01): amend Charter to 2.0.0 for Console output format v2

   Quadrano released Console output format v2 (published-artefact contract 1.2,
   quadrano-web 809caf0f) on 2026-12-01. The Charter still named format v1 and
   contract v1.0, so reviews would judge correct v2 output a regression. Major:
   the contract the shop depends on changes. The mechanism (Results view
   recognition, fixtures, e2e checks) changes in the same pull request.

   Agent: <name>
   ```
   Stage the two files by name (`git add .kittify/charter/charter.md .kittify/charter/charter.yaml`), never `git add -A`.

**Validation**:
- [ ] Agreement grep output recorded.
- [ ] Context output excerpt recorded (the three injected sections).
- [ ] `pnpm gates` green.

## Test Strategy

No code changes, so no new tests. The checks are the grep, the charter context commands and `pnpm gates`. The reviewer re-runs all three.

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Rewording the contract text | Copy from `contracts/charter-amendment.md`; reviewer diffs each new line against the contract |
| An injected heading changes and Spec Kitty stops injecting a section | `git diff -U0 … | rg "^[-+]#"` must be empty |
| Editing a pre-2.0.0 log row | The diff must have no `-` line inside the amendment log |
| yaml and md disagree | T004 step 2; both name contract 1.2 for QDR-005 |
| Folded-scalar re-wrap breaks the YAML | `spec-kitty charter context` parses it; gates also run |

## Review Guidance

- Re-run `pnpm gates`, the agreement grep and both `spec-kitty charter context` commands yourself.
- Compare each changed line with the contract, character for character.
- Confirm checklist item 5 is unchanged and only item 6 changed.
- Confirm the commit message carries the reasoning (QDR-007) and the `Agent:` trailer.
- This WP is reviewed against the **new** rules it introduces; later WPs are reviewed against them too.

## Activity Log

- 2026-12-01T22:24:36Z – system – Prompt created.
