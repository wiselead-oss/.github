# `.github`

Organization-wide defaults, governance, community health files, and shared CI for
[`wiselead-oss`](https://github.com/wiselead-oss) — the open-source home of
[WiseLead Solutions](https://wiselead.solutions).

Nothing here is an end-user application: this repository holds the public organization profile,
fallback issue and pull request templates, shared governance and security policies, starter
workflow templates, and the reusable workflows called by our project repositories.

## Repositories in `wiselead-oss`

| Repository | Status | Platforms | Licence | Description |
| --- | --- | --- | --- | --- |
| [`pc-cleaner`](https://github.com/wiselead-oss/pc-cleaner) | Public · Released | Windows, macOS, Linux *(in progress)* | Apache-2.0 | Free, no-paywall system cleanup utility (junk & dev caches, duplicates, large files, startup manager) |
| [`power-helper`](https://github.com/wiselead-oss/power-helper) | Public · Released | Windows, macOS | MIT | Laptop power manager (Optimus dGPU toggle, live tray battery status, power plans, Lenovo conservation mode, refresh rate & brightness lock) |
| [`remote-terminal`](https://github.com/wiselead-oss/remote-terminal) | Incubating | Windows, macOS, Android, iOS | TBD | Cross-platform .NET MAUI interactive SSH client with keychain storage, host-key verification, and audited admin elevation transcripts |
| [`productive-desktop`](https://github.com/wiselead-oss/productive-desktop) | Incubating | Windows *(macOS planned)* | TBD | Personal productivity dashboard on your desktop wallpaper (calendar, tasks, Slack DMs) with hemisphere-aware seasonal themes |
| [`.github`](https://github.com/wiselead-oss/.github) | Public · Infrastructure | — | Apache-2.0 | Org profile, community health defaults, governance, reusable workflows, and starter templates |

## What's in here

```text
profile/README.md                     Public organization profile shown at github.com/wiselead-oss
.github/PULL_REQUEST_TEMPLATE.md      Org-wide default PR template
.github/ISSUE_TEMPLATE/               Org-wide default issue forms + config
.github/dependabot.yml                Dependabot config for keeping shared Actions up to date
.github/workflows/pr-guardian.yml     Reusable workflow (workflow_call), called by project repos
.github/workflows/validate.yml        CI check that validates YAML/JSON templates in this repo
workflow-templates/                   Starter workflows offered under Actions -> New workflow
CODE_OF_CONDUCT.md                    Contributor Covenant v2.1
CONTRIBUTING.md                       Org-wide contribution guide
GOVERNANCE.md                         Principles, roles, decision-making, and repo lifecycle
LICENSE                               Apache License 2.0 (for this repository's templates & docs)
SECURITY.md                           Vulnerability reporting, safe harbor, and disclosure policy
SUPPORT.md                            Where and how to get help
TRADEMARKS.md                         Org-wide trademark guidelines
```

## How each part reaches the other repos

They work in three different ways, which is worth knowing before wondering why an edit here didn't
show up somewhere:

1. **Community health files and templates are inherited, and a repo's own copy wins.** A public
   repo with its own `CONTRIBUTING.md`, `SECURITY.md`, or `.github/PULL_REQUEST_TEMPLATE.md`
   replaces the one here entirely — GitHub does not merge them. App repos often override the PR
   template and issue forms on purpose so they can ask about the specific way that app could hurt a
   user's machine. The files here are the floor, not the ceiling.

   Watch the sharp edge on `ISSUE_TEMPLATE/config.yml`: a repo that adds its own config to point at
   its own Discussions replaces this one wholesale, contact links included, so the security link
   must be carried across explicitly.

2. **Reusable workflows are called, not inherited.** A repo gets `pr-guardian` by adding a thin
   `.github/workflows/pr-guardian.yml` that calls
   `uses: wiselead-oss/.github/.github/workflows/pr-guardian.yml@main` — GitHub requires the caller
   to declare triggers and `permissions:`. The starter workflow of the same name is that caller,
   ready to commit. Because this repo is public, both public and incubating private repos in the
   org can call it.

3. **Starter workflows are copied once.** Files under `workflow-templates/` appear under
   *Actions → New workflow* for repositories in `wiselead-oss`. They are copied into a repo and
   customised there; later updates here do not automatically reach existing copies.

### Public vs. incubating repositories

GitHub applies `.github` default community health files (`CONTRIBUTING.md`, `SECURITY.md`,
`SUPPORT.md`, `CODE_OF_CONDUCT.md`, and fallback templates) to **public** repositories
automatically. Repositories that start out privately while incubating (such as `remote-terminal`
and `productive-desktop` prior to their first public release) inherit all of these defaults
automatically the moment they are made public. Reusable workflows in `.github/workflows/` work for
all repositories in the organization regardless of visibility.

## Starter workflows

| Template | For |
| --- | --- |
| `.NET desktop CI` | Multi-platform build-and-test for .NET 10 MAUI desktop apps (Ubuntu, Windows, and pinned `xcode-27` macOS) with a single `All platforms green` aggregate check for branch protection. Set the project paths at the top. |
| `.NET desktop release` | Tag-driven Velopack packaging and GitHub Release, including the manifest files the in-app updater reads back. |
| `PR Guardian` | The thin caller for the shared auto-merge and PR status workflow. |

The CI and release templates deliberately use placeholder project paths under `env:` at the top.
They fail immediately until filled in — better than silently building the wrong project.

## Onboarding a new OSS repository

Before flipping an incubating repository public (or creating a new public repo in `wiselead-oss`),
run through this checklist:

- [ ] **Licence**: add a `LICENSE` file (Apache-2.0 or MIT; include `NOTICE` if Apache-2.0).
- [ ] **README**: clear description, platforms supported, honest "Known gaps" section, build/test
  commands, and all links pointing at `wiselead-oss/<repo>` (no stale personal-account links).
- [ ] **Safety & UX**: `DESIGN.md` (for UI apps) and repo-specific issue/PR templates if the app
  modifies system state (files, hardware, credentials, registry).
- [ ] **CI & automation**: add `.github/workflows/ci.yml`, `.github/workflows/pr-guardian.yml`, and
  `.github/dependabot.yml` (for `nuget` and `github-actions`).
- [ ] **Security**: verify no secrets/tokens in git history, enable Private Vulnerability Reporting,
  and ensure any repo-specific `ISSUE_TEMPLATE/config.yml` carries the `SECURITY.md` contact link.
- [ ] **Discoverability**: set GitHub repository description, topics, enable Discussions (if wanted),
  and add the repo to `profile/README.md` and the table above in `wiselead-oss/.github`.
