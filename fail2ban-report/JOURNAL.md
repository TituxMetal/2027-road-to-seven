# fail2ban-report — Development Journal

## How to use this file

Log your progress here. Each entry should include:

- **Date**
- **Time spent** (approximate)
- **What you worked on**
- **What you learned/discovered** (optional but valuable)
- **Blockers** (if any)

Don't overthink it. Short entries are fine. The goal is to have a record you can look back on.

**Repo:** [TituxMetal/fail2ban-report](https://github.com/TituxMetal/fail2ban-report)

---

## Cumulative Stats

| Metric        | Total                  |
| ------------- | ---------------------- |
| Commits       | 131                    |
| PRs merged    | 19                     |
| Issues closed | 18                     |
| Weeks active  | 2                      |
| Period        | Dec 17 — Dec 23, 2026  |

---

## Entries

### Week of Dec 21-27, 2026

> 16 commits | 6 PRs merged | 6 issues closed

**Worked on:**

- **Install/uninstall v1** shipped (PR #33); CLI-seam test gaps closed (PR #35).
- **Parser bugs** — Increase and Repeal lines were recording `ip: "Ban"` (PR #37); `Ban` token
  without an IP rejected.
- **CLI bugs** — failed compilation no longer leaves config skeletons behind (PR #36); uninstall
  tolerates an absent timer unit (PR #38).
- **Report windows** — no longer drift past the 6-hour interval (PR #34).

**Blockers:**

- None

---

### Week of Dec 14-20, 2026

> 115 commits | 13 PRs merged | 12 issues closed

**Worked on:**

- **Project initialised (Dec 17)** — mission, glossary, ADRs, workflow and agent configuration
  before any code.
- **Collection** — freeze a Collection per due Report window; per-host digests with stagger; cursor
  and State retaining events for collection (PRs #14, #15, #17).
- **Report** — draft and validate the French Report from a frozen Collection (PR #14); degraded
  report + offline preview (PR #15); operator notification when a Report is produced (PR #16).
- **Install** — service installed from the checkout (PR #23); uninstall leaves config/State intact
  (PR #24); deployment runbook + README install mention (PR #25).
- Bug: an already-enabled timer is disabled when install rejects the config (PR #27).

**Learned:**

- Frozen Collection as an artefact makes a report reproducible and an offline preview possible;
  a failed run writes a Degraded report and exits non-zero instead of failing silently.

**Blockers:**

- None

---

_Last updated: 2026-12-27_
