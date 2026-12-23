---
name: Release manual testing
about: Record human observations for one exact release candidate
title: "[Manual release testing] VERSION — CANDIDATE"
labels: ""
assignees: ""
---

Release/version: OWNER TO FILL

Candidate/package filename and SHA-256: OWNER TO FILL

Product source commit (and staged/export snapshot if applicable): OWNER TO FILL

Test-definition commit: OWNER TO FILL; replace /blob/main/ links below with that immutable documentation commit before opening.

Environment (OS/build/architecture, display/devices, disposable data/profile, dependencies): OWNER TO FILL

Checklist owner: OWNER TO FILL; actual testers/dates belong in rows.

Summary — Passed: 0 / Failed: 0 / Blocked: 0 / Not tested: 7 / N/A: 0

Use this issue's table as the sole execution status authority. New rows are No / Not tested. Tested: No / Partially / Yes / N/A. Result: Not tested / Pass / Fail / Blocked / N/A. Issue registered: — / Not needed / Pending / linked issue number. Pass requires all expected results actually observed and Tested=Yes. Record the actual tester/date. Blocked/N/A need reasons; failed rows need Pending or a linked existing/new defect. A closed defect never passes its retest. N/A is excluded from passes.

On a candidate change, first preserve the previous table/evidence in an issue comment labelled with its candidate/hash. Record affected IDs and reset them to No / Not tested; retain unaffected results only with owner rationale and original candidate/tester/date. Use separate rows for separate environments. Keep the summary synchronized with current rows. Do not copy results into repository documents, infer human acceptance from automation, or open a new release-testing issue for each development task.

Definitions and exact setup: [manual guide](https://github.com/nishdel/OmniBrille/blob/main/docs/manual-release-testing.md). Select conditional cases before release sign-off; add each as its own row and adjust counts. This template's initial core rows are not an acceptance result.

| ID | Test | Expected result | Tested | Result | Issue registered | Tester / date | Evidence / notes |
|---|---|---|---|---|---|---|---|
| [OB-M01](https://github.com/nishdel/OmniBrille/blob/main/docs/manual-release-testing.md#ob-m01) | Install and choose root | Correct version opens with no preloaded root. | No | Not tested | — | — | — |
| [OB-M02](https://github.com/nishdel/OmniBrille/blob/main/docs/manual-release-testing.md#ob-m02) | Folder navigation | Folder, Back and Trail reach the intended location. | No | Not tested | — | — | Prior implementation scope: #3. |
| [OB-M03](https://github.com/nishdel/OmniBrille/blob/main/docs/manual-release-testing.md#ob-m03) | Search and Details | Graph/list selection shows the matching details. | No | Not tested | — | — | — |
| [OB-M04](https://github.com/nishdel/OmniBrille/blob/main/docs/manual-release-testing.md#ob-m04) | Hierarchy and names | Previews, grouping and visible names are understandable. | No | Not tested | — | — | Prior implementation scope: #5, #8, #9. |
| [OB-M05](https://github.com/nishdel/OmniBrille/blob/main/docs/manual-release-testing.md#ob-m05) | Keyboard and DPI | Critical actions stay reachable and focus visible. | No | Not tested | — | — | — |
| [OB-M06](https://github.com/nishdel/OmniBrille/blob/main/docs/manual-release-testing.md#ob-m06) | Motion and reading comfort | Details remain readable with reduced effects. | No | Not tested | — | — | Prior implementation scope: #6. |
| [OB-M07](https://github.com/nishdel/OmniBrille/blob/main/docs/manual-release-testing.md#ob-m07) | Close and reopen | Safe preferences persist; private root does not. | No | Not tested | — | — | — |

Automated evidence (separate): link exact source/artifact results and limits; do not transfer them to Pass above.

Release-owner decisions (separate): applicability and unresolved gates, authorizations, signing/publication and any performance criteria. This issue does not grant approval.

Candidate/retest history: record changes and affected IDs; keep prior table/evidence in labelled issue comments. Sanitized public evidence only; no private paths/files, credentials, raw databases or tokens.
