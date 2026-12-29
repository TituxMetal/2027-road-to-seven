# Ardoise — Development Journal

## How to use this file

Log your progress here. Each entry should include:

- **Date**
- **Time spent** (approximate)
- **What you worked on**
- **What you learned/discovered** (optional but valuable)
- **Blockers** (if any)

Don't overthink it. Short entries are fine. The goal is to have a record you can look back on.

**Repo:** [TituxMetal/ardoise](https://github.com/TituxMetal/ardoise) — **Live:**
[ardoise.tuxlab.fr](https://ardoise.tuxlab.fr)

---

## Cumulative Stats

| Metric        | Total                  |
| ------------- | ---------------------- |
| Commits       | 311                    |
| PRs merged    | 61                     |
| Issues closed | 82                     |
| Weeks active  | 9                      |
| Period        | Aug 15 — Dec 9, 2026   |

---

## Entries

### Week of Dec 7-13, 2026

> 35 commits | 2 PRs merged | 8 issues closed

**Worked on:**

- **Demo mode shipped** (PR #138) — identity switch + resettable dataset, closing the ADR 0009 loop;
  Reset blast-radius and lazy-reset decisions settled (#139, #140); Reset spec (#141) and decision
  record (PR #146).
- **Deployment runbook** — boot seed and Reset told as one story (#145); env example teaches only
  what the API reads (#143).
- Polish on the demo docs and tests through Dec 9; live at
  [ardoise.tuxlab.fr](https://ardoise.tuxlab.fr).

**Blockers:**

- None

---

### Week of Nov 30 - Dec 6, 2026

> 80 commits | 2 PRs merged | 7 issues closed

**Worked on:**

- **Demo mode backend** — demo-ness carried in the schema, demo settings as parameters (#132);
  credential and registration doors closed in demo mode (#133); demo status route and floating panel
  (#134); one-click identity switch (#135); Reset without touching a real User (#136); four seeded
  Groups proving the rules, journey proven (#137).
- **E2E suite on its own database** (PR #130); alignment with the global layers (PR #128).

**Learned:**

- Proving the e2e server is ours instead of trusting the port avoids flaky runs on a busy machine.

**Blockers:**

- None

---

---

### Week of Nov 23-29, 2026

> 5 commits | 1 PR merged | 0 issues closed

**Worked on:**

- **FORK-ardoise merged into `ardoise`** (PR #127); deploy images renamed `ardoise-*`.

**Blockers:**

- None

---

---

### Week of Oct 5-11, 2026

> 15 commits | 2 PRs merged | 5 issues closed

**Worked on:**

- **Shared `DateInput`** across every day field (PR #125).
- **Invite return** — arrive at the joined Group after joining an Invite (PR #126), e2e-covered
  including failed joins.
- Disposable prototype removed (#90); app-wide look/ergonomics issue #76 closed.

**Blockers:**

- None

---

---

### Week of Sep 7-13, 2026

> 29 commits | 0 PRs merged | 0 issues closed

**Worked on:**

- **Demo seed** behind `SEED_DEMO_DATA` — a fixed dataset seeded on boot (design behind ADR 0009).
- **CI** — keep prod on the newest commit when publishes overlap; foreign keys switched on before
  the demo teardown deletes.

**Blockers:**

- None

---

---

### Week of Aug 31 - Sep 6, 2026

> 46 commits | 12 PRs merged | 14 issues closed

**Worked on:**

- **Shared seams** — one shared Slate entry list behind a per-vocabulary adapter (PR #112), one
  Slate mutation seam behind a per-vocabulary port (PR #109), one Payback cap preview source (PR
  #107).
- **App shell** — responsive shell with tab bar and sidebar (PR #104).
- **API imports** normalised through barrels (PR #114).
- **Agent walls** — commits blocked on `main` and non-ASCII commit text (PR #120); lifecycle rules
  and single-sourced agent language (PRs #121, #119).
- **Public entry experience** planned; client-side payback cap validation planned.

**Learned:**

- Sharing one entry list / mutation seam across vocabularies without a shared god-object: the
  adapter stays per vocabulary.

**Blockers:**

- None

---

---

### Week of Aug 24-30, 2026

> 56 commits | 24 PRs merged | 24 issues closed

**Worked on:**

- **Screens** — Groups page (list, create, rename, leave, PR #97), Group Slate with tabs, add flow,
  balance hero and member chips (PR #98), Profile page (PR #96).
- **Forms retrofit** — react-hook-form + zod seed and migration of the remaining forms (PRs #92,
  #94), retiring the FormData seam (PR #95).
- **State** — Group screen state moved to a nanostore (PR #93).
- **Design system** — theme tokens, extended UI primitives, icon set, a11y baseline (PR #91).

**Learned:**

- The form retrofit landed as a seed pattern first, then migrated form by form with no big-bang.

**Blockers:**

- None

---

---

### Week of Aug 17-23, 2026

> 23 commits | 14 PRs merged | 14 issues closed

**Worked on:**

- **API structure** — `shared/` extracted with role suffixes (PR #53); path aliases and extensionless
  imports wired (PR #52).
- **Web feature slices** — expenses, services, paybacks (PRs #34, #35, #36).
- **Tests** — Playwright suite against the real browser and the real API (PR #37).
- **Conventions** — naming, structure and test conventions recorded (PR #40); house-rules contract
  verified across the tree (PR #38).

**Learned:**

- Feature-slice extraction keeps the web mirroring the API vocabulary; the `AppType` contract from
  Hono `hc` removed the hand-written client.

**Blockers:**

- None

---

---

### Week of Aug 10-16, 2026

> 22 commits | 4 PRs merged | 10 issues closed

**Worked on:**

- **Bootstrap (Aug 15)** — Vite+ monorepo (`apps/api` Hono + Prisma, `apps/web` React SPA).
- **Sessions** — better-auth sign-up/sign-in screens (PR #9).
- **House rules** recorded (PR #13); **shared domain declassed** to the glossary — Amount, Balance,
  Part, errors (PR #27); **Prisma models/tables/repositories renamed** to the glossary (PR #26).
- Core vocabulary modelled from the start: Groups, Invites, Expenses, Services, Paybacks, Balances.

**Learned:**

- Vite+ (`vp`) as workspace toolchain: one command runs format/lint/types/tests.

**Blockers:**

- None

---
