# Charter amendment 2.0.0 (major)

Proposed by the Architect under QDR-007. Covers FR-001, FR-002 and C-003. The Product Owner signs off under QDR-005 by approving and merging the mission's pull request.

**Why major:** a rule changes. The contract the shop depends on moves from version 1.0 (Console output format v1) to version 1.2 (Console output format v2), and the expected text reviewers compare against changes with it.

**Date:** 2026-12-01 is the amendment's date (contract 1.2 was released and the Product Owner confirmed the change that day). The Charter is ratified when the pull request merges, as its version line says, so the date is not changed at merge.

The headings Spec Kitty injects word for word (*Policy Summary*, *Terminology Canon*, *Code Review Checklist*, *Regression Vigilance*) stay exactly as they are.

## `charter.md` — replacements

| Location | Current text | New text |
|---|---|---|
| Version line | `**Version 1.2.0** · adopted 2026-10-24, amended 2026-11-13 · …` | `**Version 2.0.0** · adopted 2026-10-24, amended 2026-12-01 · …` (rest unchanged) |
| Policy Summary, 5th bullet | `The shop depends only on the frozen published-artefact contract (QDR-005); changing the contract is a major amendment with Product Owner sign-off.` | `The shop depends only on the published-artefact contract, version 1.2, which defines Console output format v2 (QDR-005); changing the contract is a major amendment with Product Owner sign-off.` |
| QDR-005, first paragraph | `The shop depends only on the frozen published-artefact contract (v1.0) — the Console output format and runtime guarantees it describes are promises we cannot change.` | `The shop depends only on the published-artefact contract, version 1.2 — Console output format v2 and the runtime guarantees it describes are promises we cannot change.` (the sentence about quadrano.com and the second paragraph are unchanged) |
| Verification that proves something, 1st bullet | `… each broken push logs ✗ with its exact message in Console output format v1 (published-artefact contract v1.0), as quoted in the mission specification. §1.1 step 7 of the build plan names the problems to show; the wording is format v1's.` | `… each broken push logs ✗ with its exact message in Console output format v2 (published-artefact contract 1.2), as quoted in mission console-format-v2-01M8ST2B's contract (`contracts/console-output.md`). §1.1 step 7 of the build plan names the problems to show; the wording is format v2's.` |
| Code Review Checklist, item 6 | `**Broken pushes:** every deliberately-broken scenario logs ✗ with its exact Console output format v1 message, as quoted in the mission specification.` | `**Broken pushes:** every deliberately-broken scenario logs ✗ with its exact message in Console output format v2 (published-artefact contract 1.2), as quoted in mission console-format-v2-01M8ST2B's contract (`contracts/console-output.md`).` |
| Regression Vigilance, 2nd bullet | `**Guard the published-artefact contract.** It is frozen; every shop change is checked against its Event Definitions and message format.` | `**Guard the published-artefact contract (version 1.2).** It changes only by a major amendment; every shop change is checked against its Event Definitions and Console output format v2.` |
| How the Charter is enforced, QDR-005 row | `The frozen contract v1.0; review checklist item 5; Product Owner sign-off for any change.` | `Contract 1.2 (Console output format v2); the expected text and recognised shapes in mission console-format-v2-01M8ST2B's contracts; the Results view's v2-only recognition in `site/src/results/console-mirror.ts`; the non-gate `pnpm test:e2e` against the v2 snippet fixtures; review checklist items 5 and 6; Product Owner sign-off for any change.` |

Everything else, including the amendment-log rows 1.0.0 to 1.2.0 and their v1 wording, stays word for word.

## `charter.md` — amendment-log row (appended)

| Version | Date | Type | Summary |
|---|---|---|---|
| 2.0.0 | 2026-12-01 | Major | The shop now depends on published-artefact contract 1.2 (Console output format v2, quadrano-web `809caf0f`) instead of contract v1.0 (format v1). The Policy Summary, QDR-005, Verification, Code Review Checklist item 6, Regression Vigilance and the enforcement table now name format v2. The expected Console text and the shapes the Results view recognises now live in mission `console-format-v2-01M8ST2B`'s `contracts/console-output.md` and `contracts/results-recognition.md`. Together they supersede the expected text in demo-shop `contracts/datalayer-pushes.md` and "Shapes recognised" in on-page-results-mirror `contracts/console-capture.md`; each old contract keeps its v1 text and gains one "Superseded by …" line. Format v1 is no longer supported. Mechanism, changed in the same pull request: the Results view recognises only v2 push groups and the v2 banner; both snippet fixtures are rebuilt as v2; the e2e checks expect v2 and have been shown to fail against v1. Gate set, order and settings unchanged. |

## `charter.yaml` — QDR-005 `description`

Replace:

> The shop depends only on the frozen published-artefact contract (v1.0), not on how quadrano.com is built.

with:

> The shop depends only on the published-artefact contract, version 1.2 (Console output format v2), not on how quadrano.com is built.

The rest of the description, and every other directive, is unchanged.

## Agreement check

After the edit:
- `rg -n "v1\.0|format v1" .kittify/charter/ | rg -v ':\| [0-9]+\.[0-9]+\.[0-9]+ \| 20[0-9]{2}-'` prints nothing: every remaining v1 mention is in an amendment-log row, including the 2.0.0 row's "instead of contract v1.0 (format v1)" (SC-003);
- both files name contract 1.2 for QDR-005;
- `spec-kitty charter context --action implement --json` and `--action review --json` show the new Policy Summary, Checklist and Regression Vigilance text (User Story 2's independent test).

## Commit message (reasoning, QDR-007)

```
docs(WP01): amend Charter to 2.0.0 for Console output format v2

Quadrano released Console output format v2 (published-artefact contract 1.2,
quadrano-web 809caf0f) on 2026-12-01. The Charter still named format v1 and
contract v1.0, so reviews would judge correct v2 output a regression. Major:
the contract the shop depends on changes. The mechanism (Results view
recognition, fixtures, e2e checks) changes in the same pull request.

Agent: <name>
```
