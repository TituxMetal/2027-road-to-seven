# Projects — Status Dashboard

Live snapshot of all Road to Seven tracked projects. For the why and the philosophy, see
[README.md](./README.md).

_Last updated: 2026-12-28_

---

## Status taxonomy

The status is the **furthest milestone reached**, not the current activity — activity lives in each
`JOURNAL.md`. A status climbs; it never falls back.

- **🌰 Seed** — declared on the challenge, still holds its initial brief `README.md`, not yet brainstormed into
  the incubator
- **🌱 Germinating** — brainstormed in the incubator (new workflow), goals extracted to its
  `README.md`, not really started
- **🌿 Growing** — actively built, lives in `MBP/AAAAMMJJ-name/`, GitHub activity, JOURNAL kept
- **🚀 Released** — a release is live, but the original objective is **not** met (< 100%)
- **✅ Shipped** — live **and** the original objective is met (100%)
- **🪦 Abandoned** — explicitly dropped

> `Released → Shipped` when completion reaches 100% (98% is still Released). The completion `%` is
> the barrier; per-project detail lives in each project's `README.md` scorecard.

---

## Roster 2027

The 2027 roster is not fixed in advance. It starts with the projects carried over from 2026 and
grows while the year is walked. No 2027 objectives are frozen yet — each project's `README.md`
keeps its 2026 brief and scorecard until it is picked up again.

### Continuing from 2026

#### 🚀 Released

| Project            | Live                                                              | 2026 completion | Last activity                                            |
| ------------------ | ----------------------------------------------------------------- | --------------- | -------------------------------------------------------- |
| Car Cost Tracker   | [cost-log.tuxlab.fr](https://cost-log.tuxlab.fr)                  | ~80%            | [Week of Aug 3-9, 2026](./car-cost-tracker/JOURNAL.md)   |
| CubeMaster         | [cube-master.fly.dev](https://cube-master.fly.dev/)               | ~90%            | [Week of Jun 22-28, 2026](./cube-master/JOURNAL.md)      |
| lgdweb-hub         | [hub.lgdweb.fr](https://hub.lgdweb.fr)                            | ~85%            | [Week of Dec 21-27, 2026](./lgdweb-hub/JOURNAL.md)       |
| weekly-work-report | [repo](https://github.com/TituxMetal/weekly-work-report)          | ~85%            | [Week of Sep 14-20, 2026](./weekly-work-report/JOURNAL.md) |

> Scores are the **frozen 2026 scorecards**, carried as current state. They get re-dated when a
> project resumes in 2027.

#### 🌿 Growing (paused)

| Project           | Live | Last activity                                             |
| ----------------- | ---- | --------------------------------------------------------- |
| warehouse-manager | —    | Paused — 2026 build, not yet integrated into the workspace |

> `warehouse-manager` is on pause and non-priority. No folder, README or JOURNAL exists for it; it
> is out of the completion count.

#### 🌰 Seed

| Project            | Live | Last activity                                               |
| ------------------ | ---- | ----------------------------------------------------------- |
| Trading Journal    | —    | —                                                           |
| ForkliftFleetCheck | —    | [Week of Jan 5-11, 2026](./forklift-fleet-check/JOURNAL.md) |
| Portfolio + Blog   | —    | —                                                           |
| GuardStore         | —    | —                                                           |

---

## 2026 archive

The four projects **Shipped** in 2026 reached 100% of their frozen 2026 objectives. They do not
count toward 2027. Their folders are kept here as-is; if one is picked up again, its README gets
new objectives/features and it re-enters the 2027 roster. The full 2026 history lives in the
archived [2026-road-to-six](https://github.com/TituxMetal/2026-road-to-six) repo.

| Project         | Live                                                                             | Folder                                        | Status      |
| --------------- | -------------------------------------------------------------------------------- | --------------------------------------------- | ----------- |
| PIF Is Fake     | [pif.tuxlab.fr](https://pif.tuxlab.fr)                                          | [pif-is-fake](./pif-is-fake/README.md)        | ✅ Shipped  |
| grimoire-arch   | [tituxmetal.github.io/grimoire-arch](https://tituxmetal.github.io/grimoire-arch/) | [grimoire-arch](./grimoire-arch/README.md)    | ✅ Shipped  |
| ardoise         | [ardoise.tuxlab.fr](https://ardoise.tuxlab.fr)                                  | [ardoise](./ardoise/README.md)                | ✅ Shipped  |
| fail2ban-report | [repo](https://github.com/TituxMetal/fail2ban-report)                            | [fail2ban-report](./fail2ban-report/README.md) | ✅ Shipped  |

---

## Méta projets

These aren't projects themselves, but they support the system.

| Project          | Role                                                 | Last activity |
| ---------------- | ---------------------------------------------------- | ------------- |
| 2027-road-to-seven | This repo — accountability system, journals, READMEs | (continuous)  |
