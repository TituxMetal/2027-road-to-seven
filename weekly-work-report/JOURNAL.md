# weekly-work-report — Development Journal

## How to use this file

Log your progress here. Each entry should include:

- **Date**
- **Time spent** (approximate)
- **What you worked on**
- **What you learned/discovered** (optional but valuable)
- **Blockers** (if any)

Don't overthink it. Short entries are fine. The goal is to have a record you can look back on.

**Repo:** [TituxMetal/weekly-work-report](https://github.com/TituxMetal/weekly-work-report)

---

## Cumulative Stats

| Metric        | Total                  |
| ------------- | ---------------------- |
| Commits       | 56                     |
| PRs merged    | 8                      |
| Issues closed | 10                     |
| Weeks active  | 2                      |
| Period        | Sep 13 — Sep 19, 2026  |

---

## Entries

### Week of Sep 14-20, 2026

> 52 commits | 8 PRs merged | 10 issues closed

**Worked on:**

- **Collection** — collect a Period on GitHub and carry pull requests and issues into the report
  (PRs #9, #10); oversized Collection refused before paying for the Drafting (#14).
- **Report** — structure guaranteed, missing announced section refused (PR #13); failed run leaves a
  Degraded report, an alert and a bounded run (PR #12); re-draft from a Collection kept on disk (PR
  #11); Sunday 20:00 timer, installation and fingerprinting (PR #15).
- **Drafting key** — a hand-launched run drafts with the service environment file's key (PR #18);
  quoting contract of the key reader documented and enforced.

**Learned:**

- Direct DeepSeek call with no tools makes the Collection reusable and the failure distinguishable
  from a normal run.

**Blockers:**

- None

---

### Week of Sep 7-13, 2026

> 4 commits | 0 PRs merged | 0 issues closed

**Worked on:**

- Plan to port `githubReport` to Bun/TypeScript with DeepSeek (spec issue #1, plan dated Sep 13).
- First `githubReport` activity report script committed; agent skills configuration added.
- Fix: use the fork test to list external PRs.

**Learned:**

- The shell pipeline failed silently at least four times on auth; a failed run must leave a
  Degraded report and signal itself (plan Problem Frame).

**Blockers:**

- None

---

_Last updated: 2026-12-27_
