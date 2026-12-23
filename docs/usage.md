# Using Product Development Workflow

[Install and verify one version](installation.md) first. The skill provides
instructions to Codex; it does not create a background service or authorize
actions simply because it is present.

## An existing project

Start with a read-only audit:

```text
$product-development-workflow
Audit this existing project without modifying files. Read its current AGENTS.md,
decisions, product documents, task state, and unfinished work. Reuse valid evidence.
Identify conflicting rules and propose only the process changes needed for one
small next task. Do not restart completed discovery or overwrite existing guidance.
```

Review the proposed next step and genuine conflicts. Agree on a safe point to
adopt the workflow, preserve work in progress, and approve only necessary changes
to existing guidance. Templates are starting points when an artifact is missing,
not files that must replace yours.

For the first trial, choose a low-risk real task with a clear outcome. Agree on
its scope, exclusions, relevant checks, and review. Keep the trial supervised;
installation and a plausible response alone do not demonstrate successful adoption.

## A new product

```text
$product-development-workflow
I want to explore a product that helps [users] solve [problem]. We are at the
idea stage. Identify the most important unknown and recommend the smallest useful
next investigation. Do not implement or purchase anything yet.
```

You do not need a full PRD, production architecture, or detailed financial model
to begin. Depth depends on the current stage and actual risk. The workflow
distinguishes a prototype, MVP, two scaling stages, and mature operation; user
counts alone do not establish capacity.

## What the first response should contain

Expect the current gate, evidence found, missing information or assumptions,
risks, one recommended next action, exit criteria, and the next gate. A gate is
a decision checkpoint. Existing evidence can satisfy it; a new document is not
automatically necessary.

The lifecycle covers context and discovery, a light viability decision before
journey mapping, scope and requirements, proportionate finance, UX and risk,
technical and delivery planning, implementation, verification, release, and learning.
The [lifecycle reference](../skills/product-development-workflow/references/lifecycle.md)
contains detailed criteria if you need them.

## Lifecycle map

The gates run in the following canonical order. Select specialist guidance only when
its capability helps produce the needed evidence. If unavailable, use an explicit
Workflow fallback when it meets the same evidence standard; otherwise keep the
applicable gate open.

| Gate | Relevant skill or capability |
|---|---|
| 0 Context | Workflow inventory and evidence reconciliation |
| 1 Problem | PM / `$problem-framing-canvas` |
| 2 Users | PM / `$jobs-to-be-done`, `$proto-persona` |
| 3 Positioning | PM / `$positioning-workshop` |
| 3.5 Light viability | Finance / bounded experiment decision |
| 4 Journey | PM / `$customer-journey-mapping-workshop` |
| 5 Scope | PM / `$prioritization-advisor`, `$user-story-mapping-workshop` |
| 6 Requirements | PM / `$prd-development`, `$user-story`, `$user-story-splitting` |
| 7 Challenge | Independent challenge, e.g. grill-me or rubric |
| 8 Finance | Finance / proportionate investment assessment |
| 9 UX | `$impeccable` design and critique; Google DESIGN.md when useful |
| 10 Risk | Security and risk assessment |
| 11 Technical plan | Superpowers brainstorming, technical comparison |
| 12 Delivery plan | Superpowers writing-plans, `$roadmap-planning` where relevant; independent PLAN |
| 13 Implementation | Superpowers implementer guidance; independent Change Review |
| 14 Verification | Tests, browser evidence, applicable Impeccable audit and Vercel web guidelines; FINAL for integrated delivery |
| 15 Release | Release, recovery and operations capability |
| 16 Learn | Product measurement and feedback |

**Cross-gate options** · Grilling for material decisions or at the owner’s request,
Domain Modeling and Grill with Docs for ambiguous behavior, and a bounded Prototype
for one open question. The prototype returns its findings to the originating gate.

**Maturity** · working prototype → MVP → scale 1 → scale 2 → mature operation.
Each stage has its own evidence depth; a prototype experiment does not promote maturity.

**Across all roles** · MAN editorial review, skill selection and evidence continuity.
There is no requirement to install every listed specialist. Workflow retains approvals,
dispatch and independent reviews. See [capability boundaries](../skills/product-development-workflow/references/dependencies.md).

## Where work and decisions happen

| Role | Responsibility | Where you participate |
|---|---|---|
| Product coordinator | Project direction, shared architecture, dependencies, and cross-task decisions | Agree on project-wide priorities and material changes. |
| Task coordinator | One approved module or bounded delivery scope | Discuss its plan, local requirements, feedback, and acceptance here. |
| Internal agents | Separate PLAN, Implementation, Change Review, and FINAL sessions with bounded inputs | The Task coordinator manages these; you should not relay routine messages. |

A new user-owned task requires your authorization and native platform support.
Internal agents and user-owned tasks are different execution types. Reviewers
receive requirements and the exact candidate independently of the author's
conversation. Changes after review require a fresh verdict on the new candidate. One coherent delivery
gets one initial Change Review and one PR; Product delegates even small related changes
to the responsible Task. Corrections stay there, retaining verified unaffected evidence.

Task coordinators report only meaningful transitions upward: `ACTIVE`,
`ESCALATION_REQUIRED`, `READY_FOR_INTEGRATION`, `DONE`, or `CANCELLED`, with a short
reason and evidence pointer. Local decisions stay in the Task; changes affecting
shared architecture, scope, dependencies, or material cost/risk/schedule go to
Product. Native capability availability is checked, not assumed.

## Workflow release notifications

At active project start or resume, Product can check published releases at most
once per rolling 24 hours, when existing access and reliable local state permit.
It offers a verified newer release once, with its commit, material changes and
compatibility or migration limitations. Choose to update the selected copy,
defer for seven days (one eligible reminder), or skip that release. A newer
version can still be offered. Ask Product for a manual check or manual-only
policy whenever needed. Task coordinators and internal roles do not run automatic
checks. Existing work continues if a check cannot run.

Updating the workflow requires your consent and a safe boundary for active tasks.
Product preserves the previous package and verifies disk, discovery and loaded
identity separately. See [installation and recovery](installation.md#update-rollback-or-remove)
for legacy copies, a supervised SHA installation, and rollback.

## Writing and model defaults

If relevant global, project-local or bundled skill instructions genuinely conflict or different versions compete for the same work,
Codex should explain the sources, versions and practical differences and ask you to
choose an eligible copy or specify an update. Mandatory higher-priority instructions
still apply. Identical instructions and unrelated installed alternatives need no choice.
Codex records your decision in an existing authorized project location and reuses it
across chats and roles. If it cannot save the decision, it should explain that limit.
Only affected work waits for a decision. A choice is revisited if it no longer applies,
a meaningful change is observed, or you request it. Changing skill files separately
requires authorization and write permission.

While the workflow is active, each role uses the selected MAN guide before sending
a message or saving text. The package includes a default
[MAN guide](../skills/product-development-workflow/references/man/guide.md).
Russian prose gets the full editorial check. In other languages, the editor follows local usage, keeps the author's
voice and removes unsupported claims. Code, quotations and data stay intact. Ask for an
editorial audit if you want to see the findings. No separate installation is needed.

The [role table](../skills/product-development-workflow/assets/role-prompts.md)
sets the starting model and reasoning effort. On a new assignment, the coordinator
selects the newest compatible version available in that family at the same effort.
If the newest version lacks that effort, the coordinator picks the newest one
that supports it, down to the starting version. To keep a specific version,
pin it in your project instructions. If no eligible model is available, only
the affected role waits. Existing chats keep their settings.
See the [selection rules](../skills/product-development-workflow/references/codex-runtime.md#model-selection-and-records).

## Resume without restarting

```text
$product-development-workflow
Resume from the current repository, task, and review state. Preserve unfinished
work, reconcile stale status notes with fresh evidence, and do not replay completed
steps. Report any skill-version ambiguity and recommend one next action.
```

Keep consequential decisions and evidence pointers in the project's existing
artifacts so a resumed task does not depend only on conversation history. Do not
build a second Issue/PR status database in documents.

## Your control and the workflow's limits

- Routine technical decisions stay inside an approved task. Changed scope,
  material risks, spending, installation, publication, and other external actions
  still need their applicable authorization. Merge and release remain human decisions.
- Supporting process should help the current deliverable. After two consecutive
  correction/review cycles without a new accepted result, the coordinator must
  reassess; that is not permission to waive safety or independent review.
- Missing specialist or native capabilities should be disclosed. A requested model
  is not proof of the model actually used; unknown runtime identity stays unknown.
- The skill does not guarantee unattended operation, production readiness, or a
  particular amount of context remaining. A passing structural check is not proof
  of correct end-to-end behavior.

During your trial, record what you asked, the selected skill version, the observable
result, and concrete failures in existing task notes. Do not publish private
project content as feedback without permission. See the
[validation limits](development/validation.md) for what has and has not been tested.
