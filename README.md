# Evida

Aplikace pro českou finanční a daňovou společnost: AML compliance, evidence klientů a hlídání lhůt. Jádro platformy s moduly; AML je první modul. Aplikace i dokumentace v češtině. Aktuálně ve fázi ideace a architektury.

- Pravidla práce pro Clauda: [CLAUDE.md](CLAUDE.md)
- Kontext: [docs/00-context](docs/00-context/)
- Compliance požadavky: [docs/00-context/compliance.md](docs/00-context/compliance.md)
- Ideace: [docs/01-ideation](docs/01-ideation/)
- Architektura a ADR: [docs/02-architecture](docs/02-architecture/)
- Návrh: [docs/03-design](docs/03-design/)

## Stav (2026-12-21)
Architektura připravená k vývoji: všechna one-way rozhodnutí přijatá (ADR 0001–0013), concern map kompletní, walking skeleton definovaný.

## Pořadí čtení pro build agenta
1. `CLAUDE.md`
2. `docs/00-context/drivers.md`, `compliance.md`
3. `docs/02-architecture/overview.md`, `concern-map.md`, `adr/README.md`
4. `docs/02-architecture/domain-model.md`, `modules.md`, `threat-model.md`, `compliance-matrix.md`
5. `docs/03-design/integrace.md`
6. `docs/02-architecture/walking-skeleton.md` — první úkol

## Zbývá mimo architekturu
- AML mockup (upřesní checklist, otevřená otázka #9).
- Firma: sebeidentifikace NIS2, dálkový přístup do ESM, účet EU Login (otevřené otázky #8, #15).
- Právník / DPO: archiv auditu po výmazu, délka zámku retence (#14).
