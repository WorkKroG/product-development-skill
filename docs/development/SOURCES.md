# Sources and provenance

Prepared 2026-09-05; adapted for this public repository on 2026-09-06.
This is a public summary. The owner's original transfer package, including private immutable
source references, is retained locally in ignored `.local-handoff/` and is not a repository dependency.
Observations below are historical reports, not independently reproducible public runtime evidence.

## S1. Original product-development-cycle

The owner's existing seven-file skill is preserved unchanged under
[baseline/product-development-cycle](../../baseline/product-development-cycle/SKILL.md).
[BASELINE.sha256](../../BASELINE.sha256) identifies each file. The first local bootstrap commit preserves
this snapshot; it does not reconstruct earlier history. Ownership/licensing of redistributed
materials must be established before public distribution; do not invent a license.

## S2. Prior product delivery process

The owner's previous product project supplied experience with coordinator roles, work items,
independent review, exact-head evidence, handoff prompts and mechanical documentation checks.
Nine historical process/checker files are retained in the local private source package.
No private repository URLs, source content, task IDs or commit references are required to use
the public specification. The snapshot establishes historical context, not current project state.

## S3. Owner decisions and observed coordination

The owner accepted the role hierarchy, native model matrix, manual merge, automatic transfer of
results and main-coordinator product approvals. Routine implementation does not require deep
technical owner approval. Delivery modules and lifecycle readiness gates are different concepts.
An observed platform denial of forwarded approval motivated explicit separation of scope mandate,
account access and platform permission. Handoff/monitoring acknowledgement was observed in the
source project; uninterrupted autonomous operation in every Codex environment was not proven.

## S4. Independent plan review in the source project

A historical independent review caught duplicate accepted work, omitted permission requirements,
unnecessary status changes and inaccurate behavior descriptions. The reviewed plan and evidence
remain in the private provenance package. This motivates review against actual requirements and
code, but does not prove whole-module FINAL or the future harness's end-to-end behavior.

## S5. Skill format and runtime constraints

The local skill-creator and [Build skills](https://learn.chatgpt.com/docs/build-skills) were read
2026-09-05. They informed the SKILL.md/references/assets/scripts structure, version identity and
installation checks. The future installer must verify actual discovery in the target environment.
Native task/message/wait/automation/model fields were available in the source desktop context;
availability in other clients and versions must be checked, not assumed.

## S6. Staged architecture

On 2026-09-06 the owner accepted early planning for future loads, staged architectural
implementation and reconsideration before scaling. Five stages and the 10/100-thousand-user
milestones are project conventions, not universal capacity standards. Prototype code may be
discarded without making a rewrite mandatory; preserve validated knowledge and necessary data.

Primary sources used in that discussion:

- [GOV.UK alpha](https://www.gov.uk/service-manual/agile-delivery/how-the-alpha-phase-works).
- [GOV.UK beta](https://www.gov.uk/service-manual/agile-delivery/how-the-beta-phase-works).
- [Fowler, Monolith First](https://martinfowler.com/bliki/MonolithFirst.html).
- [Google SRE, Implementing SLOs](https://sre.google/workbook/implementing-slos/).

## S7. Light viability before Journey

On 2026-09-06 the owner requested a short market, competition and economics estimate between
Positioning and Journey for deciding whether and how to proceed. The original skill's heavier
early Gate 4.5 overlaps this purpose. The specification replaces it with light Gate 3.5 and
retains Gate 8 for investment-proportionate refinement, reusing existing research.
The installed skill and historical baseline remain unchanged.

## S8. MAN (My Anti-Neuroslop)

The [bundled guide](../../skills/product-development-workflow/references/man/guide.md)
and four Russian reference files come from
[crruton/MAN at 3a81273](https://github.com/crruton/MAN/tree/3a81273dcdb0f19804cea5a5a94890c7c74b3cf9/skills/anti-neuroslop).
The upstream `SKILL.md` is named `guide.md` here to keep one workflow entry point.
The files retain their original contents and relative paths to the references.
The [MIT license](../../skills/product-development-workflow/references/man/LICENSE)
and copyright notice by Andrei Nosov accompany them in the installable folder.
The workflow supplies the default editing behavior. Upstream installers and client
metadata are excluded.

## S9. Decision, prototype and engineering guidance · December 2026

- Matt Pocock, [skills at 6634aff](https://github.com/mattpocock/skills/tree/6634aff3416b6cd9cc6ac825ab68349096ff35eb), MIT. The original Grilling `SKILL.md` is distributed unchanged as [guide.md](../../skills/product-development-workflow/references/grilling/guide.md) with its [MIT notice](../../skills/product-development-workflow/references/grilling/LICENSE). Domain Modeling, Grill with Docs and Prototype inform the adapted lifecycle guidance; their text and client metadata are not bundled.
- Jesse Vincent and Superpowers contributors, [Superpowers 7.1.0](https://github.com/obra/superpowers/tree/522986dabe61efd8bee711a6ffe30df679cf6195), MIT. The locally available 7.1.0 brainstorming, writing-plans and implementer prompt inform Gates 11–13 and existing role briefs. Workflow adapts the engineering guidance and retains its own topology and review policy. No upstream files are bundled.
- Impeccable by Paul Bakaus, [upstream repository](https://github.com/pbakaus/impeccable) (Apache-2.0 at `55f7edda71f07aabab7855a65166841a25442dfe`). The locally observed skill is 4.0.4, `SKILL.md` SHA-256 `a1ea82ce80f4db6f53757a84fc37b639fdc2354ca25e54a30ab6d45dcf944628`, audit reference SHA-256 `910461b1c1f8216155165955c860a884a1e2f557cb38f21ef512ea90ef6503c2`. Its upstream version equivalence was not established; use installed design and audit guidance conditionally. No files are bundled.
- Google Labs, [DESIGN.md format](https://github.com/google-labs-code/design.md/tree/326ec860e51fce0241ce4d750df0fe880a374759), Apache-2.0. Consulted the README format (structured tokens and rationale) and optional lint. No files are bundled.
- Vercel Labs, [Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines/blob/434b7f91364665f2f733b310ec54809bf8f37937/command.md), MIT. Selected label association, focus visibility and form error/recovery criteria for the browser rehearsal. No files are bundled.

Source and license reads used authenticated `gh` against `github.com`; the existing installed
Superpowers and Impeccable capabilities were inspected without installation or update.

## Limits

The observations above describe the original transfer, not the current validation state.
See [the validation summary](validation.md) for subsequent bounded synthetic results and
remaining limits. They do not establish full lifecycle, production release, or
clean-environment installation readiness.
