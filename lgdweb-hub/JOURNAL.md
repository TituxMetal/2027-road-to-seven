# lgdweb-hub — Development Journal

## How to use this file

Log your progress here. Each entry should include:

- **Date**
- **Time spent** (approximate)
- **What you worked on**
- **What you learned/discovered** (optional but valuable)
- **Blockers** (if any)

Don't overthink it. Short entries are fine. The goal is to have a record you can look back on.

**Repo:** [TituxMetal/lgdweb-hub](https://github.com/TituxMetal/lgdweb-hub) — **Live:**
[hub.lgdweb.fr](https://hub.lgdweb.fr)

---

## Cumulative Stats

| Metric        | Total                  |
| ------------- | ---------------------- |
| Commits       | 111                    |
| PRs merged    | 11                     |
| Issues closed | 11                     |
| Weeks active  | 6                      |
| Period        | May 10 — Dec 25, 2026  |

---

## Entries

### Week of Dec 21-27, 2026

> 23 commits | 1 PR merged | 0 issues closed

**Worked on:**

- **Doctrine alignment** (PR #23) — docs, workflow and code aligned with the project doctrine;
  integration audit archived under `docs/archive/`.
- **CI smoke** verifying the real Chess chapter URL; deployment doc fixed to the real domain.
- Tailwind updated to 4.3.5; default-export lint exception scoped; import-boundary specs kept inside
  their feature boundaries.

**Blockers:**

- Open issue #22 — split oversized files and functions (not started).

---

### Week of Oct 12-18, 2026

> 4 commits | 1 PR merged | 0 issues closed

**Worked on:**

- **Shared domain vocabulary** seeded (PR #21) — invariants, seat lifecycle and ownership claims
  fixed in docs/concepts.
- Agent config tracked, local state ignored; user-facing reports routed through the copy editor.

**Blockers:**

- None

---

### Week of Sep 28 - Oct 4, 2026

> 18 commits | 3 PRs merged | 4 issues closed

**Worked on:**

- **Tetris solo** in the showroom (PR #18) and **multiplayer side by side** over the `/ws/tetris`
  WebSocket with in-memory rooms (PR #19).
- **Go-live** — thumbnails and shareable project pages (PR #20); image published and deployed at
  [hub.lgdweb.fr](https://hub.lgdweb.fr).
- Dev server reaches the API and socket through the Vite proxy.

**Learned:**

- A hand-written shared protocol module (`src/shared/tetrisProtocol.ts`) is enough validation for
  the socket without pulling zod into the server.

**Blockers:**

- None

---

### Week of Sep 21-27, 2026

> 43 commits | 4 PRs merged | 5 issues closed

**Worked on:**

- **Tic-tac-toe + memory** ported as playable features (PR #14).
- **Portfolio (2021) + pomodoro** ported (PR #15).
- **Game of life** — playable board (PR #16).
- **Chess** — served under its own project branch; lessons opened chapter by chapter, mate/patience
  rules fixed, narrow-screen layout (PR #17).
- CI guard holding a feature to the one stylesheet it promises.

**Learned:**

- Porting a feature in place means preserving gameplay and look while replacing the code; the
  feature folder + registry entry keeps each port isolated.

**Blockers:**

- None

---

### Week of May 11-17, 2026

> 21 commits | 2 PRs merged | 2 issues closed

**Worked on:**

- **Foundations + CI** (PR #2, #1) — Hono server with config, health and static routes; React app
  mounted through a History API mini-router; shell components, Tailwind 4 theme tokens and base
  reset; project manifest with discriminated `kind`; multi-stage Dockerfile and compose; GitHub
  Actions workflow for validate and image publish.
- **Snake** (PR #4, #3) — ported from `oldProjects/snakeJs` to the showroom; step delay captured
  before tick in the RAF accumulator.
- Progress tracker moved to single Done checkbox flow; external-link target announced to assistive
  tech; native anchor behavior preserved for modified clicks.

**Blockers:**

- None

---

### Week of May 4-10, 2026

> 2 commits | 0 PRs merged | 0 issues closed

**Worked on:**

- Initial repository setup and progress tracker — the showroom project is born.

**Blockers:**

- None

---

_Last updated: 2026-12-27_
