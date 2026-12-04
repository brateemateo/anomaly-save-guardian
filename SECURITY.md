# Security Policy

## Scope & safety model

Anomaly Save Guardian runs locally on your PC using built-in Windows
PowerShell / .NET. It has **no network features**, no telemetry, and no external
dependencies.

By design:

- Your original save files are only ever **read and copied** — never modified,
  moved, renamed, or deleted during automatic backup.
- Restore is guided and confirmation-based. It copies restored files into the
  configured save folder and first creates a safety backup under the configured
  backup folder. If the safety backup fails, restore stops before copying files
  into the live save folder.
- Backup files are never modified or deleted during restore. Zip restore points
  are validated and extracted to a temporary folder first so unsafe paths are
  blocked before anything is copied into the live save folder.
- Rolling and milestone retention scan the top level of their configured folders
  for backup filenames. Use distinct folders for live saves, rolling backups and
  milestones, and reserve the pre-restore safety backup folder for restore
  safety copies. The app also cleans up files written during a failed plain-copy
  backup and temporary files used for ZIP restore.
- Your personal config (`stalker-gamma-backup-config.json`) stays on your
  machine and is git-ignored.

## Supported versions

The latest release receives fixes. Older versions are not maintained.

| Version | Supported |
|---|---|
| v1.0.0 | Yes |

## Reporting a vulnerability

If you find a security issue (for example, a path-handling bug that could cause
the tool to write or delete outside the backup folder):

1. **Do not** open a public issue with exploit details.
2. Use GitHub's **"Report a vulnerability"** (Security → Advisories) on the
   repository, or contact the maintainer privately.
3. Please include: what you observed, steps to reproduce, your Windows /
   PowerShell version, and the relevant config (with personal paths removed).

You'll get an acknowledgement as soon as possible. Thanks for helping keep
fellow stalkers' saves safe.
