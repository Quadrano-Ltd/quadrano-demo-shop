# Offline snippet fixtures (WP08)

Two real snippets, compiled from the Quadrano compiler for the demo
Specification, committed as fixtures for `e2e/offline-mode.spec.ts`.

- `offline-snippet-before-step8.txt` — the snippet §1.1 step 7 produces.
- `offline-snippet-after-step8.txt` — the same Specification after step 8:
  `coupon`, a required string, is added to `purchase`'s `ecommerce` group, so
  `purchase · Correct` logs `ecommerce.coupon is required, but is missing.`

Both snippets carry the GA4 Event Catalogue's `add_to_cart` and `purchase`
definitions, with `ecommerce.transaction_id` tightened to `^T-[0-9]{6}$`
(FR-024 working pattern).

## Provenance (QDR-001)

Our own compiler output; nothing copied from a non-public source and no prior
venture named.

- Generator: a transient vitest script inside `@quadrano/compiler`
  (`tests/generate-offline-snippets.test.ts`), run in a temporary detached
  worktree and never committed.
- Command: `pnpm --filter @quadrano/compiler exec vitest run tests/generate-offline-snippets.test.ts`
- `quadrano-web` commit: `809caf0fdcdc96954f5f255f7c1bb2b3f3399c35` (Console output format v2, published-artefact contract 1.2)
- Generated at: 2026-12-01 (UTC)
- `specId`: `abcd2345efgh` (M02 frozen `[a-z2-7]{12}` format)
- `builtAt` (fixed for reproducibility): `2026-12-01T00:00:00.000Z`
- Verified: each rule table is byte-identical to the format v1 fixtures built at `c15b3af4…` (2026-11-03); only the runtime body, its hash and `builtAt` changed.
