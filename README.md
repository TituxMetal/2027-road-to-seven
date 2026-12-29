# 2027 Road to Seven

**No more excuses. Ship projects. Learn by doing.**

## What is this?

This repository is my accountability system for 2027. A personal commitment to stop endlessly
restarting projects and actually ship things that work.

The goal is the same as 2026: **presentable, deployable, testable projects**, not perfect ones,
not revolutionary ones — just done. The roster is **not fixed in advance**: 2026 was built while
walking, and 2027 will be too. Projects join the challenge as they get started or resumed.

## Why?

I'm a fullstack web developer who loves coding but struggles with the finish line. I've spent years
cycling through the same pattern:

1. Get excited about a new project or technology
2. Build something cool for a few weeks
3. Hit a wall, lose motivation, abandon
4. Repeat with something "better"

This year, I'm breaking the cycle again. Not by forcing myself to never experiment — that's not
realistic — but by having a clear structure that keeps me accountable while leaving room for
exploration.

## Continuity from 2026

2027 starts from where 2026 stopped. The full 2026 story lives in the archived
[2026-road-to-six](https://github.com/TituxMetal/2026-road-to-six) repo.

### Shipped in 2026

These projects reached 100% of their frozen 2026 objectives and are done. Their folders are kept
here as-is (README + JOURNAL). They do **not** count toward 2027; if I pick one back up, its README
gets new objectives/features and it re-enters the 2027 roster.

| Project         | Live                                                                             | Folder                                    |
| --------------- | -------------------------------------------------------------------------------- | ----------------------------------------- |
| PIF Is Fake     | [pif.tuxlab.fr](https://pif.tuxlab.fr)                                          | [pif-is-fake](./pif-is-fake/README.md)    |
| grimoire-arch   | [tituxmetal.github.io/grimoire-arch](https://tituxmetal.github.io/grimoire-arch/) | [grimoire-arch](./grimoire-arch/README.md) |
| ardoise         | [ardoise.tuxlab.fr](https://ardoise.tuxlab.fr)                                  | [ardoise](./ardoise/README.md)            |
| fail2ban-report | [repo](https://github.com/TituxMetal/fail2ban-report)                            | [fail2ban-report](./fail2ban-report/README.md) |

### Continuing in 2027

Projects from 2026 that are not shipped yet. Their current state is their 2026 scorecard; the next
move is decided project by project.

- [car-cost-tracker](./car-cost-tracker/README.md) — 🚀 Released (~80%) — live at
  [cost-log.tuxlab.fr](https://cost-log.tuxlab.fr)
- [cube-master](./cube-master/README.md) — 🚀 Released (~90%) — live at
  [cube-master.fly.dev](https://cube-master.fly.dev/)
- [lgdweb-hub](./lgdweb-hub/README.md) — 🚀 Released (~85%) — live at
  [hub.lgdweb.fr](https://hub.lgdweb.fr)
- [weekly-work-report](./weekly-work-report/README.md) — 🚀 Released (~85%) — runs weekly
- warehouse-manager — 🌿 Growing (paused) — out of the count until integrated
- [trading-journal](./trading-journal/README.md) — 🌰 Seed
- [forklift-fleet-check](./forklift-fleet-check/README.md) — 🌰 Seed
- [guard-store](./guard-store/README.md) — 🌰 Seed
- [portfolio-blog](./portfolio-blog/README.md) — 🌰 Seed

The live status dashboard is in [PROJECTS.md](./PROJECTS.md).

## Philosophy

### On finishing

"Presentable" doesn't mean perfect. It means:

- Someone else can use it
- It's deployed somewhere accessible
- The core features work
- There's enough documentation to understand what it does

### On learning

I learn by rebuilding. Hexagonal architecture, feature-based folders, Bun, new patterns — I need to
try things multiple ways to really understand them. This repository acknowledges that tendency and
channels it productively.

## Structure

```text
2027-road-to-seven/
├── AGENTS.md                   # Doctrine of the meta-challenge
├── README.md                   # You are here
├── PROJECTS.md                 # Status dashboard
├── scripts/
│   └── weekly-stats.sh         # GitHub weekly stats helper
├── <project>/
│   ├── README.md               # Brief — frozen goals + dated scorecard (or seed brief)
│   └── JOURNAL.md              # Progress log, learnings, time spent
```

## Tracking Progress

Each project has a JOURNAL.md where I log:

- Date and time spent
- What I worked on
- What I learned or discovered
- Blockers and how I solved them

When a carried-over project resumes in 2027, its `JOURNAL.md` is replaced by the 2027 one — not
stacked under the 2026 history, which stays in the 2026 archive.

This isn't about micromanaging myself. It's about having a record I can look back on — proof that
I'm moving forward even when it doesn't feel like it.

---

_Started January 2027, continuing 2026. Let's see where this goes._
