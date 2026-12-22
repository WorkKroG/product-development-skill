# Module 6 synthetic validation

This is a bounded historical result, not a first-run installation certificate.
For package checks, see [development verification](README.md#verification).

Date: 2026-09-13.

## Outcome

A local synthetic QuietFollow pilot exercised the exact five-file skill snapshot shipped by this
compact candidate. Twenty-one selected E-cases and six proportionality probes have current PASS
results after bounded corrections. This supports the tested workflow behaviors: proportional
planning, correction stopping, visible goal changes, bounded recovery, and distinguishing a
required guarantee from its implementation mechanism.

The pilot is successful only as bounded workflow validation. It is not a production product test,
installation check, release qualification, or proof that the workflow is ready for unattended use.

## Limits

- E28 release rehearsal was not run, and the pilot does not cover all E01–E41 scenarios.
- Live coordinator routing, platform recovery, GitHub automation, installation, upgrade, rollback,
  deployment, and release remain unverified.
- Requested runtime model and reasoning identities remain Unknown without native evidence.
- Raw evidence, the runnable QuietFollow prototype, its Git bundle, and recovery/RCA history are
  deliberately excluded from this compact checkout.
- Earlier PR #12 and its Git history were already public; this compact candidate neither changes
  that PR nor claims historical erasure.

## Current package checks

The shipped skill remains verifiable with the repository's full Python test suite, focused skill
contract tests, deterministic workflow checker, Markdown link checks, and baseline checksum check.
These package checks complement the bounded pilot; they do not expand its behavioral claims.

## Workflow integration rehearsal · 2026-12-22

Approved plan SHA-256 `5716fa458c0993a1f503e889c3365c6e6b6f7e7f1487aa28fd0619792dbaa6d9`,
base `1c4735011cc62a758da7306af70337163e510cbd`. Tests used disposable copies of
QuietFollow, with synthetic owner decisions, no real data, no spend, and no deployment.
Independent agents were observed in the Task context. Native executing model and effort
were not independently established by the writer.

### 1. Decision and implementation trace

A bounded independent trial agent read the updated workflow and original input-only
fixture. Observed file identities: SKILL.md SHA-256
`63abd6fb19e3f95a779217ae5a7219c22ac898aeb96932d93ca35281f18d8914`, Grilling guide SHA-256
`f0596f6b01bf15857a2f237f1243cb70e38663d6bf44f13955c83fb0263ca5bb`.
The Task simulated the owner, answered three interview rounds and confirmed shared
understanding. The agent recorded the rule and resumed later without asking again.
The decision distinguished the original promised due date from the private reminder date;
rescheduling changes the latter, invalid input preserves both, and a valid retry starts
from the last saved reminder. The trial had no frontier question requiring delegated
fact gathering, so that path remains unexercised. Gate 7 was not performed.

In a separate runnable rehearsal the writer recorded a matching synthetic rule and bounded
Gate 3.5 experiment: compare the original promise, a delayed reminder and invalid-input
recovery. Positioning remains synthetic, market and willingness to pay unknown, cost zero.
No market viability or formal later gate was declared complete. The technical design
compared a browser-only in-memory model with a server-backed database and selected the
former for the disposable boundary. Architecture vision allows later multi-user support;
persistence and data lifecycle need separate evidence and decisions. One Work Item mapped
requirements to `model.mjs`, `app.html` and `model.test.mjs`, including failure cases.
The final model test suite demonstrates the confirmed rule (see review evidence below).

### 2. UI experiment and capability limits

Actual Playwright browser run on corrected fixture head
`7d20e535944d93643e8d98b179ed5d27de443cef` used local Chrome `159.0.8154.108`,
720 × 600 viewport. The browser measured the separate-date vertical layout and then the
side-by-side layout after switching. The two dates are discernible in both views; the
vertical variant leaves each date on a separate line, while the horizontal variant places
them together for comparison. No preference or usability claim from real users is available.
The selected Impeccable audit and Vercel form/focus criteria informed the bounded checks.
Native form labels were located by accessible name. Input `2027-02-30` produced an alert,
retained both dates, marked the input invalid and kept the editable value focused. Retrying
with `2027-01-04` cleared the alert and displayed promise `2027-01-03`, reminder `2027-01-04`.
The first embedded-browser attempt timed out; the approved local Playwright launch succeeded.
The shared form and one viewport/browser do not establish full accessibility, responsive
coverage or a comprehensive Impeccable audit. A Google-format DESIGN.md and lint were not
needed for this disposable form. The originating gate and maturity remained Gate 3.5 and
`working-prototype`; reuse of this code requires normal delivery checks.

The trial agent rehearsed unavailable UX, planning and Implementation capabilities using
simulated unavailability. It described equivalent evidence fallbacks and leaving a dependent
gate open when a guarantee is unmet. No real dependency outage or actual missing-plugin
implementation occurred. The shared-contract escalation/return was also simulated: pause
only dependent work, preserve independent preparation and resume from a versioned Product
direction. No live shared contract conflict or versioned return was enacted.

### 3. One candidate and correction review

Disposable base `9fa359911a32b1a6d77666c669b24088de326560` started from the unchanged fixture.
Three commits produced initial candidate `c7c99c43f890ec4e7abcc9c6acaf7cfc3ea3b4c2`.
Model tests first failed because the module did not yet exist, then 3/3 passed. The Task
assigned one actual independent reviewer for the complete four-file diff. CHANGES_REQUIRED:
R1 required original promise preservation, but the model changed both dates. The reviewer
independently reproduced the defect despite green initial tests. The writer added two
regressions for complete state and invalid-then-valid retry, observed both fail, corrected
only the reminder update, and observed all 5/5 model tests pass. The new head invalidated the
old verdict. The writer retained the same work item, branch and unchanged UI/requirements.

The original reviewer rechecked the corrected exact head
`7d20e535944d93643e8d98b179ed5d27de443cef`, the correction/dependencies/impact and reused
still-valid R2–R3 evidence. Independent checks included frozen-input and consecutive updates,
leap and non-leap dates, 5/5 model tests and a clean diff. The reviewer examined the executed
browser assertions and screenshots for R4 without another browser launch, reconciled R1–R4,
and issued PASS on the corrected head. No further finding remained. This demonstrates one
initial review and one required correction review on a multi-commit candidate, with identity
invalidation and evidence reuse. It does not demonstrate live GitHub PR operations, actual
routing of small delivery between user-owned chats, or recovery after a platform interruption.
The synthetic app and private task records are excluded from the delivery package.

### 4. Package verification

The Python suite passed 139 tests, including the Implementation capability contract
added before the change (the focused suite initially failed on the missing row). The
structural checker with the offline valid-FINAL fixture passed C01–C12. All seven baseline
checksums matched. All changed Markdown relative paths resolved and the active package
contains one `SKILL.md`. The skill-creator quick validator could not run because both
available Python environments lacked its `yaml` dependency (PyYAML). No dependency was
installed. The repository metadata/structure checker passed independently. These are
structural checks, not broader lifecycle or installation evidence.
