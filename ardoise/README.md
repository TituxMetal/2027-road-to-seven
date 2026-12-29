# Ardoise — README

Shared expenses, services and paybacks between friends, organised in groups.
Repo: [TituxMetal/ardoise](https://github.com/TituxMetal/ardoise) · Live:
[ardoise.tuxlab.fr](https://ardoise.tuxlab.fr). The project's own `docs/` carries the spec
(architecture, ADRs, deployment runbook); this file freezes the original objective and keeps a dated
scorecard.

## Definition of done (frozen — the original idea)

- [x] Accounts and sessions (better-auth) — sign-up, sign-in, sign-out, password change
- [x] Groups shared between people — created, renamed, left, joined through invite links
- [x] Expenses, Services and Paybacks recorded per Group, with Balances that always settle to zero
- [x] French UI, responsive app shell (tab bar + sidebar), shared UI primitives and icon set
- [x] Tests — unit/component specs with per-file spec coverage, Playwright e2e against the real API
- [x] Deployed live behind NPM on the author's VPS (one HTTPS hostname, two containers)
- [x] Demo instance (`DEMO_MODE=true`) — seeded demo Groups, one-click identity switch, Reset

## Scorecard (dated, may evolve)

- Complexity: 8/10 — multi-user fullstack app: hexagonal API (Hono + Prisma) and React SPA, auth,
  invite links, domain ledger, e2e suite, container deploy, demo mode.
- Completion: 100% — every original objective is met and live.
- Status: ✅ Shipped — live at [ardoise.tuxlab.fr](https://ardoise.tuxlab.fr).
- Personal note: built Aug 15 → Dec 9, 2026 in a Vite+ monorepo; 311 commits, 61 PRs, 82 issues
  closed. The demo mode was the last delivered feature (ADR 0009).

_Last updated: 2026-12-27_
