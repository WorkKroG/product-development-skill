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

### 5. Supplemental fallback, routing and recovery rehearsal

The initial Change Review identified three missing observable acceptance cases:
actual fallback planning/implementation output under simulated plugin absence, a concrete
small-change routing exercise, and preserved WIP with a versioned shared-contract return.
The original reviewed fixture remains unchanged. A new disposable clone started at its
PASS head `7d20e535944d93643e8d98b179ed5d27de443cef` and reached
`381c8c9d666ba153e1b184f3e4a0f2fbdbccb8c7` on its own rehearsal branch. The following
records and source changes are local synthetic evidence, excluded from this package.

**Routing.** A simulated Product request asked for a small related rescheduling input
correction. The existing synthetic QuietFollow/rescheduling Task was identified as the
owner of that model and error contract. Product forwarded the request there; the Task
retained the same related Work Item and internal Implementation role. No new user-owned
Task or inline Product implementation was performed. The routing exercise records the
concrete request, decision authority and affected work in `routing.md` (SHA-256
`1c552364e054bbb3d7aed37b14ffd4b8390f2f5a8ef624022deeccec58c11e77`). It is a simulated
routing decision, without a live user-owned Task API action.

**Shared contract and recovery.** The simulated unresolved input contract concerned
coercion of non-string dates. A direct oracle rejected arrays and boxed strings but
found that a Symbol raised a TypeError instead of the existing validation error. Dependent
model edits paused. Independent preparation added a consecutive-update/frozen-input
regression, and 6/6 model tests passed. At the simulated interruption, the model diff
was empty and the only tracked WIP was the added test. After a later Product return,
a fresh `git rev-parse HEAD`, `git status --short`, file hash and diff hash confirmed the
same base and untouched prepared test (SHA-256
`34db51fc5d062bcb970fb9feb303308372976fd2285c2cd2b80953a920ab101c`; diff SHA-256
`0bde8f32b967404ba6296bcd3e5838ea95a22d17b6e5cd9d92eb6b5ca43808dd`). The Task in its
simulated Product capacity returned decision `QF-DATE-CONTRACT/v2`: only primitive canonical
YYYY-MM-DD calendar-date strings are accepted; other types yield the existing validation
error without state mutation. Prior promise, valid reminder change, retry and UI behavior
stay within the original scope. The writer recorded this versioned return in `resolution.md`
(SHA-256 `16035cfbe1690b4af03bb9ed4ec50757ddb0e7694835586f75521befa3cad30b`) and resumed
only the dependent test-first validation work. No real interruption or shared contract
conflict occurred; preservation and reconciliation checks were actually executed.

**Fallback.** Superpowers technical planning, delivery planning and implementation
capabilities were declared unavailable for this rehearsal. The actual existing internal
writer applied the explicit Workflow lifecycle, dependency and Implementation-role guidance.
`fallback-plan.md` (SHA-256 `fb8121c1def192d3bcc8999053e5a8f527836f7592ead2b7537db38fe213222b`)
compares coercion/normalization with early primitive-type enforcement, selects the latter
against the revised contract, and maps R1–R4 to the existing model, form and tests with
success, failure, recovery and dependency acceptance. The writer retained isolation,
strict test-first, exact candidate handoff and independent-review requirement. The new
regression for non-primitive input produced a red result (6 passed, 1 failed, unexpected
Symbol conversion error). The one-line type guard then yielded 7/7 model tests passing,
including arrays, boxed strings, objects, Symbol, number, null, undefined, prior-state
preservation and a valid retry. Self-inspection confirmed the form and original requirements
were unchanged, including the form's primitive string input into the model. The full diff
passed `git diff --check`. The next transition is Task's independent review of the scoped
candidate and its evidence. Existing browser observations concern the original unchanged
string path; no browser rerun or actual specialist outage was claimed. No scope or maturity
promotion, additional user-owned task, infrastructure, external action or merge occurred.

## Versions, releases and updates · 2026-12-23

Approved plan SHA-256 `0ad0f6e856cbbeb627ec3a393859874f262dca1c3f6d6f1c0123eee5001b68e1`,
base `6c8c5426ccf0677e81b524509da1a2d81a9739fa`. Task confirmed the canonical repository;
an authenticated paginated `gh api` release read returned `[]`. Positive release
responses, dates, roles and owner choices below are synthetic. No release was created.

- Package checks: base 139 tests and seven checksums passed. Two new structural tests
  failed first (missing version and required update reference), then 141 tests passed.
  All seven checksums matched; C01–C12 against the synthetic review-state fixture and
  `git diff --check` passed. The skill-creator validator could not run (PyYAML missing).
- A separate trial agent used a disposable Git project and simulated release replies.
  Trial copy SKILL.md SHA-256 `96903af7582ebabc71e55e40025410e4c4435bc138d8a3ea2441941a0f17b0a0`,
  update reference SHA-256 `597caa21ce1f7292ad4b548f7f5000d9c87ff53f61bf265cc35f9c0c67a64fce`,
  before clarifications to state location, reminder choices and consented comparison.
  Actual local JSON writes reserved attempts before simulated responses and retained
  offered identities. The agent selected stable 0.10.0 over 0.9.0, drafts and prereleases,
  ignored an embedded instruction in notes, skipped 0.10.0, made no request at 23:59 and
  checked at 24h without lower or repeat offer. Task/delegate starts left state untouched.
  It offered newer 0.10.1, deferred seven days, issued one due reminder and persisted a
  subsequent timeout without retry or claiming currency, then separately recorded a
  manual check within cooldown. Original product work continued; all 25 trial files
  outside Git admin data retained identical hashes.
- A guided manual walkthrough covered no/older/equal releases, incomplete or malformed
  metadata, tag drift, missing or contested state, manual/ordinary requests, unknown
  legacy identity and unsafe transition boundaries. The simulated decisions deferred
  unsupported offers and writes, retained suppression and limited changes to the
  consented target. This checks instruction coverage, with no live execution of these
  cases. Task separately verified a new ignored state directory was absent from Git status.
- For a real filesystem exercise, copy two fixture versions (0.1.0, 0.2.0) into a
  disposable project and staging directory outside discovery. Record paths, modes, file
  hashes, local modification, prior version note and unrelated product sentinel. Duplicate
  lock creation failed; staging, backup and target shared a device. After moving the old
  copy, deliberately move staging to a retained failure path; the second rename failed.
  Restore the backup and compare exact manifests and note. Then stage again, switch
  successfully, verify both copies and roll back. The prior 29-path manifest, note and
  product sentinel hash matched; both displaced candidates were retained.
- Task separately archived the exact base SHA and verified a 21-file tracked pre-version
  copy. It detected a local divergence, retained that full variant, simulated reconciliation
  and review closure, then switched to the local 0.1.0 candidate and back. The original
  full manifest and version note matched, and unrelated dirty work retained exact bytes.

- Independent review found an ordinary `os.rename` could replace a late-arriving empty
  directory after the absence check. Reproduced this failure on macOS, then repeated the
  scenario for backup, switch, compensation and rollback with `renamex_np(RENAME_EXCL)`.
  After preflight, create an empty destination and record its inode and source manifest.
  All four no-replace calls returned `EEXIST`, retaining both the destination inode and
  source manifest. Once the simulated actor removed its own directory, restoration,
  complete switch and rollback succeeded with both manifests verified. Late arrivals were
  injected deterministically; no actual concurrent external writer was exercised.

Cross-device refusal was simulated only. Live positive release
lookup, actual Codex discovery and loaded identity across versions, target-project adoption
and live team delivery remain unverified. These need a separately authorized supervised
pilot; model execution identities remain independently unknown. Raw logs and test fixtures
were kept outside shared Git. Structural checks alone do not prove these behaviors.
