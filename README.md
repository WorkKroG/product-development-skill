# Product Development Workflow

A Codex skill for moving a digital product from an idea or existing codebase to
its next useful, verified result. Identify what is already known, decide what
needs attention next, and coordinate implementation and independent review
without repeating completed work.

**Unreleased candidate — experimental, for supervised testing.** This is
an instruction-based workflow, not an autonomous project-management service.

## How it works

Start with a product idea or ask Codex to audit an existing project. Workflow
identifies the current decision checkpoint (gate), reuses accepted decisions and
valid evidence, and recommends the next action with its exit criteria. The depth
of work depends on maturity, from a working prototype through MVP and two scaling
stages to mature operation, and on the actual risk.

| Lifecycle | Skills and capabilities that can help | What you get |
|---|---|---|
| 0–3 Context, problem, users, positioning | Workflow audit, Problem Framing Canvas, Jobs to Be Done, Proto Persona, Positioning Workshop | A product context, user problem and proposed value grounded in available evidence |
| 3.5 Light viability | Finance, bounded experiments | A decision to proceed, experiment, change direction or stop, with an approximate budget |
| 4–8 Journey, scope, requirements, challenge, finance | Customer Journey Mapping, Prioritization, User Story Mapping, PRD Development, independent challenge, finance | A chosen product slice, testable requirements, challenged assumptions and an assessment of the proposed investment |
| 9–10 UX, risk | Impeccable for design and critique, Google `DESIGN.md` when a durable design contract helps, security assessment | Flows and error states, applicable accessibility and risk requirements |
| 11–12 Technical and delivery plans | Superpowers brainstorming and writing-plans, Roadmap Planning where relevant | Architecture tradeoffs, an independently reviewed plan and testable Work Items |
| 13–14 Implementation and verification | Superpowers implementer guidance, tests, independent review, applicable Impeccable audit and Vercel web guidelines for remaining interface gaps (labels, focus, errors, state visibility) | An exact candidate with behavioral evidence, including browser checks for affected UI |
| 15–16 Release and learn | Release and operations capabilities, product measurement | An authorized rollout with recovery and monitoring in place, followed by feedback that informs the next decision |

See the [full lifecycle map](docs/usage.md#lifecycle-map) for individual gates and
associated skills. Each applicable gate needs evidence for its decision; an
existing artifact can supply that evidence. Detail the nearest deliverable and
reassess unproductive correction loops. Select specialist skills only when the
current gate needs them. The agent instructions live in [SKILL.md](skills/product-development-workflow/SKILL.md).
You do not need to read the development specification to use the skill.

At any gate, you can use the bundled Grilling interview to resolve a material
open decision. Domain Modeling and Grill with Docs help settle ambiguous domain
terms and behavior using existing documents and code. A bounded Prototype tests
one unresolved question and returns observations to the originating gate.
Every role applies the selected MAN (My Anti-Neuroslop) editorial guide before
sending messages or saving text, including documents and UI copy. The package
includes a default MAN guide. The workflow retains your applicable choices when
relevant skill instructions conflict.

### Where you work with Codex

- **Product conversation.** Discuss project direction, priorities, shared
  architecture and dependencies with the Product coordinator. Product delegates
  approved modules to their responsible Task conversations. Creating a new
  user-owned Task requires your authorization.
- **Task conversation.** Work directly with the Task coordinator on one approved
  module, its plan, local requirements, implementation feedback and acceptance.
  The Task coordinator escalates material project-wide changes to Product.

Where native task and subagent capabilities are available, separate internal agents
under Task handle **PLAN** (independent plan review),
**Implementation** (build and test), **Change Review** (independent review of the
exact candidate), and **FINAL** (independent verification of the integrated
module on current `main` after manual merge). Each coherent Work Item gets one
initial Change Review of the complete change and one pull request. Pre-merge
corrections stay in the same Work Item and branch. The corrected candidate is
reviewed again.

You approve product decisions and task scope in the responsible conversation.
Installing the skill does not authorize project edits, spending, publication,
merge or release. Merge and release remain separate human decisions.

### Example — rescheduling a reminder in QuietFollow

1. You ask Task to add a way to reschedule a follow-up reminder. Grilling clarifies
   whether this changes the promised due date or only the private reminder date.
2. You accept a rule. The original promise stays fixed, a valid input updates only
   the reminder, and an invalid input preserves both dates. A retry starts from
   the last saved reminder.
3. An Implementation agent builds the feature against the accepted rule. An
   independent Change Review discovers that both dates change despite passing
   initial tests. The Implementation agent adds regression tests, fixes the update
   and submits the corrected Work Item for review. Browser checks cover error
   feedback and a valid retry.
4. In a live delivery, you would review and manually merge the accepted pull
   request. FINAL would verify the integrated module on `main`.

The first three steps draw on a [synthetic QuietFollow rehearsal](docs/development/validation.md#workflow-integration-rehearsal--2026-12-22)
with simulated owner decisions, a disposable prototype and executed implementation,
review and browser checks. The rehearsal did not include a live merge, deployment
or installation of Workflow in a real project.

## Get started

1. Follow the [installation guide](docs/installation.md) to install a pinned copy
   of `skills/product-development-workflow/` into your chosen project.
2. Open that project in Codex and verify that the expected skill is available.
3. Start a Product conversation in Codex and invoke the skill. For an existing
   project, begin with a read-only audit before authorizing changes:

```text
$product-development-workflow
Inspect this existing project without changing files. Identify its current
stage, reusable decisions and evidence, and any conflicts with this workflow.
Recommend one bounded next step. Do not restart discovery or overwrite AGENTS.md.
```

For a new product idea, use the same Product conversation with a different prompt:

```text
$product-development-workflow
I want to help freelancers keep track of promised follow-ups. We are at the
idea stage. Identify the most important unknown and recommend the smallest
useful investigation. Do not implement or purchase anything yet.
```

For more on starting a product, ongoing development and resuming interrupted
work, see the [usage guide](docs/usage.md).

## Releases and updates

Workflow's package version is recorded in its `SKILL.md`. Published releases,
when available, are identified by matching version tags in
[GitHub Releases](https://github.com/WorkKroG/product-development-skill/releases).
Install a verified release commit or pin a reviewed SHA for supervised testing.
Product can notify you of newer verified releases at project start or resume,
subject to local permissions and a daily rolling check. You may update with
explicit consent, defer, skip that version, or request manual-only checks.
The [installation guide](docs/installation.md#update-rollback-or-remove) covers
safe switching, legacy onboarding and rollback.

## Requirements and known limitations

The current workflow targets Codex. Full coordination depends on native task,
subagent, messaging, and review capabilities; availability must be checked in
your environment. Missing capabilities must be disclosed, not simulated.
Specialist tools are needed only for the stage that actually requires them.
For new roles, the workflow selects the latest compatible model in the assigned
family at the specified reasoning effort. See [writing and model defaults](docs/usage.md#writing-and-model-defaults).

A bounded synthetic pilot exercised selected workflow behaviors. It did not
prove live cross-task routing, production readiness, or end-to-end installation,
upgrade, and rollback in another project. Start with a supervised, low-risk task;
see the [validation summary](docs/development/validation.md) for the exact limits.

## For contributors

[Development documentation](docs/development/README.md) contains the specification,
project decisions, historical plans, provenance, and verification instructions.
[CHANGELOG.md](CHANGELOG.md) summarizes the current candidate.

This skill evolved from `product-development-cycle`. The historical `baseline/`
is not the package to install. See [sources and provenance](docs/development/SOURCES.md)
for the original materials and redistribution boundaries; no license is inferred
from the repository being public.
