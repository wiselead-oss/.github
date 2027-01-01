# Contributing

Org-wide defaults for [`wiselead-oss`](https://github.com/wiselead-oss). A repository with its own
`CONTRIBUTING.md` overrides this file; where the two disagree, the repository wins because it knows
what its own build and safety rules need.

All contributors and maintainers are expected to follow our [Code of Conduct](CODE_OF_CONDUCT.md).
For how decisions are made and how contributors become maintainers, see [GOVERNANCE.md](GOVERNANCE.md).

These are focused tools maintained by a small team (starting with one founding maintainer). That
shapes everything below: the goal is that every pull request either lands cleanly or gets a clear,
respectful answer early — so nobody spends a week building something that was never going to merge.

## Finding something to work on

- Browse [`good first issue`](https://github.com/search?q=org%3Awiselead-oss+label%3A%22good+first+issue%22+is%3Aopen&type=issues)
  and [`help wanted`](https://github.com/search?q=org%3Awiselead-oss+label%3A%22help+wanted%22+is%3Aopen&type=issues)
  across the organization.
- Check the target repository's `README.md` (especially its **Known gaps** or **Platform support**
  section) and open issues.

## Before you write code

For anything beyond a typo, doc fix, or obvious one-line bug fix, **open an issue first**. Not
bureaucracy — several of these tools have deliberate non-features (no paid tier, no telemetry, no
"clean more by upgrading", no bloated suite scope), and it's a bad afternoon for everyone if you
discover that in code review.

If an issue already exists, leave a short comment saying you're picking it up so two people don't
build the same change in parallel.

## The shape of the repos

Most `wiselead-oss` projects follow the same layered .NET layout, so once you've found your way
around one you've found your way around all of them:

```text
src/<Name>.Core/          Platform-agnostic logic. No OS APIs, no UI framework. Unit-tested on all OSes.
src/<Name>.Presentation/  (Where used) UI-framework-agnostic view models and service interfaces.
src/<Name>.App/           Primary .NET MAUI app (Windows, macOS, and/or Android & iOS).
  Platforms/<OS>/         OS-specific APIs (Registry, Recycle Bin, launchctl, WMI, Win32 P/Invoke,
                          Keychain) behind an interface from Core and wired up in DI.
src/<Name>.Desktop/       (Where used) Avalonia front end for Linux, sharing Core & Presentation.
src/<Name>.Platform.*/    (Where used) Dedicated OS helper libraries (e.g. Win32 / Windows).
tests/<Name>.Core.Tests/  xUnit tests against Core.
docs/adr/                 Architecture decision records (where used).
docs/prototype/           Clickable HTML prototype of screens using real design tokens (where used).
DESIGN.md                 The design system (read before touching XAML/AXAML).
global.json               Pins the .NET SDK. Match it rather than bumping it in a feature PR.
```

The dividing line worth internalising: **anything that can in principle be tested on any OS belongs
in `Core`** (or `Presentation`), and anything that touches OS APIs goes in a platform project or
under `Platforms/` behind an interface. That isn't tidiness for its own sake — it's what makes the
logic testable across Linux, Windows, and macOS in CI.

## Local setup

Each repo's `README.md` has exact build and test commands. In general:

- Install the **.NET 10 SDK** matching the repo's `global.json`.
- MAUI projects need platform workloads:
  - Windows: `dotnet workload install maui-windows` (or `maui-windows maccatalyst` when multi-targeting)
  - macOS: `dotnet workload install maui-maccatalyst` (with Xcode matching the pinned workload set)
  - Mobile (e.g. `remote-terminal`): `dotnet workload install maui`
- Build app heads with an explicit `-f <target-framework>`. A plain solution build tries every
  target, including ones your machine has no toolchain for, and fails in ways that look like a code
  problem when they aren't.

## External contributor workflow (forks)

1. **Fork** the repository on GitHub and clone your fork locally.
2. **Branch** off `main` with one topic per branch (e.g. `fix/duplicate-hash-streaming` or
   `docs/linux-build-steps`).
3. **Commit** with present-tense subjects that say what changed and why
   (`Restore the user's brightness on AC instead of a fixed default`), not `fix bug`. History is
   usually squashed on merge, so your PR title is what survives in `git log` — make it clear.
4. **Build and test** locally, and verify warnings are clean (`-warnaserror` is enabled in CI).
   Don't commit binaries, installers, secrets, or anything from `bin/`/`obj/`.
5. **Open a pull request** against `main` and fill in the PR template honestly.

## Pull requests

The one section in the PR template people are tempted to skip is the one that matters most: **say
what you actually ran**, not what you meant to run. "It builds in CI" and "I ran it on a real
machine and watched it work" are different claims, and reviewers can't tell them apart from a diff.

What gets checked in review:

- **Does it undo itself?** These tools touch real machines — deleting files, disabling GPUs,
  switching display modes, managing startup entries, running elevated shells, or modifying desktop
  layers. Anything the app turns off, it turns back on when it exits. Anything user-owned it removes
  goes to the Recycle Bin / Trash. Breaking that contract is the highest-priority bug here.
- **Does the UI follow `DESIGN.md`?** Tokens rather than literal colours and sizes, one accent,
  danger styling reserved for destructive actions, real empty states, honest progress. If the repo
  has a prototype under `docs/prototype/`, the UI should match it.
- **Is OS-specific code behind an interface?** A P/Invoke or UI framework reference in `Core` (or
  `Presentation`) will be sent back.
- **Do paired surfaces stay in step?** Where a tool has both a tray menu and a settings window,
  they're two views of one settings object — keep them in sync.
- **CI green.** All configured platforms pass, with warnings treated as errors. If a new SDK
  introduces an unrelated warning, suppress that specific warning code with a comment explaining why
  rather than weakening `-warnaserror`.

## Reviews and merging

- **External fork PRs** are reviewed and merged manually by a maintainer after CI passes.
- **Same-repo branches** in most repos are evaluated by the shared `pr-guardian` workflow, which
  posts a clear status table on the PR and squash-merges once all checks pass and branch protection
  is satisfied. It deliberately skips fork PRs for security.

## Licensing of contributions

By submitting a pull request or other contribution to any `wiselead-oss` repository, you agree that
your contribution is licensed under that repository's `LICENSE` file (inbound = outbound; no CLA is
required). Project names and icons are governed separately by [TRADEMARKS.md](TRADEMARKS.md).

## Things that will be declined

Better to say it up front than in review:

- Adding a paid tier, licence gate, nag screen, telemetry, analytics, or bundled third-party apps.
- Broadening a tool's scope well past its README — small and sharp is a feature.
- Pulling in a large dependency for something that is twenty lines of `System.IO`.
- Reformatting an entire file alongside an unrelated functional change, burying the diff.
- Dropping or weakening a CI gate or warning check just to get a build green.
