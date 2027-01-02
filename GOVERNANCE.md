# Governance

This document describes how projects under [`wiselead-oss`](https://github.com/wiselead-oss) are
run, how decisions get made, and how contributors earn commit and maintainer rights.

These are small, focused open-source tools, not a foundation with committees. Governance here is
deliberately lightweight: clear enough that an outside contributor knows where they stand, without
inventing bureaucracy we don't need.

## Guiding principles

Every repository in `wiselead-oss` shares the same baseline commitments:

1. **Free and complete.** No paywalls, no trial limits, no "pro" tier, no nagware, no bundled
   adware, and no telemetry or analytics phoning home.
2. **Safe and reversible by default.** Tools that touch a user's machine — files, registry keys,
   devices, display settings, startup entries, credentials — explain what they will do before doing
   it, restore state on exit, and send user files to the Recycle Bin / Trash rather than hard-deleting
   them.
3. **Small on purpose.** Each tool solves one clear problem well rather than growing into a bloated
   suite.
4. **Open in the open.** Roadmaps, design trade-offs, known gaps, and platform limitations are
   tracked publicly in each repository's issues, ADRs, and README.
5. **Permissive open source.** Projects use OSI-approved permissive licences (typically Apache
   License 2.0 or MIT).

## Roles

### Users
Anyone who installs, runs, or evaluates a `wiselead-oss` tool. Users shape the projects through bug
reports, hardware compatibility reports, documentation feedback, and Discussions.

### Contributors
Anyone who submits an issue, pull request, documentation improvement, design review, or helpful
triage comment. All contributions are welcomed under the [Code of Conduct](CODE_OF_CONDUCT.md) and
[Contributing Guide](CONTRIBUTING.md).

### Triagers
Contributors who consistently help reproduce bugs, label issues, answer questions in Discussions,
and review pull requests. Triagers may be granted the GitHub **Triage** role on one or more
repositories.

### Maintainers
Maintainers own the technical health of a repository: reviewing and merging pull requests, cutting
releases, responding to security reports, and keeping CI and documentation honest.

Current founding maintainer:
- **Dara Oladapo** ([@DaraOladapo](https://github.com/DaraOladapo)) — Organization Owner &
  Maintainer

### Becoming a maintainer
Maintainer access is earned through a track record of thoughtful, reliable contributions to a
repository — typically several non-trivial merged pull requests, constructive code reviews or issue
triage, and demonstrated alignment with the repository's safety and design standards. Existing
maintainers invite new maintainers by consensus; there is no formal application form.

### Stepping down
Maintainers who need a break or move on can step down at any time with no obligation. Inactive
maintainers (no activity for 12 months with no response to a check-in) may be moved to emeritus
status and have write permissions removed purely as good security hygiene — never as a slight, and
they are always welcome back.

## Decision-making

- **Routine changes** (bug fixes, tests, docs, small polish): decided in the pull request by a
  maintainer.
- **New features, UX changes, and breaking changes**: discussed in a public issue (or ADR under
  `docs/adr/`) first so the scope and trade-offs are agreed before implementation.
- **Lazy consensus**: for non-controversial proposals in a repository with multiple maintainers, if
  no maintainer objects after a reasonable window (typically 5 working days), the proposal proceeds.
- **Tie-breaking**: while `wiselead-oss` has a small maintainer group, the Organization Owner holds
  the tie-breaking vote if consensus cannot be reached, and will write down the reasoning publicly
  on the issue.

## Licensing of contributions

Unless a repository explicitly states otherwise, every repository follows the **inbound = outbound**
model: contributions submitted to a repository are licensed under that repository's own `LICENSE`
file. No Contributor License Agreement (CLA) is required.

## Repository lifecycle

- **Incubating**: new tools may start privately while the initial architecture, security model, and
  licencing are being put in place, then flip public once they have a `LICENSE`, a clear `README`,
  working CI, and no hardcoded personal links or secrets.
- **Active**: public repository with working CI, clear issue templates, and periodic releases.
- **Archived**: if a project is superseded or no longer maintained, we will mark the README clearly,
  link to any successor or fork, and archive the repository on GitHub rather than deleting it.

## Changes to governance

Changes to this document are proposed via pull request to [`wiselead-oss/.github`](https://github.com/wiselead-oss/.github)
so the community can review and comment before they merge.
