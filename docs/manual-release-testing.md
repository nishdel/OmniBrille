# Manual release testing

Test definitions live here; **execution results live only in the release-testing issue's single status table**. The checked-in issue-body draft is a starting document, not an execution ledger. Do not tick historical documentation checkboxes or add a second completion checklist.

Use disposable sample content and a test account/profile. Review screenshots and diagnostics before sharing; remove usernames, private filenames/paths, content, credentials, tokens and identifiers that grant access. Report public package names, hashes, OS/device details and synthetic labels only.

## Recording results

Use these columns exactly:

ID | Test | Expected result | Tested | Result | Issue registered | Tester / date | Evidence / notes

- Tested: **No / Partially / Yes / N/A**. Result: **Not tested / Pass / Fail / Blocked / N/A**.
- Issue registered: **— / Not needed / Pending / linked issue number**.
- New rows start **No / Not tested / — / — / —**. Only record Pass after every expected result for that row was observed; Pass requires Yes. Incomplete observation stays Partially with Not tested, or Fail/Blocked when supported by evidence.
- Record the person who performed the test and actual date, not the person transcribing it. Blocked and N/A require a reason; N/A is not a pass. Failed rows require Pending or a linked defect.
- Search/reuse a relevant existing defect before opening another. Closing a defect does not pass its test: explicitly retest the affected candidate.
- Above the table, record release/package, source and definition snapshot, SHA-256, environment, owner, and counts in this order: **Passed / Failed / Blocked / Not tested / N/A**. Counts refer to the Result column of current-candidate rows, including selected conditional rows.
- On a new candidate, preserve the old table/evidence verbatim in an issue comment labelled with its candidate/hash before updating the current table. Record changed behavior and affected IDs. Reset affected rows to No / Not tested; carry an unaffected result only with an explicit owner rationale and its original tester/date/candidate. If impact is uncertain, repeat it. A different artifact always repeats package identity/launch.
- Repeating on a different OS/device uses separate rows with a stable ID plus environment suffix, each linking the same definition. Keep detailed steps out of issue cells.
- Automated evidence belongs in a separate short evidence paragraph, with exact source/artifact and limitations. Release-owner scope, risk, signing, callback and publication approvals belong in a separate decision paragraph. Neither can set a human-test row to Pass.

## Conditional scope

Core tests are deliberately small. Conditional tests activate for the named changed feature, supported platform, installed hardware, or release risk. Missing a required environment means Blocked once assessed, not an automatic N/A. The owner records the applicability decision and reason. Unselected inherited requirements remain open; they are not waived by a core pass.

## Setup and launch (Windows)

Use the exact installer named by the release issue, with its matching sidecar
and manifest from the [official release](https://github.com/nishdel/OmniBrille/releases/tag/v1.2.0).
Prefer an already supplied approved package. Test in a disposable Windows
account/VM so an install/upgrade cannot replace a personal setup.

For v1.2.0 the file is OmniBrille-1.2.0-win-x64-setup.exe. Open PowerShell in its
download folder and compare the complete output with the release checksum:

```powershell
Get-FileHash .\OmniBrille-1.2.0-win-x64-setup.exe -Algorithm SHA256
```

Double-click that installer as a normal user, then choose **Start Menu →
OmniBrille**. No separate .NET runtime or administrator access is required.
The package is unsigned; record Unknown Publisher/SmartScreen behavior and
follow owner-approved handling without disabling Windows security globally.

Using File Explorer/Notepad, create a disposable ReleaseSample folder with two
nested folders and a few harmless text files (one uniquely named sample-fox.txt).
For visual grouping add several copies with TXT and unknown extensions, plus
owner-provided non-private images. Only choose this root in OmniBrille.

The per-user installation is below %LOCALAPPDATA%\Programs\OmniBrille.
Safe preferences live below %LOCALAPPDATA%\OmniBrille. No root, query, recording,
transcript or connected grant should be persisted as a safe preference.
Voice uses the installer's English bundle and default Windows microphone; it
does not require or authorize another model download.

The [release notes](release-notes.md), [packaging guide](PACKAGING.md),
[interaction contract](interaction-state-contract.md), [Voice guide](voice.md)
and [compatibility matrix](../COMPATIBILITY.md) are the detailed authorities.
Do not replace their current contract with a historical screenshot.

## Core scenarios

<a id="ob-m01"></a>
### OB-M01: Install and choose root

**Prerequisite:** Exact approved Windows installer in a disposable Windows account/VM.

1. Compare installer SHA-256 with the matching release manifest/sidecar; run it as the normal user.
2. Open OmniBrille from Start Menu and confirm the stated version.
3. Choose only ReleaseSample; confirm nothing was explored before explicit root selection.

**Expected:** Correct version opens with no preloaded root.

<a id="ob-m02"></a>
### OB-M02: Folder navigation

**Prerequisite:** ReleaseSample contains a folder with a text file and a second nested folder.

1. Enter a Structure folder with one click.
2. Use graph right-click Back, then select a named Trail destination.
3. Double-click the same harmless text file without changing the scene; confirm ordinary file activation.

**Expected:** Folder, Back and Trail reach the intended location.

<a id="ob-m03"></a>
### OB-M03: Search and Details

**Prerequisite:** ReleaseSample has a uniquely named text file.

1. Search for that synthetic filename and select its result.
2. Inspect Details and the synchronized list; verify they refer to the same item.
3. Clear Search and return to ordinary navigation.

**Expected:** Graph/list selection shows the matching details.

<a id="ob-m04"></a>
### OB-M04: Hierarchy and names

**Prerequisite:** Sample folders plus several TXT, image and unknown-extension files; owner-provided sanitized images if used.

1. Inspect direct children and the marked subfolder previews in Light and Dark.
2. Zoom a moderately crowded scene and inspect visible-node names, extension groups and connectors.
3. Compare with the current interaction/context contracts; record crowding instead of calling software renders native acceptance.

**Expected:** Previews, grouping and visible names are understandable.

<a id="ob-m05"></a>
### OB-M05: Keyboard and DPI

**Prerequisite:** Keyboard; owner-selected display/text scales including dense/minimum-window case.

1. Navigate the same sample with the keyboard and synchronized list.
2. Resize to the supported minimum and change available display/text scales.
3. Record clipped/overlapping controls, unreachable actions and focus loss separately by scale.

**Expected:** Critical actions stay reachable and focus visible.

<a id="ob-m06"></a>
### OB-M06: Motion and reading comfort

**Prerequisite:** Physical display; sample items with different metadata.

1. Hover/select several nodes and read their Details.
2. Enable Reduced motion/effects and repeat.
3. Minimize/restore the app and record discomfort, unreadable reveals or visible stalls.

**Expected:** Details remain readable with reduced effects.

<a id="ob-m07"></a>
### OB-M07: Close and reopen

**Prerequisite:** Use only the disposable test account and synthetic root.

1. Choose a safe appearance preference, close normally, and reopen from Start Menu.
2. Confirm the preference persists and no prior root/Search content is automatically loaded.
3. Review Copy safe diagnostics before sharing; omit any sensitive value.

**Expected:** Safe preferences persist; private root does not.

## Conditional scenarios

<a id="ob-c01"></a>
### OB-C01: Conditional: microphone

**Prerequisite:** Default physical microphone and installed bundled English Voice; no downloads.

1. Activate Voice and observe Listen/Stop; say a simple supported command or synthetic Search term, then allow quiet completion.
2. Repeat with initial silence, background noise and explicit Stop/cancel; record each condition rather than assuming room/noise coverage.
3. Begin a new capture after cancellation; confirm an obsolete result does not act on it. Keep recordings/transcripts private.

**Expected:** One explicit utterance completes or cancels correctly.

<a id="ob-c02"></a>
### OB-C02: Conditional: sound

**Prerequisite:** Physical audio output at comfortable volume.

1. Try hover, selection, file-open and folder-navigation cues on the sample.
2. Enable master mute and repeat navigation.
3. Where safely available, select an unavailable output device; record cue character, repeated-cue comfort and fallback.

**Expected:** Cues and mute preserve navigation behavior.

<a id="ob-c03"></a>
### OB-C03: Conditional: assistive access

**Prerequisite:** Narrator or NVDA and high-contrast configuration on a disposable test account.

1. Navigate the sample through the synchronized list and core controls with the screen reader.
2. Check selection, action names and focus announcements; repeat in high contrast.
3. Record the exact reader/version and any color-only meaning.

**Expected:** Names, states and actions work with assistive tools.

<a id="ob-c04"></a>
### OB-C04: Conditional: upgrade/uninstall

**Prerequisite:** Exact public v1.1.0 predecessor and current installer in disposable account/VM.

1. Set a safe preference in the predecessor, close it, and install this candidate as the same user.
2. Launch and verify the preference, then close and uninstall normally.
3. Confirm sample content and intentionally retained safe preferences remain; record installer ownership errors.

**Expected:** Preferences survive; sample content stays untouched.

<a id="ob-c05"></a>
### OB-C05: Conditional: live OmniSorSe

**Prerequisite:** Separately installed compatible host with approved disposable roots and explicit handoff.

1. Start the host's explicit OmniBrille handoff and inspect Structure plus supported Context/Hybrid.
2. Navigate one server-provided relation and disconnect.
3. Confirm no direct-filesystem fallback or source change; record unavailable-capability behavior against COMPATIBILITY.md rather than assuming all v1 hosts support every mode.

**Expected:** Connected views remain scoped and read-only.

## Retained requirements and conditional selection

[Release checklist](../RELEASE_CHECKLIST.md#manual-acceptance-record) and
[testing guidance](testing.md#manual-acceptance-after-installation) own the remaining
requirements. Native navigation/transition feel maps to OB-M02; visuals and dense
names to OB-M04/M05; motion/readability to OB-M06; real Voice to OB-C01; physical
sound to OB-C02; assistive access to OB-C03; predecessor upgrade/uninstall to
OB-C04; live host compatibility to OB-C05. Existing issues #3–#7 are references
to prior implementation scope, not automatically new defects or manual passes.

Windows custom-chrome snap/mixed-DPI, GPU/resource certification and broader
Linux/macOS runtime claims remain conditional requirements. Before making those
claims, add separate issue rows OB-X01 (snap/mixed-DPI), OB-X02 (GPU/resource
criteria), OB-X03-Linux and OB-X03-macOS (native launch/navigation). Use the
corresponding packaging/compatibility procedure and declare environment and
limits first. A normal core pass does not certify these claims. They remain
open until the owner records applicability; do not silently mark them N/A.

Historical checkbox documents remain definitions/evidence with their original
scope. Do not update them as a second execution ledger.
