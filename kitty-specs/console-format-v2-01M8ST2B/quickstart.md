# Quickstart: Console output format v2

Run from the repository root of `quadrano-demo-shop` unless a step says otherwise. Node 24.15.0 and pnpm 10.34.7. The commands use bash syntax (Git Bash on Windows).

## 1. Rebuild the fixtures

Decision `DM-01M8STRG1YQNNEBCKB9FVTHP53`: use a temporary detached worktree of quadrano-web, outside both repos. **Never** check out, reset or stash in the Product Owner's `../quadrano-web` checkout.

```bash
SCRATCH="$(mktemp -d)"                       # outside both repositories
git -C ../quadrano-web worktree add --detach "$SCRATCH/qw-809caf0f" 809caf0f
cd "$SCRATCH/qw-809caf0f"
pnpm install --frozen-lockfile
```

Write the throwaway generator at `packages/quadrano/compiler/tests/generate-offline-snippets.test.ts` in that worktree. It calls `compileSnippet({ snapshot, builtAt: '2026-12-01T00:00:00.000Z' })` twice and writes each result's snippet text to a file under `$SCRATCH`:
- **before step 8:** a Specification snapshot with `specId` `abcd2345efgh` holding the GA4 Event Catalogue's `add_to_cart` and `purchase`, with `ecommerce.transaction_id` set to the pattern `^T-[0-9]{6}$`;
- **after step 8:** the same snapshot, with `coupon` (a required string) added to `purchase`'s `ecommerce`.

```bash
pnpm --filter @quadrano/compiler exec vitest run tests/generate-offline-snippets.test.ts
```

Copy the two outputs over `e2e/fixtures/offline-snippet-before-step8.txt` and `…-after-step8.txt` in the demo shop. Then remove the worktree:

```bash
cd - && git -C ../quadrano-web worktree remove --force "$SCRATCH/qw-809caf0f" && git -C ../quadrano-web worktree prune
git -C ../quadrano-web status --short        # still only the Product Owner's own edit
```

**Check that the Specification did not change** ([research R-05](research.md#r-05--building-the-v2-fixtures-dm-01m8strg1yqnnebckb9fvthp53)). Record the result in `offline-snippets.source.md`:

```bash
for f in before after; do
  grep -c ' \\xb7 Console format v2 \\xb7 ' e2e/fixtures/offline-snippet-$f-step8.txt   # ≥ 1
  grep -c 'Console format v1'               e2e/fixtures/offline-snippet-$f-step8.txt   # 0
done
git diff --word-diff=color -- e2e/fixtures/*.txt | less -R   # only the runtime body and builtAt change; the rule table is identical
```

Update `e2e/fixtures/offline-snippets.source.md` with the commit (`809caf0fdcdc96954f5f255f7c1bb2b3f3399c35`), the date (2026-12-01), the command, and `builtAt`. Keep the provenance paragraph.

## 2. Run the gates and the checks

```bash
pnpm gates                                   # lint, build, no-secrets, provenance (NFR-001)
pnpm verify:results                          # lint exception still one file wide
pnpm exec playwright install chromium        # only if browsers are missing
pnpm test:e2e                                # all projects: chromium, container-x10, offline
pnpm test:e2e --project=offline              # offline-mode + results-offline only
```

NFR-002: the run must end with 0 failed and 0 skipped, and the total must be at least the count at the mission's spec commit `d007de3` (same code and tests as `main` at `eb53265`):

```bash
BASE="$(mktemp -d)/shop-d007de3"
git worktree add --detach "$BASE" d007de3
(cd "$BASE" && pnpm install --frozen-lockfile && pnpm exec playwright test --list | tail -1)   # baseline
git worktree remove --force "$BASE"
pnpm exec playwright test --list | tail -1                                                      # must be ≥ baseline
```

## 3. Prove each changed check fails against v1 (FR-009)

Make each break in the work package's worktree, run it, record the output, and revert. **Never commit a break.**

```bash
# a) v1 fixtures → header and banner checks must fail
git show d007de3:e2e/fixtures/offline-snippet-before-step8.txt > e2e/fixtures/offline-snippet-before-step8.txt
git show d007de3:e2e/fixtures/offline-snippet-after-step8.txt  > e2e/fixtures/offline-snippet-after-step8.txt
pnpm test:e2e --project=offline; pnpm test:e2e -g "equal with the view on and off|playground press"
git checkout -- e2e/fixtures/

# b) v1 capture script → the new v1-rejection tests must fail
git show d007de3:site/src/results/console-mirror.ts > site/src/results/console-mirror.ts
pnpm test:e2e -g "v1"
git checkout -- site/src/results/console-mirror.ts

# c) v1-shaped stand-ins → stand-in row tests must fail
#    temporarily rewrite each '%cQuadrano%c · %c?%c %s', '', '', '', '', x  →  '%c?%c %s', '', '', x
pnpm test:e2e e2e/results.spec.ts e2e/layout.spec.ts
git checkout -- e2e/
```

For each break, record the command, the failing test names, and failed/expected in the new dated section of `docs/release-checks.md`.

## 4. Product Owner: Console filter in desktop Chrome (SC-002)

1. In desktop Chrome, open the shop with a current (v2) Quadrano snippet running. Use either the shop's container, or **Let me bring my own GTM container** with a Quadrano Local snippet.
2. Open DevTools → Console, and type `Quadrano` in the filter box.
3. Open **Demo menu** and press all 7 playground buttons.
4. Expected: the banner and 7 push groups are visible, and the page's other output is hidden. The headers match [contracts/console-output.md](contracts/console-output.md).
5. Record the date, browser version, container path and result as a new dated entry in `docs/release-checks.md`.

## 5. Results view by hand (User Story 1)

```bash
pnpm build && pnpm preview
```

Open `http://localhost:4173/?results=on`, with the snippet served as the container or pasted in the offline build. Press `purchase · 3 · Wrong-case key`. The expected row is `Quadrano · ✗ purchase · 1 error, 1 warning`, with its two lines and `Pushed:`.

## 6. Stale v1 text sweep (NFR-005)

```bash
rg -n "Console format v1|format v1|contract v1\.0|\(v1\.0\)" --glob '!node_modules' --glob '!.worktrees'
rg -n "'%c[^Q]?%c %s'|\"%c[^Q]?%c %s\"" e2e site
rg -nP "(?<!· )[✓✗⚠] (add_to_cart|purchase|newsletter_signup)" README.md e2e site .kittify/charter
```

Every remaining hit must be covered by one of these [occurrence_map.yaml](occurrence_map.yaml) entries:
- `do_not_change` history (`docs/spike/**`, the briefing, the three finished missions);
- `manual_review` append-only/one-line entries (`docs/release-checks.md` earlier sections; the two old contracts);
- amendment-log rows in `charter.md` (1.0.1 and the new 2.0.0 row);
- this mission's own artefacts;
- `e2e/results.spec.ts`'s deliberate v1-shaped rejection-test inputs (WP06 T024).
