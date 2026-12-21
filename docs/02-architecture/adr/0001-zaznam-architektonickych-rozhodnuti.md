# 0001. Záznam architektonických rozhodnutí

- **Stav:** Přijato
- **Datum:** 2026-12-17
- **Rozhodli:** Vašek

## Kontext
Projekt přechází od ideace přes architekturu k vývoji a další práce (včetně jiných agentů) musí umět navázat na to, co bylo dohodnuto, bez opětovného odvozování.

## Rozhodnutí
Architektonická rozhodnutí se zaznamenávají jako ADR v `docs/02-architecture/adr/` podle šablony `0000-sablona.md`, číslují se vzestupně a zapisují do rejstříku. Přijatá ADR jsou závazná a neměnná; změna se provádí novým ADR, které původní nahrazuje.

## Důsledky
- Každá podstatná volba (hosting, úložiště dat, integrace, bezpečnostní model) dostane ADR dřív, než na ní začne záviset vývoj.
- `overview.md` se udržuje v souladu s přijatými ADR.

## Dopad na compliance
ADR slouží zároveň jako doklad o tom, jak byly zohledněny požadavky AML, GDPR a bezpečnosti (privacy by design, čl. 25 GDPR).
