# WiseLead Open Source

Free, open-source utilities from [WiseLead Solutions](https://wiselead.solutions) ([`wiselead-solutions`](https://github.com/wiselead-solutions)).  
No paywalls, no trial limits, no telemetry, no upsells.

## Projects

| Project | Platforms | Licence | What it does |
| --- | --- | --- | --- |
| **[PC Cleaner](https://github.com/wiselead-oss/pc-cleaner)** · [Releases](https://github.com/wiselead-oss/pc-cleaner/releases) | Windows, macOS, Linux *(in progress)* | Apache-2.0 | Free, no-paywall system cleanup utility: drive capacity dashboard, junk & developer cache cleanup, duplicate/large-file finder, and startup manager. Cloud-drive files are marked Cloud only and never deleted; user files always go to the Recycle Bin / Trash. |
| **[Power Helper](https://github.com/wiselead-oss/power-helper)** · [Releases](https://github.com/wiselead-oss/power-helper/releases) | Windows, macOS | MIT | Lightweight laptop power manager: hard-disables NVIDIA Optimus dGPUs on battery, shows live battery status on the tray icon, matches power plans, toggles Lenovo battery conservation mode, and caps refresh rate & brightness on battery — restoring everything on exit. |

### In development

These projects are being built in `wiselead-oss` and do not have public releases yet:

| Project | Platforms | What it does |
| --- | --- | --- |
| **[Remote Terminal](https://github.com/wiselead-oss/remote-terminal)** | Windows, macOS, Android, iOS | Cross-platform .NET MAUI interactive SSH client with OS keychain credential storage, host-key fingerprint verification, a mobile key bar, command history, and audited uid-0 admin elevation transcripts. |
| **[Productive Desktop](https://github.com/wiselead-oss/productive-desktop)** | Windows *(macOS planned)* | Personal dashboard rendered on your desktop wallpaper (Win32 WorkerW / click-through desktop mode) showing today's calendar, open tasks, and unread Slack DMs, with monthly hemisphere-aware seasonal themes. |

## Our principles

- **Free and complete.** Every feature in every repository works out of the box — no "pro" tier, no licence keys, no nag screens, and no analytics phoning home.
- **Safe and reversible by default.** Anything an app turns off gets turned back on when it exits. Nothing user-owned is hard-deleted without clear confirmation and recovery via Recycle Bin / Trash.
- **Honest UX.** Unavailable hardware capabilities say why instead of silently doing nothing; progress indicators reflect real work; light and dark themes follow your OS.
- **Testable architecture.** Platform-agnostic logic lives in plain `.NET` `Core` libraries tested across Windows, macOS, and Linux, with OS-specific APIs isolated behind interfaces.

## Getting involved

Contributions are welcome — bug reports, hardware compatibility notes, documentation fixes, design feedback, and pull requests.

- **Browse starter tasks:** [Good first issues](https://github.com/search?q=org%3Awiselead-oss+label%3A%22good+first+issue%22+is%3Aopen&type=issues) · [Help wanted](https://github.com/search?q=org%3Awiselead-oss+label%3A%22help+wanted%22+is%3Aopen&type=issues) · [All open issues](https://github.com/search?q=org%3Awiselead-oss+is%3Aopen+is%3Aissue&type=issues)
- **Before writing code:** Open an issue before a large change so we can agree on the shape of it first. Read [CONTRIBUTING.md](https://github.com/wiselead-oss/.github/blob/main/CONTRIBUTING.md).
- **Need help or have a question?** See [SUPPORT.md](https://github.com/wiselead-oss/.github/blob/main/SUPPORT.md).
- **Community & governance:** All spaces follow our [Code of Conduct](https://github.com/wiselead-oss/.github/blob/main/CODE_OF_CONDUCT.md) and [Governance](https://github.com/wiselead-oss/.github/blob/main/GOVERNANCE.md).
- **Found a vulnerability?** Read [SECURITY.md](https://github.com/wiselead-oss/.github/blob/main/SECURITY.md) first, and please do not open a public issue.

## Licensing & trademarks

Each project carries its own OSI-approved open-source licence in its repository (contributions follow inbound = outbound licensing; no CLA required). The WiseLead name, project names, and icons are not covered by code licences — see [TRADEMARKS.md](https://github.com/wiselead-oss/.github/blob/main/TRADEMARKS.md).
