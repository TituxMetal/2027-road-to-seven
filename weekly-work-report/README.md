# weekly-work-report — README

A personal weekly service: every week, a GitHub activity report written in French — it collects its
own material from GitHub, then hands it to a model allowed to do nothing but write prose.
Repo: [TituxMetal/weekly-work-report](https://github.com/TituxMetal/weekly-work-report). Product
vocabulary lives in the repo's `CONTEXT.md`, decisions in its ADRs; this file freezes the original
objective and keeps a dated scorecard.

## Definition of done (frozen — the original idea: port `githubReport` to Bun/TypeScript)

- [x] Collect a Period's GitHub activity in Bun/TypeScript — repositories discovered per run
      (exclusion list only), commits with patches, pull requests and issues
- [x] Keep the Collection on disk as a reusable artefact, and re-draft a Report from it without
      re-collecting
- [x] Draft the French Report through the DeepSeek API called directly, the model given no tools
- [x] Guaranteed Report structure; an oversized run fails before paying; a failed run leaves a
      Degraded report, a desktop alert and exits non-zero
- [x] Install, schedule and fingerprint the service — Sunday 20:00 timer, install into `~/bin`,
      dedicated drafting key in a service environment file (mode 600)
- [x] Four timestamped outputs kept at their existing paths and names

## Scorecard (dated, may evolve)

- Complexity: 6/10 — collection, artefact reuse, bounded drafting call, degraded-report path,
  systemd user scheduling, key handling.
- Completion: ~85% — the service is live (Sunday 20:00 timer, reports produced into December), but
  the repository still lacks a README, CI, and per-project artefact output in the spirit of
  `fail2ban-report`.
- Status: 🚀 Released — live service, < 100% against the original objective.
- Personal note: ported from the shell `githubReport` script; 56 commits, 8 PRs, 10 issues closed,
  active Sep 13 → Sep 19, 2026.

_Last updated: 2026-12-27_
