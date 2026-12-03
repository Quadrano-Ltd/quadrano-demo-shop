# Release checks — Demo Shop (WP07)

Dated evidence for the release, deploy and local-fallback checks. Each section
records what was checked, how, the environment, the result and the evidence.
The Product Owner signs off at the end.

The production GTM container ID is never written here. Where a built page would
have carried it, it is redacted as `GTM-*******`.

---

## T034 — Full gate run on the merged tree; CI first green run

**Checked:** the four gates (lint → build → no-secrets → provenance) pass on the
fully merged WP01–WP06 tree, the scenario-invariant checker passes, the pre-push
hook is installed and runs, and the full-history no-secrets scan is clean.

**How:** run in the WP07 lane worktree (`demo-shop-01M5QW5Y-lane-g`) with Node
24.15.0 and the pinned pnpm 10.34.7 (invoked through `corepack pnpm`; a PATH shim
routes the gate runner's child `pnpm` calls to the pinned version).

**Environment:** Windows 11, Node v24.15.0, pnpm 10.34.7 (pinned by
`packageManager`), clean worktree at commit `e9f82a7`.

**Results:**

| Check | Command | Result |
|---|---|---|
| Dependencies | `corepack pnpm install --frozen-lockfile` | exit 0, 110 packages, "Lockfile is up to date" |
| Gates | `corepack pnpm gates` | `[1/4] lint` … `[4/4] provenance`, `no-secrets: 0 findings`, `provenance: 0 findings`, `gates: all 4 passed` (exit 0) |
| Scenario invariants | `corepack pnpm verify:scenarios` | exit 0; 8/8 `ok` (order and ids, no verdict wording, contract objects, value arithmetic, top-level keys, one difference per broken scenario, transaction ids, hero literal) |
| Pre-push hook | `git config --get core.hooksPath` | `.githooks` |
| Pre-push (simulated) | synthetic stdin `refs/heads/x <HEAD> refs/heads/x 0000000000000000000000000000000000000000` → `node scripts/gates.ts --pre-push` | `gates: all 4 passed` (exit 0) |
| Full-history no-secrets (SC-006) | `node scripts/no-secrets.ts --history` | `no-secrets: 0 findings` (exit 0) |

**Local denylist:** the provenance gate requires a denylist at
`~/.quadrano/provenance-denylist.txt` (or `QUADRANO_DENYLIST_PATH`). None existed
on this machine, so a local stand-in file was created outside the repo with one
placeholder term. The real denylist is the repository secret
`QUADRANO_PROVENANCE_DENYLIST` used by CI; the local stand-in exists only so the gate runs. The gate passed with
`provenance: 0 findings`.

**CI run — not yet available (recorded, not fabricated).** No green `gates`
workflow run exists yet, for these reasons:

1. The mission and lane branches are local only. `origin` has a single branch,
   `main`, at the Spec Kitty scaffold commit — the shop code has never been
   pushed, and the Product Owner has not yet given the go-ahead to push.
2. `.github/workflows/gates.yml` exists in this lane but not on the default
   branch, so GitHub Actions has never executed the `gates` job.
3. The repository secret exists as `QUADRANO_PROVENANCE_DENYLIST`, but the
   workflow read `PROVENANCE_DENYLIST`, so a CI run would have failed closed at
   provenance. Fixed on 2026-10-25: `gates.yml` now reads
   `QUADRANO_PROVENANCE_DENYLIST` (one-line out-of-map edit, logged in WP07).

**Evidence:** local gate output above (exit codes and summaries). CI evidence will
be added after the mission branch is pushed; then `gh run list` will show the
`gates` check green.

---

## T035 — Production deploy and first-deploy verification

**Status: set-up done 2026-10-25; first build and verification pending the
first push. No deploy evidence is claimed yet.**

The earlier note that no Cloudflare credentials existed was wrong: `wrangler`
4.152.0 is installed with an OAuth login on the PO's account (`pages (write)`),
`quadrano.com` is an active zone in the same account, and the Cloudflare Workers
& Pages GitHub app is installed on `Quadrano-Ltd` for all repositories. The
set-up below was done through the Cloudflare and GitHub APIs, not dashboards.

| Step | State |
|---|---|
| Pages project `quadrano-demo-shop`, Git integration with `Quadrano-Ltd/quadrano-demo-shop`, production branch `main`, `pnpm build` → `dist`, previews for all branches | ✅ created 2026-10-25 |
| `VITE_GTM_CONTAINER_ID` for Production and Preview (plain text; the ID is public in served HTML) | ✅ set 2026-10-25 |
| Custom domain `demo.quadrano.com` | ⏳ needs PO approval to run the Pages domains API call |
| `QUADRANO_PROVENANCE_DENYLIST` repository secret | ✅ already present (2026-10-16) |
| `main` branch protection requiring check `gates` | see WP07 activity log |
| Shop code reaches `main` by PR with green gates | ⏳ after the first push |

**What will be verified after the first deploy** (recorded here when it happens):
build log shows Node 24 and pnpm 10, no blocked-postinstall error for esbuild, no
missing-ID warning; all five paths serve with the inline data layer script first
and the GTM snippet (redacted as `GTM-*******`); GTM Preview shows `add_to_cart`
and `purchase`.

---

## T036 — Local fallback with no network

**Checked:** a local production build serves every page and scenario with no
network, the shop pushes to `window.dataLayer`, and nothing errors when GTM is
unreachable.

**How:** `pnpm build && pnpm preview` (Vite preview at `http://localhost:4173`),
then a headless-Chrome walk with request interception that **aborted every request
to a non-local origin** — simulating "no network" for anything except the local
build itself.

**Environment:** Windows 11, Node v24.15.0, pnpm 10.34.7, Google Chrome
155.0.8059.85 (headless), `vite preview` on `localhost:4173`.

**Results:**

| Check | Result |
|---|---|
| All pages serve | `/`, `/product/?id=SKU-1001&scenario=correct`, `/basket/`, `/checkout/?scenario=correct`, `/thank-you/` (+ scenario variants) → HTTP 200 |
| Data layer first | `dist/index.html` starts `<head>` with `<script>window.dataLayer = window.dataLayer \|\| [];</script>` before any module script; no GTM snippet (no ID set) |
| External origins in build | 0 — no `https?://` URL anywhere in `dist/*.html` or the built assets |
| `add_to_cart` push | clicked **Add to basket** on `/product/?id=SKU-1001` → `{ ecommerce: null }` then `add_to_cart` with currency GBP, value 12.99, one item (`item_id: "SKU-1001"`, `item_name: "Stoneware Mug"`, price 12.99, quantity 1) — exact match |
| `purchase` push, all six scenarios | correct, missing-value, value-as-text, wrong-case-key, lowercase-currency, bad-transaction-id — each pushed exactly once with the expected shape (one difference each, per the contract) |
| Single push per action | each action produced exactly one event push; thank-you reload produced **no** second `purchase` |
| No errors with GTM absent | 0 Console messages and 0 page errors across all pages and the whole flow |

**Evidence:** 33/33 automated browser checks passed (page loads, no-console,
add_to_cart shape, all six purchase shapes, single-push, reload no double-push,
scenario switch no-push). Network interception reported **zero** attempted
requests to non-local origins.

**Runbook note (as required):** GTM and Quadrano only load if their origins are
reachable, so on-stage verdicts need network (or a locally served GTM).

---

## T037 — NFR sweep

### NFR-001 — page speed (LCP ≤ 2 s)

**How:** Lighthouse 12.8.2, mode Navigation, device Mobile, default simulated
throttling (Slow 4G), run against `pnpm preview` (production is not up yet — noted).

| Page | LCP | Performance score | JS transferred | CSS transferred |
|---|---|---|---|---|
| Listing `/` | 950 ms | 100 | 7.3 kB | 1.8 kB |
| Product `/product/?id=SKU-1001` | 951 ms | 100 | 6.9 kB | 1.8 kB |
| Basket `/basket/` | 942 ms | 100 | 5.4 kB | 1.8 kB |
| Checkout `/checkout/` | 1024 ms | 100 | 6.4 kB | 1.8 kB |
| Thank-you `/thank-you/` | 943 ms | 100 | 6.9 kB | 1.8 kB |

All five pages are under the 2 s target.

### NFR-004 — no extra network origins

**How:** DevTools-equivalent request interception over a full talk-script run
(product → add to basket → checkout → place order → thank-you → order again → all
six scenarios), with every non-local request aborted and logged.

**Result:** 0 requests to any origin other than the site's own
(`localhost:4173`). The local build has no GTM ID, so nothing loads from
`www.googletagmanager.com` either. Static review confirms no `https?://` URL in
the built pages or assets, and the lint rule set forbids `fetch`,
`XMLHttpRequest`, `navigator.sendBeacon` and `WebSocket` in shop code.

### NFR-005 — keyboard operable, visible focus ring

**How:** tabbed through each page with Chrome; inspected focus and computed focus
outline; operated the scenario control with the keyboard.

**Result:**

| Control | Result |
|---|---|
| Header wordmark, nav links (Shop / Basket / Checkout) | reachable by Tab; visible focus ring (`outline: solid 3px`) |
| Scenario `<select>` | reachable and operable; ArrowDown changed scenario from `correct` to `missing-value` and updated the URL to `/?scenario=missing-value` |
| Add to basket / Place order / Order again / Continue shopping | reachable by Tab; visible focus ring |
| Listing page total focusable controls | 13 |

### FR-017 — no shop Console output

**How:** full flow with GTM **not** loaded (no ID), Chrome DevTools Console
equivalent ("Verbose") captured via the automation's console listener.

**Result:** 0 Console messages and 0 page errors originate from shop code across
all pages and the whole flow. Page text contains no verdict wording (no ✓ ✗ ⚠ ✅ ❌
and no pass/fail wording) — the shop renders only product/basket/order text. This
is also enforced by construction: `no-console: error` and a verdict-wording lint
rule apply to everything under `site/`.

---

## byo-gtm-container-01M64PAZ — gates and checks (WP11)

Dated evidence for the Phase 5 release checks (T047, T048, T051). The
Product-Owner-dependent steps — Lighthouse on the Pages preview, spike run 2
and the production rehearsal — are recorded here as **not yet run** with the
exact remaining steps, so nothing is claimed before it happens.

### T047 — gates and checks on the merged tree

**Checked:** all four gates, the full-history no-secrets scan, the container
invariants, the scenario invariants and the e2e suite on the merged WP01–WP10
tree.

**How:** run in the WP11 lane worktree (`byo-gtm-container-01M64PAZ-lane-j`).
The pinned pnpm 10.34.7 is on PATH, so the gates were run with `pnpm` directly.
(`corepack pnpm` is not usable here: corepack's shim resolves the gate runner's
child `pnpm` calls to pnpm 12.11.2 and fails with `ERR_PNPM_BAD_PM_VERSION`.
Running `pnpm` directly uses the pinned version, which is what the PATH shim is
for.)

**Environment:** Microsoft Windows 11 Pro, Node v24.15.0, pnpm 10.34.7 (pinned
by `packageManager`), clean worktree at commit `87d1c61`.

**Results:**

| Check | Command | Result |
|---|---|---|
| Dependencies | `pnpm install --frozen-lockfile` | exit 0, 115 packages, "Lockfile is up to date" |
| Gates | `pnpm gates` | `[1/4] lint` … `[4/4] provenance`, `no-secrets: 0 findings`, `provenance: 0 findings`, `gates: all 4 passed` (exit 0) |
| Container invariants | `pnpm verify:container` | exit 0; 10/10 `ok` (constants, well-formed IDs accepted, malformed IDs refused ≥10, parse valid/boundary/tampered, serialise round-trip, choose matrix, scanner flags a real-looking ID, scanner accepts the placeholder, rules file self-contained) |
| Scenario invariants | `pnpm verify:scenarios` | exit 0; 8/8 `ok` (order and ids, no verdict wording, correct objects match contract, value arithmetic, top-level keys, one difference per broken scenario, transaction ids, hero literal) |
| E2E | `pnpm test:e2e` | exit 0; 192 passed (42.4 s) on 7 workers, including the ×10 `container` project (`--repeat-each=10`) |

**Full-history no-secrets (SC-006):** `node scripts/no-secrets.ts --history`
reported **37 findings (exit 1)**, not 0. Every one is a historical false
positive, and none is in the current tree:

- 28 × `cloudflare-token-like` — the auto-generated coordination log
  `kitty-specs/byo-gtm-container-01M64PAZ/status.events.jsonl` (committed by
  spec-kitty, not by any work package) records `lane_head` git SHAs, which are
  40 hex characters. The scanner flags any 40-character token-shaped string on
  a line that also mentions `token`/`key`/`secret`, and those lines say
  "no-secrets 0 findings" in the review reason. The matches are commit SHAs,
  not Cloudflare tokens.
- 9 × `gtm-container-id` — three earlier `spec.md` revisions used a four-X
  placeholder shorter than the allowlisted seven-X form, which is outside the
  scanner's allowlist (`GTM-XXXXXXX`). The current `spec.md` uses the
  allowlisted `GTM-XXXXXXX`.

The working-tree scan inside `pnpm gates` is `no-secrets: 0 findings`, and no
secret is present in the current tree. The `--history` findings are pre-existing
historical false positives in files outside this WP's ownership (the coordination
event log and the planning spec), so they are recorded here, not fixed. If CI's
`--ci` full-history scan must also read 0, those two sources need a scanner
allowlist decision; that is a Product Owner / mission decision, not a WP11 code
change.

**Update 2026-10-30 (after the mission review):** the Product Owner approved
Charter 1.1.1. The scanner now treats any all-X container ID as a placeholder
and skips commit SHAs recorded as Spec Kitty `"lane_head"` values. It skips no
file by path: the post-merge status-file exemption was reverted. Re-run on
commit `dcd0072`: `node scripts/no-secrets.ts --history` gives
`no-secrets: 0 findings` (exit 0), and `pnpm gates --ci` gives
`gates: all 4 passed` (exit 0).

**CI run — not yet available (recorded, not fabricated).** `gh run list --branch
feat/byo-gtm-container --limit 1` returns nothing because `feat/byo-gtm-container`
and the mission branch are still local only; `origin` has `main`, `feat/demo-shop`,
`release/demo-shop` and two `chore/…` branches, and the Product Owner has not yet
approved the first push. The only existing `gates` workflow runs are on `main`
(PR #5) and are green.

**Update 2026-10-30:** the Product Owner pushed `feat/byo-gtm-container` at
`5c9b429` and draft PR #7 was opened into `main`. The `gates` workflow passed on
the push (run 41112813642) and on the PR (run 41113006644). Cloudflare Pages
built the preview with Node 24.15.0 and pnpm 10.34.7, with no missing-ID
warning.

### T048 — Lighthouse LCP on the Pages preview (NFR-004)

**Result: pass (2026-10-30).** Every page's LCP is at most 2.0 s on the Pages
preview, and is in line with the pre-mission baseline.

**How:** Lighthouse 12.8.2 CLI, headless Chrome 156, mode Navigation, device
Mobile, Performance only, default simulated throttling (Slow 4G). Each run used
a fresh profile with no extensions and no saved ID, and the Demo menu closed.

- **Preview:** branch alias `feat-byo-gtm-container.quadrano-demo-shop.pages.dev`,
  deployment `1f59b529`, commit `5c9b429`. It loads the shop's own container.
- **Baseline:** preview `e72b0bd5`, commit `a3c4f96`, from before this mission,
  loading the same container.

Where a page was run more than once, the values are listed in run order.

| Page | Preview LCP (score) | Baseline LCP (score) |
|---|---|---|
| `/` | 861, 1311, 882 ms (100, 100, 100) | 2751, 892 ms (96, 99) |
| `/product/?id=SKU-1001` | 846 ms (100) | 1354 ms (100) |
| `/basket/` | 1389 ms (100) | 1344 ms (100) |
| `/checkout/` | 855 ms (100) | 1342 ms (100) |
| `/thank-you/` | 1397, 878 ms (100, 100) | 1345 ms (100) |

**Other metrics:**
- CLS is 0.000 on every run.
- TBT is between 41 and 139 ms.
- The LCP element is shop text: the wordmark, the product blurb or the footer
  line.
- Load delay and load time are 0 ms on every run. LCP is made up of server
  response time (about 450–690 ms) plus render delay.
- The shop's container (`gtm.js`, 162 kB transferred) loads on every page in
  both builds, and does not delay LCP.
- Run-to-run spread is about 0.85–1.4 s. The one baseline value of 2751 ms is
  an outlier that did not repeat.

**Product Owner's DevTools run:** the Product Owner ran Lighthouse from Chrome
DevTools in their everyday browser. It gave an LCP of 2.5 s on `/`, product,
basket and thank-you, 0.9 s on checkout, and a thank-you score of 86. The four
identical values and the low thank-you score point to the browser
environment, most likely extensions such as Tag Assistant, rather than the
site. The Product Owner accepted the clean-Chrome CLI runs above as the NFR-004
evidence.

### T051 — Production rehearsal check (NFR-006, SC-007)

**Result: pass.** SC-007 passed on 2026-11-02, and NFR-006 passed on both
paths: 10 out of 10 for each of the 7 pushes.

**Path 1 (the shop's container), 2026-10-30.**
- **Who and how:** Claude ran a Playwright 1.64.0 script against
  `https://demo.quadrano.com/`, using Playwright's bundled headless Chromium.
- **Runs:** 10 runs, each on a fresh page with no saved ID. Each run opened
  **Demo menu** and pressed the 7 playground buttons in order.
- **Container:** the shop's own container, published with
  Specification `cn27e6ffpqls`.
- **Result:** for every button, all 10 runs gave the same Console output, and
  it matched `contracts/datalayer-pushes.md`.

**Path 2 (bring your own container), 2026-11-02.**
- **Who and how:** the Product Owner, in desktop Chrome.
- **Container:** a new, empty Web container (not the shop's), with one
  Custom HTML tag holding a Quadrano Local snippet. The tag was triggered on
  Initialization – All Pages. The container was entered through **Let me bring
  my own GTM container** and run in GTM Preview, never published.
- **Specification:** a local Demo Shop Specification (`phxnw3hcaewi`): the
  catalogue's `add_to_cart` and `purchase` (GA4), with
  `ecommerce.transaction_id` set to match `^T-[0-9]{6}$`.
- **Saved log:** the Console log was saved outside the repo. It starts with the
  banner line
  `Quadrano · Specification phxnw3hcaewi · Version local · Console format v1 · watching dataLayer`.

**SC-007:** the first press of each button was expanded in the saved log. All 7
Console groups match the expected header and message lines:

| Button | Console group |
|---|---|
| `add_to_cart` | `✓ add_to_cart` |
| `purchase · Correct` | `✓ purchase` |
| `purchase · 1 · Missing value` | `✗ purchase · 1 error`: `ecommerce.value is required, but is missing.` |
| `purchase · 2 · Value as text` | `✗ purchase · 1 error`: `ecommerce.value should be a number, but got "12.99".` |
| `purchase · 3 · Wrong-case key` | `✗ purchase · 1 error, 1 warning`: `ecommerce.transaction_id is required, but is missing.` and `ecommerce.transaction_ID isn't in the Event Definition. Did you mean transaction_id?` |
| `purchase · 4 · Lower-case currency` | `✗ purchase · 1 error`: `ecommerce.currency should be one of "GBP", "EUR", "USD", but got "gbp".` |
| `purchase · Spare · Bad transaction ID` | `✗ purchase · 1 error`: `ecommerce.transaction_id should match the pattern ^T-[0-9]{6}$, but got "12345".` |

**NFR-006 tally:**

| Button | Path 1 | Path 2 |
|---|---|---|
| `add_to_cart` | 10/10 | 10/10 |
| `purchase · Correct` | 10/10 | 10/10 |
| `purchase · 1 · Missing value` | 10/10 | 10/10 |
| `purchase · 2 · Value as text` | 10/10 | 10/10 |
| `purchase · 3 · Wrong-case key` | 10/10 | 10/10 |
| `purchase · 4 · Lower-case currency` | 10/10 | 10/10 |
| `purchase · Spare · Bad transaction ID` | 10/10 | 10/10 |

**What the path 2 count rests on.**
- The Product Owner pressed each button 10 times, in button order.
- In the saved log, those 70 groups are collapsed, so the file shows only their
  headers. The headers come in the expected order and number:
  - 10 `✓ add_to_cart`;
  - 10 `✓ purchase`;
  - 20 `✗ purchase · 1 error` (buttons 1 and 2);
  - 10 `✗ purchase · 1 error, 1 warning` (button 3);
  - 20 `✗ purchase · 1 error` (button 4 and Spare).
- There are no other verdict lines.
- Buttons 1 and 2 have the same header, and so do button 4 and Spare. Only
  their message lines tell them apart, and those were seen only for the first
  press of each button, when the groups were expanded.
- So for those four buttons, the 10/10 rests on the header count together
  with the Product Owner watching the run ("All results appear to be as
  expected").

**Reset:** the run instructions ended with **Reset to the shop's container**
and left the container unpublished. Neither step is shown in the saved log.

**Awaiting Product Owner sign-off.**

| Check | Status | PO initials |
|---|---|---|
| T047 — gates and checks on the merged tree | ✅ local green (full-history scan caveat above) | |
| T048 — Lighthouse LCP on the Pages preview | ✅ pass 2026-10-30; every LCP ≤ 1.4 s (clean-Chrome CLI runs) | |
| T051 — production rehearsal (NFR-006, SC-007) | ✅ pass; path 1 2026-10-30 and path 2 2026-11-02, each 7 × 10/10; SC-007 ✓ and ✗ seen via path 2 | |

---

## on-page-results-mirror-01M78JHF — gates, device check and page speed (WP08)

Dated evidence for the Phase 5 release checks of the on-page Results mirror
(WP08). This section records the gate and verification runs on the merged
WP01–WP07 tree (SC-008), the Lighthouse page-speed check with the view off
(NFR-004), the real-device check that FR-017 and SC-006 need, and the C-004
merge-timing decision that follows. The real-device check and the
Pages-preview Lighthouse run were added on 2026-11-13, after the branch was
pushed and pull request #11 opened; nothing was claimed before it happened.

### T045 — gates and checks on the merged tree

**Checked:** all four gates, the full-history no-secrets scan, the results,
container and scenario invariants, the offline check and the e2e suite on the
merged WP01–WP07 tree, plus the SC-008 pair: lint still fails a fixture that
uses the Console outside the mirror.

**How:** run in the WP08 lane worktree
(`on-page-results-mirror-01M78JHF-lane-h`). The pinned pnpm 10.34.7 is on PATH,
so the gates were run with `pnpm` directly.

**Environment:** Windows 11 (NT 10.0.26300), Node v24.15.0, pnpm 10.34.7
(pinned by `packageManager`), clean worktree at commit `b8329ed`.

**Results:**

| Check | Command | Result |
|---|---|---|
| Dependencies | `pnpm install --frozen-lockfile` | exit 0, 115 packages ("resolved 115, reused 115, downloaded 0"); no new dependency (C-005) |
| Gates | `pnpm gates` | `[1/4] lint` … `[4/4] provenance`, `no-secrets: 0 findings`, `provenance: 0 findings`, `gates: all 4 passed` (exit 0) |
| Results lint proof | `pnpm verify:results` | exit 0; 13/13 `ok`, including `the setting key is the same in both files` |
| Container invariants | `pnpm verify:container` | exit 0; 12/12 `ok` |
| Scenario invariants | `pnpm verify:scenarios` | exit 0; 8/8 `ok` |
| Offline check | `pnpm build && pnpm verify:offline` | both exit 0; `verify:offline: dist/ holds no offline-mode marker or storage key` |
| E2E | `pnpm test:e2e` | exit 0; 282 passed (1.4 m), of which 12 in the `offline` project |
| Full-history no-secrets | `node scripts/no-secrets.ts --history` | `no-secrets: 0 findings` (exit 0) |

**The failing fixture (SC-008's pair).** To prove the gate itself, not only the
verify script, still fails Console use outside the capture file, one line was
added to `site/src/menu/playground.ts` and lint was re-run:

```
site/src/menu/playground.ts
  66:3  error  Unexpected console statement  no-console
✖ 1 problem (1 error, 0 warnings)
```

The probe was reverted and `git status --short` is clean.

**CI run (2026-11-13).** The branch was pushed and pull request #11 opened on
2026-11-13 with the Product Owner's approval. Both `gates` workflow runs on
commit `116644d` passed (runs 43425264544 and 43425304336), and the Cloudflare
Pages check passed. The pre-push hook also ran the four gates locally before the
push: `gates: all 4 passed`.

### T046 — Lighthouse with the view off (NFR-004)

**Result: pass locally (2026-11-13); on the Pages preview (2026-11-13) `/` and
`/product/` pass, and `/basket/`, `/checkout/` and `/thank-you/` pass in 9 of 12
runs.** The slow runs are not caused by this mission: production, which doesn't
have it, shows the same pattern. See "Pages-preview run" below.

**How:** Lighthouse 12.8.2 CLI, headless Chrome (system Chrome), mode
Navigation, device Mobile, Performance only, default simulated throttling
(Slow 4G). Each run used a fresh profile with no extensions and no stored ID,
the Demo menu closed, and **no `results` parameter and no stored setting**.

- **Target:** `pnpm preview` locally at `http://127.0.0.1:4175/` (production
  `dist/`, built with `pnpm build`). The local build sets no
  `VITE_GTM_CONTAINER_ID`, so **no container loads** on any page; the numbers
  are the shop-only baseline and are lighter than the Pages preview, where
  `gtm.js` loads. The Pages-preview run is recorded under "Pages-preview run"
  below.

| Page | LCP (score) |
|---|---|
| `/` | 1097, 1099, 1096 ms (100, 100, 100) |
| `/product/?id=SKU-1001` | 1096 ms (100) |
| `/basket/` | 1093 ms (100) |
| `/checkout/` | 1098 ms (100) |
| `/thank-you/` | 1100 ms (100) |

**Result against the 2.0 s limit:** pass — every LCP is at most 1.1 s. The
previous mission's Pages-preview table in this file had every LCP at most
1.4 s; the local numbers here are in the same band and lower only because no
container loads locally.

#### Pages-preview run (2026-11-13)

**Target:** `https://feat-on-page-results-mirror.quadrano-demo-shop.pages.dev`,
deployment `bd469a4d`, commit `116644d`. The shop's container loads here (one
`gtm.js` request per page). Same Lighthouse 12.8.2 settings as above, view off.

| Page | LCP, first pass | LCP, three more runs |
|---|---|---|
| `/` | 1360, 1337, 993 ms | — |
| `/product/?id=SKU-1001` | 1043 ms | — |
| `/basket/` | **2799 ms** | 1289, 1366, 1412 ms |
| `/checkout/` | **2877 ms** | 1323, 1406, 1506 ms |
| `/thank-you/` | **2662 ms** | 1403, 1308, 1401 ms |

**Comparison with production** (`https://demo.quadrano.com`, built from `main`,
without this mission), three runs per page on the same day:

| Page | LCP |
|---|---|
| `/basket/` | **2811**, 1404, **3675** ms |
| `/checkout/` | 1409, **3658**, 1390 ms |
| `/thank-you/` | **3709**, 921, 1456 ms |

**Reading:** on these three pages LCP falls into two bands, about 1.3 to 1.5 s
or about 2.7 to 3.7 s, while First Contentful Paint stays under 1.6 s. Production
shows the slow band in 4 of 9 runs without this mission, so the mission is not
the cause. The 2.0 s limit (NFR-004 here, demo-shop NFR-001) is missed
intermittently on these pages on `main` today. The cause is not yet found;
this is an open item for the Product Owner, separate from this mission.

**For information only (not a requirement):** one run of `/?results=on` gave
LCP 1099 ms (score 100). The view being on is not covered by NFR-004.

**Document transferred size for `/` (view off):** 8.7 kB raw (≈ 3.4 kB gzipped,
per the build output). The earlier missions' sections recorded JS/CSS
transferred but not the document size, so no "before" document figure is
available in this file. The capture script adds about 1 KB inline and no
request.

### T047/T048 — Real-device check (FR-017, SC-006)

**Run by the Product Owner on 2026-11-13: pass on both phones**, against the
Pages preview of pull request #11. The results are in the record table below.

**Address to open.** FR-017 allows production or a preview; before the talk
only the preview is possible without merging, and C-004 needs the record before
the merge, so the preview is the one to use:

- Preview: `https://feat-on-page-results-mirror.quadrano-demo-shop.pages.dev/?results=on`
  (confirmed: deployment `bd469a4d`, commit `116644d`)
- Or production, after merge: `https://demo.quadrano.com/?results=on`

**Getting it onto a phone:** point any QR generator at the address and scan it,
or type the address. No QR image is committed; this WP owns one file.

**Steps** (from `quickstart.md`):

1. Open the address on the phone (scan or type).
2. Tap **Demo menu**.
3. Tap a playground button, for example `purchase · 1 · Missing value`.
4. Confirm a row appears at the top of **Results**.
5. Tap the row. Read the problem lines and the pushed object.
6. Tap `add_to_cart` and confirm a second row appears above the first.
7. Scroll sideways: the page should not move.

SC-006's measure is step 2 plus step 3: a result within 2 interactions of
opening the link.

**Record table:**

| Device | OS version | Browser | Date | Address used | Result within 2 interactions? | Row text readable, no sideways scroll? | Notes |
|---|---|---|---|---|---|---|---|
| iPhone 16 | iOS 26.2.1 | Safari | 2026-11-13 | Pages preview, `?results=on` | Yes | Yes | Reported by the Product Owner: all steps pass |
| Motorola Razr Ultra 50 | Android 16 | Firefox 160 | 2026-11-13 | Pages preview, `?results=on` | Yes | Yes | Reported by the Product Owner: all steps pass. Firefox, not Chrome; FR-017 names the phone, not the browser |

**If "Quadrano hasn't loaded in this browser" shows:** note it in the table
with any content blocker in use, then try once with the blocker off. That
message appearing when GTM is blocked is the view working as specified
(FR-010), but the check needs one run where Quadrano loads.

### C-004 — may this reach main before the talk?

**Yes, once the Product Owner signs off below.** FR-017 was recorded on
2026-11-13, so C-004's condition is met. The Product Owner alone merges to
`main`.

**Sign-off for this section:**

| Check | Status | PO initials |
|---|---|---|
| T045 — gates and checks on the merged tree | ✅ local green (all four gates, verifies, e2e 282 passed, full-history no-secrets 0 findings); CI `gates` green on pull request #11 | |
| T046 — Lighthouse LCP with the view off (NFR-004) | ⚠ pass locally; on the Pages preview `/` and `/product/` pass, the other three pages pass in 9 of 12 runs; the same slow runs occur on production without this mission (open item) | |
| T048 — real-device check, iPhone and Android (FR-017, SC-006) | ✅ pass on iPhone 16 (Safari) and Motorola Razr Ultra 50 (Firefox), 2026-11-13 | |
| C-004 — merge before the talk | ✅ condition met — FR-017 recorded 2026-11-13; awaiting Product Owner sign-off and merge | |

#### Text for the pull request description

```markdown
## C-004 — merge timing

FR-017 was recorded on 2026-11-13 (iPhone 16 and Motorola Razr Ultra 50, against the Pages preview), so C-004's condition is met. The Product Owner alone merges to `main`.

Evidence: docs/release-checks.md, section "on-page-results-mirror-01M78JHF — gates, device check and page speed (WP08)".
```

---

## Sign-off

| Check | Status | PO initials |
|---|---|---|
| T034 — gates green on merged tree (CI pending push) | ✅ local green; CI recorded as pending | |
| T035 — production deploy verified | ⏳ set-up done; awaiting first push and domain | |
| T036 — offline local fallback | ✅ verified | |
| T037 — NFR-001 / NFR-004 / NFR-005 / FR-017 | ✅ verified | |


---

## console-format-v2-01M8ST2B — Console output format v2 (WP08)

Checked on 2026-12-03 against `8b35c9b` (all of WP01–WP07). Quadrano runtime:
quadrano-web `809caf0f`, published-artefact contract 1.2. This section records
only what a run can give: the gates, the verifies, the full e2e suite and its
count against the mission's spec commit `d007de3`, the three FR-009 prove-fail
breaks, and the NFR-005 stale-text sweep. SC-002 is left pending for the
Product Owner.

Environment: Windows 11 (NT 10.0.26300), Node v24.15.0, pnpm 10.34.7
(pinned by `packageManager`), clean worktree at `8b35c9b`.

### Gates, verifies and e2e (NFR-001, NFR-002, NFR-003)

| Check | Command | Result |
|---|---|---|
| Dependencies | `pnpm install --frozen-lockfile` | exit 0; 115 packages, no new dependency |
| Gates | `pnpm gates` | `[1/4] lint` … `[4/4] provenance`; `no-secrets: 0 findings`, `provenance: 0 findings`, `gates: all 4 passed` (exit 0) |
| Gate scripts unchanged | `git diff d007de3 --stat -- scripts/ package.json` | empty (NFR-001) |
| Scenario invariants | `pnpm verify:scenarios` | 8/8 `ok` |
| Container invariants | `pnpm verify:container` | 12/12 `ok` |
| Offline check | `pnpm verify:offline` | `verify:offline: dist/ holds no offline-mode marker or storage key` |
| Results lint proof | `pnpm verify:results` | 13/13 `ok` |
| E2E | `pnpm test:e2e` | exit 0; **287 passed, 0 failed, 0 skipped** (1.2 m) |
| NFR-002 count | `pnpm exec playwright test --list` | lane-g `287 tests in 12 files` ≥ baseline `d007de3` `283 tests in 12 files` |

The NFR-003 test — `e2e/results.spec.ts` "the Console records for the 7
presses are equal with the view on and off" — passed as part of the 287.

C-002 scope: `git diff d007de3` touches nothing in `quadrano-gtm-template` or
`quadrano-web`, no data layer push, scenario or Event Definition, no
`site/src/container/**`, and not the FR-017 lint rule or its exception (the
only pre-mission contract edits are the two one-line "Superseded by …"
additions of FR-011).

### FR-009 — each changed check fails against v1 (SC-004)

Each break was made in this worktree, run, recorded, then reverted; `git status
--short` was clean before the next break and after the last. No break is
committed.

| Break | Command | Failed / expected |
|---|---|---|
| a · v1 fixtures | `git restore --source=d007de3 --worktree -- e2e/fixtures/offline-snippet-{before,after}-step8.txt`, then `pnpm test:e2e --project=offline` **and** `pnpm exec playwright test e2e/results.spec.ts e2e/layout.spec.ts --project=chromium` | **26 / 26** (6 offline + 20 chromium) |
| b · v1 capture script | `git restore --source=d007de3 --worktree -- site/src/results/console-mirror.ts`, then `pnpm exec playwright test e2e/results.spec.ts e2e/layout.spec.ts e2e/results-offline.spec.ts --project=chromium --project=offline` | **30 / 30** |
| c · v1-shaped stand-ins | rewrite the 6 `'%cQuadrano%c · %c?%c %s', '', '', '', '',` stand-ins (5 in `results.spec.ts`, 1 in `layout.spec.ts`) to the 4-argument `'%c?%c %s', '', '',` shape, then `pnpm exec playwright test e2e/results.spec.ts e2e/layout.spec.ts --project=chromium` | **6 / 6** |
| d · control | `pnpm test:e2e` (merged tree, unbroken) | **0 failed** (287 passed) |

**Break a — failing tests (v1 fixtures):**

- `offline-mode.spec.ts` — "before-step-8 snippet: each button logs its contract line"; "after-step-8 snippet: purchase · Correct logs the coupon line only" (header shows `✓ add_to_cart` / `✗ purchase · 1 error` instead of `Quadrano · ✓ …` / `Quadrano · ✗ …`).
- `results-offline.spec.ts` — "the banner is seen from the head before the offline boot step"; "each playground press adds one row equal to its Console group"; "the link turns the view on in the offline build"; "the view stays on after moving pages by the header link".
- `results.spec.ts` — "the Console records for the 7 presses are equal with the view on and off" (waits for a `Console format v2` banner that never arrives), and the served-snippet row tests: "each playground press adds one row equal to its Console group"; "rows stay in reverse order of pressing and keep their own expanded state"; "a push with no problems has no lines and a pushed block"; "a visitor's own container: one press adds one row equal to its Console group"; "the two empty states are told apart by the banner"; "the banner swaps the empty state without a reload"; "another script's Console output stays out of Results"; "a group that imitates the v2 text but not the call shape adds no row"; "a foreign group nested inside a result is dropped"; "an event with no Event Definition shows as a plain row"; "markup-like text in a pushed value is shown as text"; "the banner is not a row".
- `layout.spec.ts` — "no horizontal overflow / with the Results view on and 5 results" (also `/product/`, `/basket/`, `/checkout/`, `/thank-you/`); "menu panel itself does not scroll sideways with the Results view on"; "last Results row is reachable at 360px with 5 results".

**Break b — failing tests (v1 capture script):**

- The new v1-rejection tests: "a v1-shaped group adds no row; the next v2 group does" (the v1 group becomes a row); "a v1-shaped banner is not "loaded" and adds no row; a v2 banner is" (the v1 banner sets `bannerSeen`).
- The converted stand-in tests (the v1 script rejects 6-argument groups): "a foreign group nested inside a result is dropped"; "at most 50 rows are kept, newest first"; "an entry written before the menu mounts is shown after it mounts"; `layout.spec.ts` "very long text wraps and neither page nor panel overflows".
- The shape test "an event name holding %c and "Quadrano · " is shown verbatim".
- Banner-dependent tests (the v1 script waits for `Console format v1`, so `bannerSeen` never turns true against the v2 fixtures): the remaining `results.spec.ts` served-snippet tests listed under break a plus "the banner is not a row"; the `layout.spec.ts` 5-results and reachability tests; and `results-offline.spec.ts` — "the banner is seen from the head before the offline boot step"; "each playground press adds one row equal to its Console group"; "the link turns the view on in the offline build"; "the view stays on after moving pages by the header link".

**Break c — failing tests (v1-shaped stand-ins):**

- `layout.spec.ts` — "very long text wraps and neither page nor panel overflows".
- `results.spec.ts` — "a v1-shaped group adds no row; the next v2 group does" (its v2 control row disappears); "an event name holding %c and "Quadrano · " is shown verbatim"; "a foreign group nested inside a result is dropped"; "at most 50 rows are kept, newest first"; "an entry written before the menu mounts is shown after it mounts".

**Coverage.** Every assertion changed or added in WP05 and WP06 (`git diff
d007de3 -- e2e/*.spec.ts`) failed under at least one break: the WP05
`offline-mode.spec.ts` headers and coupon line fail under break a; the WP06
`results.spec.ts`/`layout.spec.ts` converted stand-ins fail under breaks b and
c; the new v1-rejection and edge tests fail under break b (the v1 banner wait
in "the Console records for the 7 presses are equal with the view on and off"
fails under both a and b). No changed assertion failed under none of a–c.

### NFR-005 — stale v1 text

Sweep (quickstart §6) run on the merged tree:

```
rg -n "Console format v1|format v1|contract v1\.0|\(v1\.0\)" --glob '!node_modules' --glob '!.worktrees'
rg -n "'%c[^Q]?%c %s'|\"%c[^Q]?%c %s\"" e2e site
rg -nP "(?<!· )[✓✗⚠] (add_to_cart|purchase|newsletter_signup)" README.md e2e site .kittify/charter
```

The third sweep returns nothing (no v1 header without `Quadrano · `). Every
remaining hit is covered by an occurrence-map entry:

- `do_not_change` history — `docs/spike/preview-spike.md`; the briefing
  (`quadrano-demo-shop-briefing.md`); the three finished missions
  (`kitty-specs/demo-shop-01M5QW5Y/**`,
  `kitty-specs/on-page-results-mirror-01M78JHF/**`,
  `kitty-specs/byo-gtm-container-01M64PAZ/**`).
- `manual_review` append-only / one-line — `docs/release-checks.md` line 330
  (the earlier T051 v1 banner record, kept as history); the two old contracts
  (`demo-shop-01M5QW5Y/contracts/datalayer-pushes.md` and
  `on-page-results-mirror-01M78JHF/contracts/console-capture.md`, each keeping
  its v1 table plus FR-011's one "Superseded by …" line).
- Amendment-log rows — `charter.md` lines 173 (1.0.1) and 177 (2.0.0) hold the
  v1 wording; the SC-003 filter
  `rg -n "v1\.0|format v1" .kittify/charter/ | rg -v ':\| [0-9]+\.[0-9]+\.[0-9]+ \| 20[0-9]{2}-'`
  prints nothing, and `charter.yaml` now names contract 1.2.
- This mission's own artefacts — `kitty-specs/console-format-v2-01M8ST2B/**`.
- `e2e/results.spec.ts` deliberate v1 inputs (WP06 T024) — lines 314 (the
  v1-shaped 4-argument group), 340 and 369 (the v1 banner strings), which the
  rejection tests write to prove they add nothing.
- `e2e/fixtures/offline-snippets.source.md` line 28 — the provenance note that
  the v2 fixtures' rule tables are byte-identical to the format v1 fixtures
  built at `c15b3af4…` (2026-11-03); the plan classifies this file
  "Regenerate / change", and the line names the v1 fixtures as history, not as
  current behaviour.

### SC-002 — `Quadrano` Console filter in desktop Chrome (Product Owner)

This check cannot be run by an agent: it needs the Product Owner in desktop
Chrome with a current v2 snippet (quickstart §4). The entry is left pending for
them; they fill in the row and merge the pull request as the sign-off (C-003).

Steps: quickstart §4 — in desktop Chrome open the shop with a v2 snippet, open
DevTools → Console, type `Quadrano` in the filter, press all 7 playground
buttons, and confirm the banner and 7 push groups are visible while the page's
other output is hidden.

| Date | Chrome version | Container path | Banner + 7 groups visible, other output hidden? | PO initials |
|---|---|---|---|---|
| 2026-12-03 | 158.0.8127.88 | Shop's own GTM container (`demo.quadrano.com`) | ✅ Yes. The banner (`Console format v2`) and every push result were visible under the `Quadrano` filter. The injected noise (`console.log`, a `console.groupCollapsed` group with a line inside, `console.info`) was hidden. Expanded groups kept their in-group lines visible (error lines and `Pushed:`). | BL |

Observed alongside, and outside SC-002's criterion: the container's snippet is for
Specification `wz4fzzw5cv4j` (`Version local`), not the talk's `abcd2345efgh`.
`add_to_cart` logged `Quadrano · No Event Definition for "add_to_cart".`, and all
six `purchase` presses, Correct included, logged
`Quadrano · ✗ purchase · 3 errors, 1 warning`: `currency`, `transaction_id` and
`value` required, and `ecommerce` not in the Event Definition. The headers
therefore differ from `contracts/console-output.md`. The cause is the
Specification installed in the GTM container, not the shop's code.

### Sign-off

| Check | Status | PO initials |
|---|---|---|
| Gates, verifies, e2e on the merged tree | ✅ gates all 4 passed; verify:scenarios 8/8, verify:container 12/12, verify:offline clean, verify:results 13/13; e2e 287 passed (0 failed, 0 skipped) ≥ baseline 283 | |
| FR-009 prove-fail (SC-004) | ✅ 26/26, 30/30 and 6/6 changed checks failed against v1; control 287 passed | |
| NFR-005 sweep | ✅ every remaining hit is covered by an occurrence-map entry (list above) | |
| SC-002 Chrome filter | ✅ 2026-12-03, Chrome 158.0.8127.88, shop's container: banner and all push results visible, other output hidden (Specification mismatch noted above) | BL |
| Charter 2.0.0 (C-003) | ⏳ Product Owner approves and merges the pull request | |

#### Text for the pull request description

```markdown
Console output format v2 only — the Results view recognises the v2 banner and
6-argument push groups, the snippet fixtures and offline-mode checks expect v2
headers, and README/charter now describe v2. No v1 support remains (C-001).

Evidence: docs/release-checks.md, section "console-format-v2-01M8ST2B — Console
output format v2 (WP08)" — gates/verifies green, e2e 287 passed (≥ d007de3's
283), and all three FR-009 prove-fail breaks recorded (26/26, 30/30, 6/6).

Product Owner actions: run the SC-002 desktop-Chrome `Quadrano` filter check and
fill in its row, then approve and merge this pull request as the Charter 2.0.0
sign-off (C-003).
```
