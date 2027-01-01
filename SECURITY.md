# Security policy

Please do not open a public issue for a security vulnerability. Projects in
[`wiselead-oss`](https://github.com/wiselead-oss) are desktop and mobile utilities that run directly
on users' machines — several of them elevated, modifying files, hardware, or remote SSH sessions —
so a public issue hands out a working exploit before a fix is available.

## How to report

**Preferred:** open a private security advisory on the affected repository via GitHub's
**Security** → **Report a vulnerability** button. It opens a private thread with the maintainers,
keeps the fix attached to the repository, and lets us coordinate a published advisory and CVE if
warranted.

If private vulnerability reporting is not enabled on the repository you're looking at, email
**daraoladapo@outlook.com** with the repository name in the subject line.

Useful details to include:
- What an attacker can achieve (impact)
- Affected repository, version, and OS / platform
- Minimal steps to reproduce

A full proof of concept is welcome but not required — please report early rather than waiting to
polish an exploit.

## What happens next

These projects are maintained on a best-effort volunteer basis, so these timelines are a commitment
of intent rather than a commercial SLA:

- **Acknowledgement:** within 7 days.
- **Triage & fix plan:** once reproduced, we'll confirm severity and target release plan with you.
- **Coordinated disclosure:** we follow a standard **90-day** coordinated disclosure window (shorter
  if a fix ships sooner, or extended by mutual agreement if a fix requires upstream changes).
- **Credit:** we will credit you in the release notes and published advisory unless you prefer to
  remain anonymous.

If you haven't heard back within 14 days, please send a reminder — silence means we're swamped, not
ignoring your report.

## Safe harbor

We consider good-faith security research conducted against `wiselead-oss` software and repositories
to be authorized and welcome. If you make a good-faith effort to avoid privacy violations, data
destruction, or disruption to others, and report findings privately under this policy, we will not
pursue legal action against you.

## What counts

Worth reporting privately:

- Privilege escalation or code execution as another user or as administrator / root.
- File deletion or writes outside documented locations, including via crafted filenames, symlinks,
  junctions, mount points, or configuration values.
- Credential, SSH key, OAuth token, or secret leakage (e.g., plaintext leaks, missed transcript
  redaction, or weakened host-key verification).
- Leaving a machine less secure than it was found (weakened permissions, disabled protections, or
  orphaned elevated scheduled tasks after uninstall).
- Installer or auto-update issues that could fetch, verify, or execute tampered binaries.
- Any secret, API token, or private key committed to any `wiselead-oss` repository (even if it looks
  expired or scoped).

Better filed as a regular issue:

- An app needing administrator rights for a documented OS capability and failing gracefully without
  them.
- Ordinary bugs without an attacker-controlled security boundary (though data-loss and
  stranded-hardware bugs are still triaged first — use the dedicated forms where available).

## Supported versions

The latest release of each project. These are small tools on a rolling release cadence without
long-term maintenance branches, so security fixes ship in the next release.
