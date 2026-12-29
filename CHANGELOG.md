# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Repository documentation standardised to the unified template (root README restructured; plain, simple English; binding README tail). The README disclaimer wording was normalised to the standard toolkit disclaimer (the previous text referred to "this skill", a template copy artifact).
- Generic placeholder domains in the scripts' comment-help placeholder tables changed from `yourdomain.local` to `yourdomain.example.com` (documentation text only; no parameter defaults changed).
- Root README configuration examples now use neutral placeholders (`contoso.com`, `<your-domain>`) instead of `.local` example values.
- Added explicit caution notes next to the guarded one-reboot patterns in `technical-architecture.md` and `Schedule-PostOSD-Enrollment.md`.

### Added

- This CHANGELOG.md and a unified CONTRIBUTING.md.

## [1.0.0]

### Added

- Initial public release of the toolkit: Deployment Wizard (WinPE WPF), SCCM OSD Pre-Staging tool, Post-OSD Enrollment accelerator and scheduler, stale AD computer cleanup, and the OSD deployment report with Graph-based email delivery.
