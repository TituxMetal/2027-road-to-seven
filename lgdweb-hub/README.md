# lgdweb-hub — README

Showroom of old learning projects modernized in place + landing for the future `lgdweb.fr` Hub.
Repo: [TituxMetal/lgdweb-hub](https://github.com/TituxMetal/lgdweb-hub) · Live:
[hub.lgdweb.fr](https://hub.lgdweb.fr). The showroom design record lives in the repo's `docs/`
(`docs/archive/plans/showroom.md`); this file freezes the original objective and keeps a dated
scorecard.

## Definition of done (frozen — the original idea: the Projects Showroom)

- [x] Landing listing the old projects, from one manifest, each enterable at `/projects/<slug>`
- [x] Old projects modernized in place, original logic/look/content preserved — snake,
      tic-tac-toe, memory, portfolio, pomodoro, chess (learning app, chapters), tetris (solo +
      multiplayer over WebSocket, in-memory rooms), game of life
- [x] Custom History API mini-router (no router library); single package, Bun + Vite + React +
      Tailwind + Hono + Biome, TypeScript strict
- [x] Shareable project pages + thumbnails; recent Road to Six projects as external cards
      (pif-is-fake, cube-master, car-cost-tracker)
- [x] Tests — colocated `*.spec.ts` (feature logic, router, manifest/registry agreement, routes,
      protocol validation), import-boundary checks
- [x] Deployed live — one container image behind Nginx Proxy Manager on `hub.lgdweb.fr`

## Scorecard (dated, may evolve)

- Complexity: 7/10 — single package but a deep surface: hand-written router, 8 ported features, a
  WebSocket multiplayer protocol validated by hand, container deploy, strict feature boundaries.
- Completion: ~85% — the showroom is live and every listed project is ported. What keeps it under
  100% is the long-term Hub the spec defers (skills section, navigation toward the blog/journal
  subdomains) and the open refactor issue #22 (split oversized files and functions).
- Status: 🚀 Released — live at [hub.lgdweb.fr](https://hub.lgdweb.fr), original Hub arc ahead.
- Personal note: 88 commits, 9 PRs, 9 issues closed, active Sep 21 → Dec 25, 2026; spec consolidated
  May 10, 2026.

_Last updated: 2026-12-27_
