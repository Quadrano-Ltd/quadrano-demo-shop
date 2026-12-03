# Mission Specification: Console output format v2

**Mission Branch**: `feat/console-format-v2` (merges into `main` by pull request)
**Created**: 2026-12-01
**Status**: Draft
**Input**: Product Owner briefing "move the demo shop to Console output format v2", confirmed in discovery on 2026-12-01. Parent: see Quadrano-Ltd/quadrano-web#69, which stays open until this mission and the separate GTM template check are done.

## Context

On 2026-12-01, Quadrano released **Console output format v2**: quadrano-web PR #77, merge commit `809caf0f`, published-artefact contract **version 1.2**, signed off by the Product Owner. Quadrano Local now compiles only v2 snippets. The source of truth for v2 text is §5 of that contract (version 1.2).

The only difference from v1 is that every push group header now starts with the label `Quadrano · `, so a plain `Quadrano` filter in DevTools finds every result. The banner now reads `Console format v2`.

| Verdict | v1 header | v2 header |
|---|---|---|
| pass | `✓ {event}` | `Quadrano · ✓ {event}` |
| warning | `⚠ {event} · {m} warning(s)` | `Quadrano · ⚠ {event} · {m} warning(s)` |
| fail | `✗ {event} · {n} error(s)[, {m} warning(s)]` | `Quadrano · ✗ {event} · {n} error(s)[, {m} warning(s)]` |

Everything else is unchanged: the lines inside a group (error lines, unknown-Attribute lines, pattern notes, `Pushed:`), the info lines and the runtime warnings.

The demo shop still expects v1 everywhere:

- **Charter:** it tells every implementer and reviewer that v1 output is the correct output, so correct v2 output reads as a regression.
- **Results view:** it recognises neither the v2 banner nor v2 groups, so it stays empty for every visitor with a current snippet.
- **Offline fixtures, end-to-end checks and README:** they quote or expect v1 text.

This mission moves the shop to v2 and keeps no v1 support.

**No backwards compatibility (a decision, not an open question).** Only the Product Owner has used v1 snippets with the shop, and the talk it was built for has taken place. A visitor who brings a container with an old v1 snippet gets no Results view rows; that is accepted, and no requirement covers it.

**This is a bulk edit.** The same strings (`Console format v1`, v1-style headers such as `✓ purchase`, `contract v1.0`) appear in many files. Some describe how the shop behaves now and must change. Others are dated history and must stay. The plan produces an occurrence map that classifies every occurrence before any edit.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - A phone attendee sees Quadrano's results on the page (Priority: P1)

An attendee opens the shop on a phone with the Results view on (by the `?results=on` link or the Demo menu setting) and presses the Event playground buttons. The container's Quadrano snippet is current, so it writes format v2. For each press, the Results view shows the runtime's result word for word, with the v2 header (for example `Quadrano · ✗ purchase · 1 error`), its message lines and its `Pushed:` text.

**Why this priority**: Today the Results view shows nothing at all against a current snippet. It is the only way a phone user can see Quadrano's output, so it is the main breakage.

**Independent Test**: Serve a v2 snippet as the page's container, or paste it in offline mode. Turn the view on, press all 7 playground buttons, and compare each row with the Console call that produced it.

**Acceptance Scenarios**:

1. **Given** the view is on and a v2 snippet is running, **When** the page loads, **Then** the "Quadrano hasn't loaded in this browser" message does not appear, because the v2 banner was recognised.
2. **Given** the view is on and a v2 snippet is running, **When** the attendee presses `purchase · 3 · Wrong-case key`, **Then** one row appears with the header `Quadrano · ✗ purchase · 1 error, 1 warning`, the two message lines in the runtime's order, and the `Pushed:` text.
3. **Given** the view is on, **When** another script on the page writes its own Console group or line, **Then** no row appears for it, while the runtime's own group for the next press does appear.
4. **Given** the view is on, **When** a v1-shaped banner or group is written, **Then** no row appears and the view does not treat Quadrano as loaded.

---

### User Story 2 - Reviewers and implementers work to the v2 rules (Priority: P1)

An Architect, implementer or reviewer works on this repository. Spec Kitty puts the charter's Policy Summary, Code Review Checklist and Regression Vigilance word for word into their prompts. After this mission, those rules name Console output format v2 and published-artefact contract 1.2. The expected Console text they compare against is this mission's contract, not the v1 contracts frozen by earlier missions.

**Why this priority**: Until the charter changes, every review treats correct v2 output as a regression and every implementer is told to produce v1 text. No other work package can be reviewed fairly before this one lands.

**Independent Test**: Load the charter context for implement and review. Check that every current rule names format v2 and contract 1.2, and that no current rule names format v1 or contract v1.0.

**Acceptance Scenarios**:

1. **Given** the amended charter, **When** a reviewer reads Code Review Checklist item 6, **Then** it requires each broken scenario to log ✗ with its exact message in Console output format v2 (published-artefact contract 1.2), as quoted in this mission's contract.
2. **Given** the amended charter, **When** anyone compares `charter.md` with `charter.yaml`, **Then** both name contract 1.2 for QDR-005 and agree with each other.
3. **Given** the amendment log, **When** a reader looks for this change, **Then** a 2.0.0 (major) row names the rule changed, the mechanism changed with it, and the contracts it supersedes.

---

### User Story 3 - The presenter filters the Console with one word (Priority: P2)

A presenter reads the README before going on stage. It shows the v2 headers in the scenario tables and tells them to type `Quadrano` into the Console filter. In Chrome, that filter shows the banner and every push result and hides the rest of the page's output.

**Why this priority**: This is the visible benefit of v2, and the README currently tells presenters to use a regex that is no longer needed. It matters less than a working Results view and correct rules.

**Independent Test**: Follow the README's "Before going on stage" steps in desktop Chrome with a v2 snippet, type `Quadrano` into the filter, and press all 7 buttons.

**Acceptance Scenarios**:

1. **Given** the updated README, **When** the presenter follows the Console filter section, **Then** it tells them to type `Quadrano` and contains no regex tip.
2. **Given** the `Quadrano` filter in Chrome, **When** the presenter presses all 7 buttons, **Then** the banner and 7 push groups are visible.
3. **Given** the README's Q&A answer about filtering, **When** someone reads it, **Then** it describes v2 as current behaviour, not future work.

---

### User Story 4 - Checks prove v2 and would catch a return to v1 (Priority: P2)

A maintainer runs the end-to-end suite. It runs both committed snippet fixtures, regenerated as v2, and expects v2 headers and the v2 banner. Every changed assertion has been shown to fail against v1-shaped output, so a check that can never fail is not left in the suite.

**Why this priority**: The checks protect User Stories 1 and 3 from regressing. The charter rule "a check that can never fail is removed" makes proof of failure part of the work.

**Independent Test**: Run the e2e suite and see it pass. Then point each changed check at v1-shaped output and see it fail.

**Acceptance Scenarios**:

1. **Given** the regenerated fixtures, **When** the offline-mode checks press the 7 buttons, **Then** each header matches its v2 text and each message line is exactly what it was before.
2. **Given** the after-step-8 fixture, **When** `purchase · Correct` is pressed, **Then** the header is `Quadrano · ✗ purchase · 1 error` and the only message line is `ecommerce.coupon is required, but is missing.`
3. **Given** any changed assertion, **When** it is run against v1-shaped output, **Then** it fails, and that failure is recorded as evidence.

---

### Edge Cases

- **A v1 snippet in a visitor's container:** no rows and no "loaded" state. This is accepted and has no requirement (C-001).
- **An event name containing `%c`, `%s` or `Quadrano · `:** the runtime passes the event name as an argument, never in the format text. The row must show the name as text, and the shape check must not be fooled by it.
- **A third-party group that imitates the v2 text but not the runtime's call shape:** it stays out of the Results view, as foreign groups do today.
- **The warning verdict (`⚠`):** none of the 7 buttons produces it. Recognition must still accept any one marker character, because the mirror holds no verdict mark (FR-017 lint).
- **A future runtime that changes its style arguments without a contract change:** contract §5.1 says styles are cosmetic and not part of the contract. The Results view would go empty again; e2e checks against regenerated fixtures would detect it (see Assumptions).
- **Historical records quoting v1 output:** they stay as they are. They describe what was true on their date (FR-012).

## Domain Language

| Term | Meaning in this mission | Avoid |
|---|---|---|
| **Console output format v2** | The format defined in published-artefact contract 1.2 §5. Its short form in the banner is `Console format v2`. | "new logging", "v2 logs" |
| **published-artefact contract 1.2** | The signed contract version that records format v2. The charter currently names v1.0. | "the API", "the spec" |
| **push group header** | The first, collapsed line of one checked push's Console group, e.g. `Quadrano · ✓ purchase`. | "verdict line" (the shop writes no verdicts) |
| **banner** | The runtime's first line: `Quadrano · Specification {specId} · Version {version\|local} · Console format v2 · watching {dataLayerName}`. | "header" (reserved for push groups) |
| **Results view** | The on-page panel that repeats the runtime's Console output word for word (charter 1.2.0). | "results panel", "validator view" |

The charter's Terminology Canon applies unchanged: Event Definition, Attribute, Data Layer Specification, Event Catalogue, Event Library, Version. This mission adds no domain term.

## Requirements *(mandatory)*

### Functional Requirements

| ID | Title | User Story | Priority | Status | Delivery | No-op passable? |
|----|-------|------------|----------|--------|----------|-----------------|
| FR-001 | Charter rules name format v2 | As a reviewer, I want every current charter rule that names the Console format to name Console output format v2 and published-artefact contract 1.2, in both `charter.md` and `charter.yaml`, so that correct v2 output is not judged a regression. This covers the Policy Summary, QDR-005, Verification that proves something, Code Review Checklist item 6, Regression Vigilance and the How the Charter is enforced table. | High | Open | [build] | no |
| FR-002 | Major charter amendment recorded | As the Product Owner, I want the change recorded as major amendment 2.0.0, proposed by the Architect, so that it follows QDR-007. The amendment updates the version and date and adds an amendment-log row. That row names the changed rule, the mechanism changed in the same pull request (Results view recognition, e2e checks, fixtures), and the two v1 contracts superseded by this mission's contracts. | High | Open | [build] | no |
| FR-003 | Results view shows v2 groups | As a phone attendee, I want one Results view row per v2 push group, showing the header word for word (e.g. `Quadrano · ✓ purchase`), its message lines and its `Pushed:` text, so that I see Quadrano's result without a Console. This holds for all 7 playground buttons, with the snippet served as the page's container and with it pasted in offline mode. | High | Open | [build] | no |
| FR-004 | Results view recognises the v2 banner | As a phone attendee, I want the Results view to treat the v2 banner (`Console format v2`) as "Quadrano has loaded", so that it does not wrongly say Quadrano hasn't loaded. | High | Open | [build] | no |
| FR-005 | Results view recognises v2 only | As the Product Owner, I want a v1-shaped banner or push group to produce no row and no "loaded" state, so that the shop supports exactly one format (C-001). | High | Open | [build] | no |
| FR-006 | Other scripts stay out of Results | As a phone attendee, I want groups and lines written by other scripts, including a group nested inside a result, to stay out of the Results view, so that every row is Quadrano's own output. | High | Open | [ratchet] | yes — paired with the same-fixture positive control: the runtime's own group for the next press does appear |
| FR-007 | Fixtures regenerated as v2 | As a maintainer, I want both committed snippet fixtures (before and after step 8) regenerated from quadrano-web `main` at or after `809caf0f`, with the same `specId` (`abcd2345efgh`) and a fixed `builtAt`, so that the checks run real v2 snippets. Their provenance record names the new commit, date and command, and no v1 fixture remains. | High | Open | [build] | no |
| FR-008 | E2E checks expect v2 | As a maintainer, I want the e2e checks to expect v2 headers for all 7 buttons and for the after-step-8 coupon case, to wait for the v2 banner, and to write their stand-in runtime groups in the v2 call shape, so that the suite tests what the runtime now writes. | High | Open | [build] | no |
| FR-009 | Changed checks proven to fail on v1 | As a reviewer, I want each changed assertion to have been run once against v1-shaped output and seen to fail, with that evidence recorded, so that no check that can never fail is added (charter: Verification that proves something). | High | Open | [build] | no |
| FR-010 | README describes v2 | As a presenter, I want the README to describe format v2 as current behaviour, so that what I read matches what I see on stage. This covers the stage-loop `add_to_cart` line, the scenario table, the `newsletter_signup` beat, a plain `Quadrano` Console filter in place of the regex tip, and a Q&A answer that no longer calls v2 future work. | Medium | Open | [build] | no |
| FR-011 | This mission's contracts supersede the v1 contracts | As an implementer, I want this mission to own two contracts, so that the expected text has one current home and finished missions' records stay intact. One holds the expected Console output for every scenario, including `newsletter_signup`. The other holds the v2 shapes the Results view recognises. Each old contract (demo-shop `contracts/datalayer-pushes.md`, on-page-results-mirror `contracts/console-capture.md`) gets one "Superseded by …" line, with its v1 text left as it is. The README link and code comments point at the new contracts. Push shapes stay governed by the demo-shop contract. | High | Open | [build] | no |
| FR-012 | Dated history kept | As the Product Owner, I want dated history left unchanged, so that past evidence still says what was true on its date. This covers the v1 rehearsal records in `docs/release-checks.md` (for example T051 and the banner it quotes), `docs/spike/`, the root briefing file, and finished missions' artefacts, except for FR-011's one added line. | Medium | Open | [ratchet] | yes — guarded by the occurrence map's "keep as history" entries, which the bulk-edit review checks against the diff |
| FR-013 | Lines inside a group unchanged | As a presenter, I want every line inside a group to keep its exact text, so that the talk's broken scenarios still show the problems they were built to show. This covers the five broken-scenario messages (missing `value`; `value` as `"12.99"`; `transactionId`; `currency: "gbp"`; the spare bad transaction ID), the step-8 coupon line, the `newsletter_signup` line and `Pushed:`. | High | Open | [ratchet] | yes — paired with FR-008's header assertions in the same checks, which fail against v1 output (FR-009); the `newsletter_signup` line, which no committed fixture produces, is guarded by `contracts/console-output.md` and WP07's README diff check |

### Non-Functional Requirements

| ID | Title | Requirement | Category | Priority | Status |
|----|-------|-------------|----------|----------|--------|
| NFR-001 | Gates stay green and unchanged | `pnpm gates` passes all 4 gates (lint, build, no-secrets, provenance) on every commit in the pull request; 0 gate scripts or gate settings are changed. | Quality | High | Open |
| NFR-002 | E2E suite stays whole | `pnpm test:e2e` ends with 0 failures and 0 skipped tests, and its test count is at least the count on `main` at the mission's start. | Reliability | High | Open |
| NFR-003 | Results view stays invisible in the Console | For the 7 playground presses, the recorded Console calls are identical with the Results view on and off (0 differences). | Reliability | High | Open |
| NFR-004 | Results view capture stays inline-safe | The build's existing check that the capture script has no imports, no exports, no closing script tag and only ES5-safe syntax passes with 0 findings. | Compatibility | High | Open |
| NFR-005 | No stale current-behaviour text | 0 occurrences of format v1 text (`Console format v1`, v1-style headers, `contract v1.0`) remain, except where the occurrence map allows them: its "keep as history" (`do_not_change`) entries, the charter's amendment-log rows, this mission's own artefacts, and the deliberate v1 inputs in `e2e/results.spec.ts`'s v1-rejection tests. | Maintainability | Medium | Open |

### Constraints

| ID | Title | Constraint | Category | Priority | Status |
|----|-------|------------|----------|----------|--------|
| C-001 | No v1 support | The shop supports Console output format v2 only. There is no dual-format detection, no fallback, no v1 mode and no v1 fixture. A visitor with a v1 snippet gets no Results view rows, and no requirement covers that case. | Business | High | Open |
| C-002 | Scope boundary | Out of scope: quadrano-gtm-template (a separate small change); quadrano-web (already released); the shop's data layer pushes, scenarios and Event Definitions; the QDR-002 one-container rule; the "shop never judges" rule (demo-shop FR-017), its lint and the lint's single exception. | Business | High | Open |
| C-003 | Charter amendment process | The amendment follows QDR-007. Only the Architect proposes it. `charter.md` and `charter.yaml` must agree. The enforcing mechanism changes in the same pull request. Under QDR-005, the Product Owner signs off by approving and merging the pull request. | Governance | High | Open |
| C-004 | No dependency on quadrano-web | The shop does not import or depend on quadrano-web (QDR-002). The fixtures are produced by a transient generator that is committed in neither repository, as recorded in the existing provenance record. | Technical | High | Open |
| C-005 | No verdict in the shop | Results view recognition holds no verdict mark and no verdict wording. It accepts any one marker character, as it does today. | Governance | High | Open |
| C-006 | Repository discipline | QDR-001 provenance (no prior venture named anywhere); the Terminology Canon used exactly; every change reaches `main` by pull request with green gates; no gate weakened or bypassed; Conventional Commits scoped to the work package, with the `Agent:` trailer. | Governance | High | Open |

### Key Entities

- **Push group:** the runtime's Console group for one checked push. It has a header (the `Quadrano · ` label, a verdict marker and the event name with any counts), the message lines, and the `Pushed:` line with the pushed object.
- **Banner:** the runtime's first Console line after install. It names the Specification, the Version and the Console format.
- **Snippet fixture:** a real compiled Quadrano Local snippet committed for offline checks. There are two: before and after step 8. Each has a provenance record.
- **Contract (mission):** a document that fixes expected text or shapes. This mission adds two, which supersede two from finished missions.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A phone attendee with the Results view on who presses all 7 playground buttons sees 7 of 7 rows, each header identical to the Console's. — [build] · no-op passable: no
- **SC-002**: A presenter who types only `Quadrano` into the Console filter sees the banner and 7 of 7 push results. The Product Owner checks this once in desktop Chrome, and the check is recorded as a new dated entry in `docs/release-checks.md`. — [build] · no-op passable: no
- **SC-003**: 0 current charter rules refer to Console output format v1 or published-artefact contract v1.0. Only the amendment log keeps them, as history. — [build] · no-op passable: no
- **SC-004**: 100% of the changed checks fail when run against v1-shaped output. — [build] · no-op passable: no

## Assumptions

- **The runtime's call shape.** The runtime at `809caf0f` opens a push group with six Console arguments: a format text of `%cQuadrano%c · %c` + marker + `%c %s`, then a brand style, an empty style, the verdict style, an empty style and the header. v1 used four. Contract §5.1 says styles are cosmetic and not part of the contract, so a future runtime could change its style arguments without a contract change. If that happens, the Results view goes empty again. We accept this as a known risk; the e2e checks would catch it once the fixtures are regenerated.
- **Historical evidence (briefing decision 2):** dated v1 rehearsal records stay as history, and only current-behaviour text changes (FR-012).
- **Proving the checks can fail (briefing decision 3):** a deliberate break against v1-shaped output is the proof each changed assertion needs (FR-009).
- **Superseding the v1 contracts (Decision Moment 01M8ST6HP56GWZ2XF7PWENMTEA):** this mission owns new contracts, and each old one gets one "Superseded by …" line (FR-011). This follows the charter 1.1.0 precedent, where demo-shop FR-003 was superseded by FR-001 of mission `byo-gtm-container-01M64PAZ`.
- The charter's current version is 1.2.0, so a major amendment makes it 2.0.0.
- quadrano-web `main` at or after `809caf0f` is available locally to regenerate the fixtures, as it was for the v1 fixtures.

## Dependencies

- quadrano-web `809caf0f` (released) and published-artefact contract 1.2 §5, which is the source of truth for all v2 text.
- The charter amendment (User Story 2) must land first. Until it does, reviews of the other work would judge v2 output against v1 rules.
