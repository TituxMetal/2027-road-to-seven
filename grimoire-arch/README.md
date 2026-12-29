# grimoire-arch — README

A French-language Arch Linux guide & wiki — the first wiki I've published.
Repo: [TituxMetal/grimoire-arch](https://github.com/TituxMetal/grimoire-arch) · Live:
[tituxmetal.github.io/grimoire-arch](https://tituxmetal.github.io/grimoire-arch/). It carries no
legacy brief: built with the new workflow, its spec was consumed into the repo's own `docs/`
(stories + ADRs) — referenced here, not duplicated. This scorecard is derived from those docs and
the `JOURNAL.md`.

## Definition of done (frozen — the original idea: a two-act migration grimoire)

Act I — the published guide:

- [x] FR Arch Linux guide/wiki published live (Astro Starlight, Bun, GitHub Pages)
- [x] Full guide content — chapters 4–13 + annexes A & B, hero sidebar
- [x] FR Pagefind search working in prod (site served as French for the index)
- [x] Built end-to-end with the new (Heart of Gold) workflow — architect (8 stories + 7 ADRs),
      proof-slice plan, full rollout

Act II — the devbox conversion + migration arc (~July 2026):

- [x] Structure erected — sidebar groups + landing pages, additive and ready (ships empty)
- [x] Devbox conversion narrative written & published — Acte II landing page live
      (`/grimoire-arch/devbox/`), chapters added as the migration produced them
- [x] Migration field-notes promoted from the field — devbox findings & solutions published under
      `coulisses/{findings,solutions}/devbox/` (July 2026)
- [x] The conversion + migration arc executed end-to-end — the devbox runs the BTRFS subvolume
      layout and the migration fixes are recorded

## Scorecard (dated, may evolve)

- Complexity: 6/10 — the published wiki itself is simple (Starlight + GitHub Pages); the migration
  arc it documents (conversion + devbox) is not.
- Completion: 100% — Act I (the published wiki) and Act II (structure, narrative, promoted field
  notes, executed migration) are done.
- Status: ✅ Shipped — promoted from 🚀 Released on 2026-12-27.
- Personal note: first wiki I've ever published — roughly a day of focused work, proof-slice first.

## Beyond the original idea (bonus — NOT counted in %)

- "Coulisses" — brainstorms / findings / plans / solutions surfaced as a public substrate alongside
  the guide
- Acte II chapters expanded one by one as the devbox migration continues

_Last updated: 2026-12-27_
