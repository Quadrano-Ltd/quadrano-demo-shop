# Contract: Expected Console output (format v2)

The expected Console text for every scenario the shop pushes, in **Console output format v2** (published-artefact contract 1.2 §5, quadrano-web `809caf0f`). Covers FR-008, FR-010, FR-011 and FR-013.

This contract supersedes the expected Console groups and lines in `kitty-specs/demo-shop-01M5QW5Y/contracts/datalayer-pushes.md`, whose format v1 text is kept there as history. That contract still governs the push shapes, the push sequence and the invariants (`pnpm verify:scenarios`). Charter 2.0.0 Verification and Code Review Checklist item 6 point here.

## Notation

- **Header** is the visible text of the push group's first, collapsed line: what the Console shows with every `%c` dropped and `%s` filled in. Format v2 adds the `Quadrano · ` label in front of the v1 header. Nothing else in the header changes.
- **Lines** are the `console.log` lines inside the group, in the runtime's order, **unchanged from format v1** (FR-013). Each group ends with `Pushed:` followed by the pushed object.
- The `·` in `Quadrano · ` and in the counts is U+00B7 MIDDLE DOT, with one space on each side.

## Banner (once per install)

```
Quadrano · Specification {specId} · Version {version|local} · Console format v2 · watching {dataLayerName}
```

With the committed fixtures: `Quadrano · Specification abcd2345efgh · Version local · Console format v2 · watching dataLayer`.

## The 7 playground buttons (Specification before step 8)

| Button | Header (v2, verbatim) | Lines before `Pushed:` (unchanged) |
|---|---|---|
| `add_to_cart` | `Quadrano · ✓ add_to_cart` | — |
| `purchase · Correct` | `Quadrano · ✓ purchase` | — |
| `purchase · 1 · Missing value` | `Quadrano · ✗ purchase · 1 error` | `ecommerce.value is required, but is missing.` |
| `purchase · 2 · Value as text` | `Quadrano · ✗ purchase · 1 error` | `ecommerce.value should be a number, but got "12.99".` |
| `purchase · 3 · Wrong-case key` | `Quadrano · ✗ purchase · 1 error, 1 warning` | `ecommerce.transaction_id is required, but is missing.` / `ecommerce.transactionId isn't in the Event Definition. Did you mean transaction_id?` |
| `purchase · 4 · Lower-case currency` | `Quadrano · ✗ purchase · 1 error` | `ecommerce.currency should be one of "GBP", "EUR", "USD", but got "gbp".` |
| `purchase · Spare · Bad transaction ID` | `Quadrano · ✗ purchase · 1 error` | `ecommerce.transaction_id should match the pattern ^T-[0-9]{6}$, but got "12345".` |

The pattern is shown as the Event Definition holds it.

## After step 8 (`coupon` required on `purchase`)

| Button | Header | Lines before `Pushed:` |
|---|---|---|
| `purchase · Correct` | `Quadrano · ✗ purchase · 1 error` | `ecommerce.coupon is required, but is missing.` |

## `newsletter_signup` (custom event, the talk's on-stage build)

| Variant | Header | Lines before `Pushed:` |
|---|---|---|
| Correct, once the Event Definition exists | `Quadrano · ✓ newsletter_signup` | — |
| Opt-in as text (`marketing_opt_in: "true"`) | `Quadrano · ✗ newsletter_signup · 1 error` | `marketing_opt_in should be true or false, but got "true".` |
| Either, before the Event Definition exists | no group; at log level "all", one info line: `Quadrano · No Event Definition for "newsletter_signup".` (unchanged from v1) | — |

## Warning verdict

None of the 7 buttons produces it. When a push has unknown Attributes and no errors, the header is `Quadrano · ⚠ {event} · {m} warning` (or `warnings`), as set out in contract 1.2 §5.4.

## What is not in this contract

- **Styles.** Colour and bold are cosmetic and not part of contract 1.2 (§5.1).
- **Push shapes.** These are in `kitty-specs/demo-shop-01M5QW5Y/contracts/datalayer-pushes.md`.
- **How the Results view recognises calls.** See [results-recognition.md](results-recognition.md).
