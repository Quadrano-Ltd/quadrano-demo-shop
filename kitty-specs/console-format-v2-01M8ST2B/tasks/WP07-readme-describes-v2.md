---
work_package_id: WP07
title: README describes v2
dependencies:
- WP01
requirement_refs:
- FR-010
- FR-011
- NFR-005
- FR-013
planning_base_branch: feat/console-format-v2
merge_target_branch: feat/console-format-v2
branch_strategy: Planning artifacts for this mission were generated on feat/console-format-v2. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into feat/console-format-v2 unless the human explicitly redirects the landing branch.
base_branch: kitty/mission-console-format-v2-01M8ST2B
base_commit: e3cef263ce97e5b768aca96b30861a7e0c69ddfb
created_at: '2026-12-02T22:18:33.923018+00:00'
subtasks:
- T027
- T028
- T029
- T030
phase: Phase 4 - Docs and evidence
agent: ''
history:
- at: '2026-12-01T22:24:36Z'
  actor: system
  action: Prompt generated via /spec-kitty.tasks
agent_profile: implementer-ivan
authoritative_surface: README.md
create_intent: []
execution_mode: code_change
model: ''
owned_files:
- README.md
role: implementer
tags: []
task_type: implement
tracker_refs: []
---

# Work Package Prompt: WP07 – README describes v2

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

Make the README describe **Console output format v2 as current behaviour**, so a presenter reading it before going on stage sees what the Console will show (User Story 3, FR-010), and point its "exact text" link at this mission's contract (FR-011).

**Done when**:

- Every push group header quoted in the README is a v2 header (`Quadrano · ✓ add_to_cart`, `Quadrano · ✗ purchase · 1 error`, …).
- The "Finding Quadrano's output in a busy Console" section tells the presenter to type `Quadrano` into the Console filter and contains **no regex** (not even in a code block).
- The Q&A answer describes v2 as current behaviour, not future work, and no longer calls the contract "frozen".
- The "exact, character-for-character text" link points at `kitty-specs/console-format-v2-01M8ST2B/contracts/console-output.md`.
- Every paraphrase after a `—` in the scenario table is unchanged (FR-013 applies to the message text; the README's summaries are kept).
- `git diff --word-diff=plain -- README.md` shows only `{+Quadrano · +}` insertions on the scenario-table, stage-loop and `newsletter_signup` lines (FR-013).
- Line 7 (`every ✓ or ✗ verdict`) is unchanged; it is still true.
- `pnpm gates` passes.

## Context & Constraints

- **Plan, Occurrence classification**: README lines 49, 54–59, 61 (link), 81, 89–97 change; line 7 is unchanged.
- **Contract**: [`contracts/console-output.md`](../contracts/console-output.md) has every v2 header, including `newsletter_signup`.
- **Spec, User Story 3, scenario 2**: with the `Quadrano` filter in Chrome, the banner and all 7 push groups are visible and the rest of the page's output is hidden. The README may say this is how the filter works; it must **not** claim a dated confirmation until the Product Owner records the SC-002 check (WP08 leaves a pending entry for it). The old text's "Confirmed in Chrome on 2026-11-16" was about the regex and must go with it.
- **Terminology Canon**: Event Definition, Attribute, Specification, Version — used exactly. Use the spec's Domain Language names: "push group", "banner", "Results view". Avoid "v2 logs", "new logging".
- **Tone**: the README is for a presenter. Short, direct sentences; keep the existing voice.
- **Occurrence map**: `user_facing_strings: rename_if_user_visible`.

## Branch Strategy

- **Planning base branch**: `feat/console-format-v2`
- **Final merge target**: `feat/console-format-v2`
- Execution worktrees are allocated per computed lane from `lanes.json`.

```bash
spec-kitty agent action implement WP07 --agent <name> --mission console-format-v2-01M8ST2B
```

## Subtasks & Detailed Guidance

### Subtask T027 – Stage-loop line and scenario table

**Steps**:
1. Line 49: `- **Add to basket** pushes `add_to_cart`; the Console shows `✓ add_to_cart`.` → `` …the Console shows `Quadrano · ✓ add_to_cart`. ``
2. Scenario table (lines 52–59): prefix each header in the "Expected Console group (summary)" column with `Quadrano · `. Keep everything after `—` exactly:

   | Scenario | New cell |
   |---|---|
   | Correct | `` `Quadrano · ✓ purchase` `` |
   | 1 · Missing value | `` `Quadrano · ✗ purchase · 1 error` — value is required but missing `` |
   | 2 · Value as text | `` `Quadrano · ✗ purchase · 1 error` — value should be a number, got `"12.99"` `` |
   | 3 · Wrong-case key | `` `Quadrano · ✗ purchase · 1 error, 1 warning` — missing `transaction_id`, `transactionId` not in the Event Definition `` |
   | 4 · Lower-case currency | `` `Quadrano · ✗ purchase · 1 error` — currency should be GBP, EUR or USD `` |
   | Spare · Bad transaction ID | `` `Quadrano · ✗ purchase · 1 error` — transaction_id should match the pattern `` |

**Validation**:
- [ ] `git diff -U0 README.md` for these lines shows only `Quadrano · ` inserted inside the backticks.

### Subtask T028 – `newsletter_signup` beat

**Steps**: line 81 — change `` `✓ newsletter_signup` `` → `` `Quadrano · ✓ newsletter_signup` `` and `` `✗ newsletter_signup · 1 error` `` → `` `Quadrano · ✗ newsletter_signup · 1 error` ``. The `No Event Definition` info line is already v2-compatible (it was branded in v1 too) and stays as it is.

**Validation**:
- [ ] The headers match `contracts/console-output.md`'s `newsletter_signup` table.

### Subtask T029 – Plain `Quadrano` filter; Q&A as current behaviour

**Steps**:
1. Rewrite lines 89–95 (the paragraph, the regex code block and its follow-up sentence) as a short instruction. Suggested text (adjust only for flow; keep the facts):
   > In Console output format v2, every line Quadrano writes starts with `Quadrano ·`: the banner, every push group, info lines and warnings. Type `Quadrano` into the Console filter box. It keeps the banner and every push group, and hides the rest of the page's output.
2. Delete the regex code block entirely. No regex anywhere in the section.
3. Rewrite line 97 (the Q&A). Suggested:
   > **If someone in the audience asks how to find Quadrano's output**, the answer is: "Type `Quadrano` into the Console filter. Every line Quadrano writes, including each push result, starts with `Quadrano ·`."
   Remove "planned after the talk" and "frozen published-artefact contract". Do not mention format v1 in the Q&A.
4. Keep the section heading `### Finding Quadrano's output in a busy Console`.

**Validation**:
- [ ] `rg -n "\^\[|regex|/\^" README.md` returns nothing.
- [ ] `rg -n "frozen|after the talk|format v1" README.md` returns nothing.

### Subtask T030 – Contract link and README sweep

**Steps**:
1. Line 61: change the link text and target to `` [`kitty-specs/console-format-v2-01M8ST2B/contracts/console-output.md`](kitty-specs/console-format-v2-01M8ST2B/contracts/console-output.md) ``. Keep "— compare against that."
2. Sweep (quickstart §6, README only):
   ```bash
   rg -n "Console format v1|format v1|contract v1\.0|\(v1\.0\)" README.md
   rg -nP "(?<!· )[✓✗⚠] (add_to_cart|purchase|newsletter_signup)" README.md
   ```
   Both must return nothing. Line 7 (`every ✓ or ✗ verdict`) does not match the second pattern.
3. Check the link resolves: `test -f kitty-specs/console-format-v2-01M8ST2B/contracts/console-output.md && echo ok`.
4. `pnpm gates`, then commit:
   ```
   docs(WP07): README describes Console output format v2

   v2 headers in the stage loop, scenario table and newsletter_signup beat; a
   plain "Quadrano" Console filter replaces the regex tip; the Q&A describes v2
   as current. The exact-text link points at console-format-v2
   contracts/console-output.md.

   Agent: <name>
   ```

**Validation**:
- [ ] Both sweeps empty; link check `ok`; gates green.

## Test Strategy

Documentation only. The sweeps are the check. The Chrome filter itself is verified by the Product Owner (SC-002, recorded in WP08).

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Changing a paraphrase | Diff must show only `Quadrano · ` insertions in the table |
| Leaving a regex fragment | `rg` sweep in T029 |
| Claiming a dated Chrome confirmation that hasn't happened | No date in the filter section; SC-002 lives in `docs/release-checks.md` |
| Editing line 7 | It is still true; leave it |

## Review Guidance

- Read the "Before going on stage" section as a presenter would: is the one-word filter clear?
- Re-run the two sweeps.
- Compare every header with `contracts/console-output.md`.

## Activity Log

- 2026-12-01T22:24:36Z – system – Prompt created.
