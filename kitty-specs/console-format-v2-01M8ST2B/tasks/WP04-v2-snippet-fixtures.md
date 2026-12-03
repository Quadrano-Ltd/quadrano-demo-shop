---
work_package_id: WP04
title: v2 snippet fixtures
dependencies:
- WP01
requirement_refs:
- FR-007
- C-004
planning_base_branch: feat/console-format-v2
merge_target_branch: feat/console-format-v2
branch_strategy: Planning artifacts for this mission were generated on feat/console-format-v2. During /spec-kitty.implement this WP may branch from a dependency-specific base, but completed changes must merge back into feat/console-format-v2 unless the human explicitly redirects the landing branch.
base_branch: kitty/mission-console-format-v2-01M8ST2B
base_commit: f9db5b5c9acde7af8c9d37ad1ee15daa9fefb14a
created_at: '2026-12-02T22:18:00.681494+00:00'
subtasks:
- T013
- T014
- T015
- T016
- T017
phase: Phase 2 - Mechanism
agent: ''
history:
- at: '2026-12-01T22:24:36Z'
  actor: system
  action: Prompt generated via /spec-kitty.tasks
agent_profile: implementer-ivan
authoritative_surface: e2e/fixtures/
create_intent: []
execution_mode: code_change
model: ''
owned_files:
- e2e/fixtures/offline-snippet-before-step8.txt
- e2e/fixtures/offline-snippet-after-step8.txt
- e2e/fixtures/offline-snippets.source.md
role: implementer
tags: []
task_type: implement
tracker_refs: []
---

# Work Package Prompt: WP04 – v2 snippet fixtures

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

Regenerate both committed snippet fixtures as **real Console output format v2 snippets**, compiled by quadrano-web at `809caf0f` for the **same Specification** the v1 fixtures carry, and update their provenance record (FR-007, C-004, QDR-001).

**Done when**:

- `e2e/fixtures/offline-snippet-before-step8.txt` and `…-after-step8.txt` are the compiler's output at `809caf0fdcdc96954f5f255f7c1bb2b3f3399c35`, with `builtAt` `2026-12-01T00:00:00.000Z`.
- Each contains ` · Console format v2 · ` and does not contain `Console format v1`.
- Each new fixture's serialised rule table is **byte-identical** to the old fixture's (same Specification).
- A word diff of old against new shows only the runtime body, the integrity hash in the `/*! quadrano … */` comment, and the `built:` timestamp changing.
- `specIdOf()` (in `e2e/snippets.ts`) still returns `abcd2345efgh` for both.
- `offline-snippets.source.md` records the new commit, date, command and `builtAt`, and keeps its provenance paragraph.
- The temporary quadrano-web worktree is removed and pruned; the Product Owner's `../quadrano-web` checkout shows only its own pre-existing edit.
- No generator file is committed in either repository.

## Context & Constraints

- **Decision `DM-01M8STRG1YQNNEBCKB9FVTHP53` (Product Owner, 2026-12-01)**: build in a **temporary detached worktree** of quadrano-web at `809caf0f`, outside both repos. **Never** check out, reset, stash, pull or fast-forward in `../quadrano-web` itself. That checkout is on `main` at `c44ace3d` with an uncommitted edit to `apps/web/AGENTS.md` that must survive untouched.
- **Research R-05** has the finding (the v1 generator was deleted and is in no commit; the public entry point is `compileSnippet` in `packages/quadrano/compiler/src/snippet.ts`) and the verification list.
- **Quickstart §1** has the commands. Use Git Bash syntax on Windows.
- **C-004 / QDR-002**: the shop never imports or depends on quadrano-web. Nothing is installed in this repo. The quadrano-web install uses its own frozen lockfile in the throwaway worktree (DIRECTIVE_051 does not apply: no dependency decision is made here).
- **QDR-001**: the fixtures are Quadrano's own compiler output. Name no prior venture anywhere, including in the provenance record and commit message.
- **QDR-004**: the fixtures carry only the spec ID `abcd2345efgh`; no container ID may appear. `pnpm gates` runs no-secrets over them.
- **Occurrence map**: `tests_fixtures: rename`. File names stay the same (`filesystem_paths: manual_review` — no path changes).
- **e2e during this WP**: `offline-mode.spec.ts` still expects v1 headers until WP05 lands, and `results.spec.ts` still waits for a v1 banner until WP06. Red e2e in this lane is expected; do not edit `e2e/*.spec.ts` here.

### Current fixture anatomy (to guide extraction)

Each fixture is a `<script>` block. It sets `window._quadrano = {"specId":"abcd2345efgh",…}`, then injects a script whose `s.text` is a JSON-escaped string starting:

```
/*! quadrano abcd2345efgh local sha256:<hash> built:2026-11-03T00:00:00.000Z */\n(function(t,n,e){…runtime…})([1,[[\"add_to_cart\", … ]]],\"abcd2345efgh\",\"local\");\n
```

The serialised rule table is the first argument of the final call: from `})([1,` up to (not including) `,\"abcd2345efgh\",\"local\")`. For example the before-step-8 table contains `[\"transaction_id\",1,\"s\",{\"p\":\"^T-[0-9]{6}$\"}]`.

## Branch Strategy

- **Planning base branch**: `feat/console-format-v2`
- **Final merge target**: `feat/console-format-v2`
- Execution worktrees are allocated per computed lane from `lanes.json`. The quadrano-web worktree in this WP is a separate, temporary thing outside both repos.

```bash
spec-kitty agent action implement WP04 --agent <name> --mission console-format-v2-01M8ST2B
```

## Subtasks & Detailed Guidance

### Subtask T013 – Create the temporary detached worktree and install

**Purpose**: Get an exact build of the released compiler without touching the Product Owner's checkout.

**Steps** (run from this WP's shop worktree; `../quadrano-web` must resolve to the Product Owner's quadrano-web checkout — if your worktree is nested deeper, use the absolute path to that checkout instead):
```bash
QW=/c/Users/barry_quadrano/gh/quadrano-web        # adjust if the checkout lives elsewhere; ask if unsure
git -C "$QW" status --short                         # record: expect only the AGENTS.md edit
git -C "$QW" cat-file -t 809caf0f                    # expect: commit
SCRATCH="$(mktemp -d)"                               # outside both repositories
git -C "$QW" worktree add --detach "$SCRATCH/qw-809caf0f" 809caf0f
cd "$SCRATCH/qw-809caf0f"
git rev-parse HEAD                                   # expect 809caf0fdcdc96954f5f255f7c1bb2b3f3399c35
pnpm install --frozen-lockfile
```

**Validation**:
- [ ] Pre-state `git status --short` of the Product Owner's checkout recorded in the Activity Log.
- [ ] `HEAD` equals the full SHA.

**Edge cases**:
- If `809caf0f` is missing locally, **stop** and ask the Product Owner (QDR-006). Do not `git fetch` into their checkout without permission.
- If `pnpm install --frozen-lockfile` fails, stop and report; do not drop `--frozen-lockfile`.

### Subtask T014 – Re-author the transient generator

**Purpose**: Recreate the deleted v1 generator from the provenance record, so the inputs are the same Specification.

**Steps**:
1. Read `packages/quadrano/compiler/src/snippet.ts` in the worktree to learn `compileSnippet`'s input type (the Specification snapshot shape) and output (snippet text). Read the compiler's own tests for an example snapshot built from the GA4 Event Catalogue.
2. Write `packages/quadrano/compiler/tests/generate-offline-snippets.test.ts` **in the temporary worktree only**. It builds two snapshots and writes each result's snippet text to a file under `$SCRATCH` (pass the path in by environment variable):
   - **before step 8**: `specId` `abcd2345efgh`, version label `local`; the GA4 Event Catalogue's `add_to_cart` and `purchase` Event Definitions; `ecommerce.transaction_id` tightened to the pattern `^T-[0-9]{6}$`.
   - **after step 8**: the same snapshot, plus `coupon` (a required string) in `purchase`'s `ecommerce` group.
   - Call `compileSnippet({ snapshot, builtAt: '2026-12-01T00:00:00.000Z' })` for each (adapt to the real signature).
3. Do not change any other file in the worktree.

**Validation**:
- [ ] The generator's inputs match the provenance record line by line.

**Edge cases**:
- Attribute order and optional flags must match the old fixture exactly, or T016's byte-identical check fails. If it fails, compare the two tables to find the difference and fix the snapshot, not the check.

### Subtask T015 – Run, copy, remove the worktree

**Steps**:
```bash
cd "$SCRATCH/qw-809caf0f"
OUT_DIR="$SCRATCH" pnpm --filter @quadrano/compiler exec vitest run tests/generate-offline-snippets.test.ts
cd - >/dev/null
cp "$SCRATCH/offline-snippet-before-step8.txt" e2e/fixtures/offline-snippet-before-step8.txt
cp "$SCRATCH/offline-snippet-after-step8.txt"  e2e/fixtures/offline-snippet-after-step8.txt
git -C "$QW" worktree remove --force "$SCRATCH/qw-809caf0f"
git -C "$QW" worktree prune
git -C "$QW" worktree list                        # the temporary worktree is gone
git -C "$QW" status --short                       # identical to the pre-state from T013
```

Keep the generator's source text in the Activity Log (in a fenced block) so a reviewer can see exactly what ran. It is never committed to either repo.

**Validation**:
- [ ] Line endings: the old fixtures' line-ending style is kept (check `git diff --stat`; a whole-file CRLF/LF flip would show every line changed). If the copy changed line endings, normalise to match the old files.
- [ ] Post-state of the Product Owner's checkout equals the pre-state.

### Subtask T016 – Prove the Specification did not change

**Purpose**: Show that only the runtime changed, so every message line in the e2e checks stays valid (FR-013 depends on this).

**Steps**:
1. v2 present, v1 absent:
   ```bash
   for f in before after; do
     printf '%s v2: ' $f; grep -c 'Console format v2' e2e/fixtures/offline-snippet-$f-step8.txt   # ≥ 1
     printf '%s v1: ' $f; grep -c 'Console format v1' e2e/fixtures/offline-snippet-$f-step8.txt   # 0
   done
   ```
   (In the file the `·` is JSON-escaped as `\\xb7`; matching on `Console format v2` alone is enough here.)
2. Rule table byte-identical, old (`d007de3`) against new. Write a small Node script **in your scratch folder** (not the repo):
   ```js
   // usage: node table.mjs <file>  → prints the serialised rule table
   import { readFileSync } from 'node:fs';
   const s = readFileSync(process.argv[2], 'utf8');
   const start = s.lastIndexOf('})([1,') + 3;
   const end = s.lastIndexOf(',\\"abcd2345efgh\\",\\"local\\")');
   if (start < 3 || end < start) throw new Error('rule table not found');
   process.stdout.write(s.slice(start, end));
   ```
   ```bash
   for f in before after; do
     git show d007de3:e2e/fixtures/offline-snippet-$f-step8.txt > "$SCRATCH/old-$f.txt"
     node "$SCRATCH/table.mjs" "$SCRATCH/old-$f.txt" > "$SCRATCH/old-$f.table"
     node "$SCRATCH/table.mjs" e2e/fixtures/offline-snippet-$f-step8.txt > "$SCRATCH/new-$f.table"
     cmp "$SCRATCH/old-$f.table" "$SCRATCH/new-$f.table" && echo "$f table identical"
   done
   ```
   If the v2 runtime changed the call wrapper so the markers differ, adapt the extraction (not the comparison) and say how in the Activity Log.
3. Word diff: `git diff --word-diff -- e2e/fixtures/*.txt` — only the runtime body, `sha256:` hash and `built:` timestamp change.
4. `specIdOf()`:
   ```bash
   node -e "import('./e2e/snippets.ts').then(m=>console.log(m.specIdOf(m.SNIPPET_BEFORE_STEP8), m.specIdOf(m.SNIPPET_AFTER_STEP8)))"
   ```
   Expect `abcd2345efgh abcd2345efgh` (Node 24 runs erasable TypeScript directly).
5. The after-step-8 table differs from the before-step-8 table only by the `coupon` attribute (sanity check that the two snapshots are right).

**Validation**:
- [ ] All five outputs pasted into the Activity Log.

### Subtask T017 – Update the provenance record

**Steps** — in `e2e/fixtures/offline-snippets.source.md`:
1. Keep the title, the two fixture bullets, the Specification paragraph and the "Provenance (QDR-001)" paragraph.
2. Update the list:
   - Generator: unchanged description (transient vitest script inside `@quadrano/compiler`, run in a temporary detached worktree and never committed).
   - Command: `pnpm --filter @quadrano/compiler exec vitest run tests/generate-offline-snippets.test.ts`
   - `quadrano-web` commit: `809caf0fdcdc96954f5f255f7c1bb2b3f3399c35` (Console output format v2, published-artefact contract 1.2)
   - Generated at: 2026-12-01 (UTC)
   - `specId`: unchanged
   - `builtAt`: `2026-12-01T00:00:00.000Z`
3. Add one line: "Verified: each rule table is byte-identical to the format v1 fixtures built at `c15b3af4…` (2026-11-03); only the runtime body, its hash and `builtAt` changed." Do not keep any statement that presents the v1 build as current.
4. Remove the "(WP08)" title suffix only if you reword the title; otherwise leave the title alone.
5. `pnpm gates` (no-secrets and provenance scan the fixtures).
6. Commit (stage the three files by name):
   ```
   test(WP04): regenerate snippet fixtures as Console output format v2

   Rebuilt both offline snippet fixtures with quadrano-web 809caf0f in a
   temporary detached worktree (DM-01M8STRG1YQNNEBCKB9FVTHP53). Same
   Specification: each rule table is byte-identical to the v1 fixture's.

   Agent: <name>
   ```

## Test Strategy

No test files change here. The proof is T016's checks. WP05 and WP06 run the suite against these fixtures.

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Touching the Product Owner's quadrano-web checkout | Only `worktree add/remove/prune` against it; pre/post `status --short` recorded |
| Generator inputs drift from the old Specification | Byte-identical rule table check; fix the snapshot, never the check |
| Generator committed | It lives only in the temporary worktree, which is removed |
| Line-ending flip makes the diff unreadable | Check `git diff --stat`; normalise to the old style |
| Missing commit or failing install | Stop and escalate (QDR-006); never improvise a different commit |

## Review Guidance

- Re-run T016 steps 1, 2 and 4 yourself (the table script is in the Activity Log).
- Confirm `git -C ../quadrano-web worktree list` shows no leftover worktree.
- Check the provenance record names the full SHA, the date, the command and `builtAt`, and names no prior venture.
- `pnpm gates` green.

## Activity Log

- 2026-12-01T22:24:36Z – system – Prompt created.
