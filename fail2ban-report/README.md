# fail2ban-report — README

Per-server Fail2Ban mail digest (every 20 minutes) and AI-analysed report (every 6 hours), driven
from the local machine. Repo: [TituxMetal/fail2ban-report](https://github.com/TituxMetal/fail2ban-report).
The project's own `docs/` carries the ADRs and the deployment runbook; this file freezes the
original objective and keeps a dated scorecard.

## Definition of done (frozen — the original idea: a local Fail2Ban reporting service)

- [x] Collect Fail2Ban events from the remote servers and freeze a Collection per due Report window
- [x] Per-server mail digests every 20 minutes, staggered per host, with cursor and State
- [x] AI-analysed French Report every 6 hours, drafted from the frozen Collection through the
      DeepSeek API called directly (the model is given no tools)
- [x] Degraded report on failure — the Collection and the failure reason are written to the normal
      path, the run exits non-zero, the systemd unit fails and the operator is notified (desktop
      notification)
- [x] Install / uninstall subcommand — compiles the binary into `~/bin`, writes the systemd user
      service and timer units, bootstraps a config skeleton, leaves config/State/data on uninstall;
      refuses an invalid config and disables an already-enabled timer
- [x] Unit tests + bundled `bun run check` + build

## Scorecard (dated, may evolve)

- Complexity: 6/10 — several moving parts (SSH collection, per-host digests, cursors/State, timed
  windows, DeepSeek drafting without tools, systemd user units) in a single Bun/TypeScript CLI.
- Completion: 100% — every original objective is met; the service runs locally from the compiled
  `~/bin` binary and the shipped systemd user units.
- Status: ✅ Shipped — built Dec 17 → Dec 23, 2026; 131 commits, 19 PRs, 18 issues closed.
- Personal note: the report format follows the degraded-report pattern proven on
  `weekly-work-report`, with install/uninstall as a first-class CLI surface.

_Last updated: 2026-12-27_
