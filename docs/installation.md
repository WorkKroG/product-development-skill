# Installation

Install only the `skills/product-development-workflow/` directory, including its
references, assets, and metadata. The rest of this repository develops and tests
the skill; it does not belong in your project's skill installation.

This guide describes project-local installation of a published release or a
reviewed commit for supervised testing.
It does not install plugins, change global settings, or migrate your project's
process automatically. End-to-end discovery and adoption still need verification
in your target Codex environment.

## Before you start

- Use Codex with local skill discovery. Full delivery also needs native task
  coordination, internal agents, and independent reviews; check only the
  capabilities needed for your next step.
- The commands use Git and a POSIX shell on macOS or Linux. On Windows, use
  equivalent file-copy operations or a POSIX environment such as WSL.
- Choose the target project and review its existing instructions and unfinished
  work. Do not replace an existing skill or `AGENTS.md` without checking it.
- Check for another `product-development-workflow` installation and the older
  `product-development-cycle`. Do not activate both for the same work.

Codex's documented project-local discovery directory is `.agents/skills/`.
User-level skills can affect multiple projects, so this guide uses project scope.
Duplicate names are not merged. See the official
[local skill discovery documentation](https://developers.openai.com/codex/skills#where-to-save-skills).

## 1. Select an immutable version

Choose a published stable release from [GitHub Releases](https://github.com/WorkKroG/product-development-skill/releases)
when one is available. Verify the release tag resolves to a full commit and the
`metadata.version` string in that commit's skill entry point matches the tag
(for example `v0.1.0` and `"0.1.0"`). Review release notes and migration needs.
For an explicit supervised trial without a release, choose a reviewed full commit
SHA instead. A moving branch name is unsuitable for a reproducible installation.
Record the source, selected tag if any, immutable SHA and expected path in your
existing project setup notes. No release is promised by this candidate.

Clone into a new directory outside your target project. Replace the two example
values below before running the commands:

```sh
pdw_source="/absolute/path/to/new/pdw-source"
pdw_revision="FULL_REVIEWED_COMMIT_SHA"
git clone https://github.com/WorkKroG/product-development-skill.git "$pdw_source"
git -C "$pdw_source" checkout --detach "$pdw_revision"
git -C "$pdw_source" rev-parse HEAD
```

Confirm the printed SHA matches your selection and the checkout succeeded before
continuing. For a release, resolve the local tag with
`git -C "$pdw_source" rev-parse "v0.1.0^{commit}"` (substitute your tag),
confirm the same SHA, and read the selected package version. Keep this source
copy unchanged while testing that version.

## 2. Copy the package into your project

Run from the target project's root in a shell where `pdw_source` still identifies
the checked-out source. The guard refuses to overwrite an existing folder or symlink:

```sh
pdw_destination=".agents/skills/product-development-workflow"
if [ -e "$pdw_destination" ] || [ -L "$pdw_destination" ]; then
  printf '%s\n' "A skill already exists at the destination. Stop and inspect it."
else
  mkdir -p .agents/skills &&
    cp -R "$pdw_source/skills/product-development-workflow" "$pdw_destination"
fi
```

Choose explicitly whether this project-local copy should be committed for the
team or remain local. Installation alone does not authorize a commit or publication.
Do not copy this repository's root `AGENTS.md`, `baseline/`, tests, or development
documents into the target project.

If you want release notifications, agree on one local state location during this
setup and retain it in local setup context. Workflow defaults to Git's per-worktree
admin directory when writable. If unavailable, you may explicitly authorize an
ignored directory for local metadata, for example a new `.pdw-local/` with a
`.gitignore` containing `*`. Create it only if the path is new and no files are
already tracked there; verify `git check-ignore .pdw-local/.gitignore` and the
future state paths before use. Keep it outside discovery and never include it in
shared Git. Choose the location once, without changing permissions or concealing
existing files; manual-only operation is available if local state cannot be used.

## 3. Verify content and discovery

Compare the installed folder with the selected source:

```sh
diff -qr "$pdw_source/skills/product-development-workflow" \
  .agents/skills/product-development-workflow
```

No differences and exit status `0` confirm the copied files match. This comparison
does not prove that a running Codex task loaded them.

Open the target project in Codex. Select the skill using the available skill
picker or mention `$product-development-workflow`. Ask it to report the resolved
skill path and available identity evidence before using it. Confirm the path is
the project-local copy you compared. If loaded identity cannot be established,
record it as unknown rather than treating the selected SHA as runtime proof.

Codex detects local skill changes automatically; restart it if the skill does not
appear. The official [skills guide](https://developers.openai.com/codex/skills)
describes discovery and invocation for the supported clients. Then follow
[your first audit](usage.md#an-existing-project).

## Update, rollback, or remove

### Release checks and onboarding

In the Product conversation, the installed Workflow can check the trusted source
at project start or resume, at most once in a rolling 24-hour period, including
failed attempts. This uses an existing permitted `gh` capability and writable
local state; it skips automatic checks when either is unavailable or the request
is read-only. You can ask Product to check explicitly, or set manual-only policy.
A newer verified release is offered with its SHA, changes, compatibility and
migration risks. Choose the exact update, defer for seven days (one reminder),
or skip that version. A later release may be offered separately. Updates always
need your consent. Failed lookups do not establish that the copy is current.

For example, tell Product: "Check for a newer published Workflow release and
show me the verified version and commit. Do not install anything yet."
For a chosen offer: "Update my project-local Workflow copy to this verified tag
and commit at the next safe task boundary. Preserve the previous copy."

If you installed Workflow before it had `metadata.version`, ask Product for a
manual migration first, using the release and update reference from a verified
source checkout (the installed older copy lacks these instructions). Establish the
prior SHA or compare the full installed folder to trusted historical content before deciding what can be replaced. If
identity remains unknown, agree on a reconciliation first. Treat the older
`product-development-cycle` separately and resolve any competing installations.

### Update and rollback procedure

Use the installed [release and update instructions](../skills/product-development-workflow/references/updates.md)
with Product, or read them from a verified source checkout if the installed copy
is absent. Identify the selected path, current source and local differences.
Confirm the specific candidate and target with the owner and reconcile local edits
and active Task/Review boundaries. A shared, global or linked copy requires an
explicitly authorized scope and permissions. A tracked team copy uses a normal
reviewed change; each teammate must obtain that changed repository.

1. Prepare a separate verified checkout of the confirmed tag commit (or the
   reviewed SHA for supervised testing). Copy the complete package to staging
   outside skill discovery, compare the full tree, and reserve a unique, nonexistent
   backup path outside discovery and shared Git. Verify staging, backup and target
   share a filesystem supporting guarded atomic rename. Record prior manifest,
   paths and version note in coordinated local recovery state before any switch.
2. At the agreed safe boundary, lock the update, reverify source and target and
   rename the installed folder into the backup. Rename staging into the now absent
   original path. For each move, including recovery and rollback, verify atomic
   no-replace semantics or exclusive control of both parent paths throughout.
   An earlier absence check and cooperative lock alone cannot prevent an ordinary
   rename from replacing a late-arriving empty directory. Defer if the guarantee
   is unavailable. Keep the exact backup including local modifications.
   If interrupted, inspect the saved record and actual paths. Restore the verified
   backup when the target path is absent, reconcile a verified completed switch,
   or retain the copies and leave a conflicting path untouched pending resolution.
   Recover the associated prior selection note when the old folder is restored.
3. Check disk equality, then Codex discovery and the actually loaded identity in a
   new/resumed session separately as in [step 3](#3-verify-content-and-discovery).
   Record unknown runtime identity honestly and resume dependent tasks only when
   the selected process is established. Keep the backup for rollback.
4. To roll back, authorize the exact saved identity and repeat the same guarded
   switch and checks, preserving the current copy and restoring the saved folder
   and its associated version note. Restore skill files only, including via a
   reviewed project change for tracked copies. Product code, data and unrelated
   changes remain intact.

To remove the project-local installation, use the same guarded rename to a backup
outside discovery after checking competing installations and obtaining consent.
Restart Codex if necessary. Keep product decisions and unfinished work.

For an old user-level installation, first identify its actual loaded path. Codex
also documents per-path disabling in its
[skill configuration](https://developers.openai.com/codex/skills#enable-or-disable-local-codex-skills).
Do not disable a shared copy without considering other projects that use it.

## Troubleshooting

| Symptom | Check |
|---|---|
| Skill is missing | Confirm the project root and `.agents/skills/product-development-workflow/SKILL.md`; restart Codex if discovery has not refreshed. |
| Competing skill versions or conflicting instructions | Identify the relevant sources and observable versions, honor mandatory rules, and ask the owner to select an eligible copy or specify an update. Record the choice in existing project decisions and reuse it while applicable. Any change to files or settings needs authorization. |
| Skill keeps restarting discovery | Ask it to audit and reuse existing decisions; point to the project's current sources of truth. |
| Task coordination is unavailable | Keep independent read-only work in scope; leave the dependent delivery step blocked rather than inventing tasks or approvals. |
| A command or install is denied | Respect the denial and resolve the required permission; do not switch tools or identities to bypass it. |

## Maintainer release procedure

Prepare the next numeric `metadata.version` in the active skill entry point in a
normal reviewed change. For each authorized release, identify the exact tested,
integrated commit with that version. Check package contents, structural and
applicable behavioral checks, installation/update/rollback evidence, and disclose
what remains unverified. Confirm the trusted host/repository with Product; use
`gh` for GitHub service actions under the project's established permissions.

After separate owner authorization for the exact release and target SHA, create
the matching `vMAJOR.MINOR.PATCH` tag. Resolve the tag to its commit whether
lightweight or annotated and verify it matches the tested SHA and package metadata
before publishing the GitHub Release. Verify the published release is neither
draft nor prerelease. GitHub Releases is the published distribution record. Do
not treat `main`, a tag alone, a draft or an unreviewed developer checkout as a release.
The skill folder at the tagged commit is the installable package; repository
development files are not installation contents. Release notes summarize changes
since the preceding release (or initial contents), documented compatibility and
limitations, migration steps and risks, rollback instructions, and executed
checks. A version number alone makes no compatibility promise. Update the
changelog for the release through the corresponding reviewed change.
