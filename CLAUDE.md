# CLAUDE.md — pravidla práce v tomto projektu

## O projektu
Produkt: **Evida**. Repozitář a složka projektu: `evida` (GitHub `lukva/evida`).

Aplikace pro českou společnost z oblasti financí a daní:
- **AML compliance** — evidence všeho, co AML zákon (zákon č. 253/2008 Sb.) vyžaduje při identifikaci a kontrole klientů.
- **Evidence klientů** — údaje o klientech, smlouvy a dokumenty z onboardingu a průběžné spolupráce. Jde o **citlivé osobní údaje**, proto jsou GDPR a informační bezpečnost požadavky prvního řádu.
- **Lhůty** — hlídání, co se má u kterého klienta kdy udělat (kontroly, aktualizace, výmazy).

Zásady:
- **Jazyk aplikace i dokumentace: čeština.** Anglické odborné termíny (ADR, UUID, KYC) se mohou ponechat, vysvětlené v glosáři.
- **Platforma + moduly.** Evida má jádro (evidence subjektů a klientů, dokumenty, lhůty a úkoly, uživatelé a role, auditní stopa) a nad ním funkční moduly. **AML je první modul** a aktuálně hlavní potřeba; další moduly budou následovat.
- **Compliance by design.** Každé návrhové rozhodnutí se kontroluje proti `docs/00-context/compliance.md`.

Projekt je ve fázi **ideace a architektury**. Produkční kód zatím neexistuje.

## Fáze
1. **Ideace** — zkoumání, skicy, diagramy, zpřesňování nápadu. Výstupy do `docs/01-ideation/`.
2. **Architektura** — z dohodnutých směrů se stávají rozhodnutí. Výstupy do `docs/02-architecture/` (ADR, C4 diagramy, přehled).
3. **Návrh** — detailní návrh postavený na přijatých ADR. Výstupy do `docs/03-design/`.
4. **Vývoj** — implementace v `src/` (vznikne se začátkem vývoje). Vývoj se řídí přijatými ADR.

## Kam co patří
| Co | Kam |
|---|---|
| Fakta o firmě, doméně, omezeních, stakeholderech | `docs/00-context/` |
| Právní a bezpečnostní požadavky (AML, GDPR, bezpečnost) | `docs/00-context/compliance.md` |
| Účel, drivery, rozsah v1, sizing | `docs/00-context/drivers.md` |
| Concern map (pokrytí všech oblastí architektury) | `docs/02-architecture/concern-map.md` |
| Doménový model a glosář pojem → kód | `docs/02-architecture/domain-model.md` |
| Compliance matice (požadavek → plnění → doklad) | `docs/02-architecture/compliance-matrix.md` |
| Moduly a jejich odpovědnosti | `docs/02-architecture/modules.md` |
| Přehled architektury | `docs/02-architecture/overview.md` |
| Walking skeleton (první úkol vývoje) | `docs/02-architecture/walking-skeleton.md` |
| Integrace s externími zdroji | `docs/03-design/integrace.md` |
| Threat model | `docs/02-architecture/threat-model.md` |
| Pojmy a zkratky | `docs/00-context/glossary.md` |
| Otevřené otázky | `docs/00-context/open-questions.md` |
| Zápisy z ideačních session | `docs/01-ideation/sessions/RRRR-MM-DD-tema.md` |
| Skicy a průzkumné diagramy | `docs/01-ideation/diagrams/` |
| Záznamy architektonických rozhodnutí (ADR) | `docs/02-architecture/adr/NNNN-kratky-nazev.md` |
| Rejstřík ADR | `docs/02-architecture/adr/README.md` |
| Architektonické diagramy (C4: kontext, kontejnery, komponenty) | `docs/02-architecture/diagrams/` |
| Aktuální přehled architektury | `docs/02-architecture/overview.md` |
| Datový model, API, UX toky, integrace | `docs/03-design/` |

Diagramy se standardně píší jako **Mermaid uvnitř Markdownu** (`.md`), aby se zobrazily ve většině prohlížečů a dobře se porovnávaly. Jiný formát jen na vyžádání.

## Pravidla pro ADR
- Používej šablonu `docs/02-architecture/adr/0000-sablona.md`. Čísluj vzestupně, čísla nikdy znovu nepoužívej.
- Claude smí ADR navrhovat se stavem **Navrženo**. Stav **Přijato** nastavuje pouze uživatel (Vašek).
- **Přijaté** ADR je závazné pro veškerý další návrh a vývoj. Jeho rozhodnutí se nikdy needituje. Změna = nové ADR, které ho nahrazuje; původní se označí **Nahrazeno ADR NNNN**.
- Každé nové ADR se zapíše do rejstříku `docs/02-architecture/adr/README.md`.
- Po přijetí ADR aktualizuj `docs/02-architecture/overview.md`.
- Každé ADR má sekci **Dopad na compliance** (GDPR, AML, bezpečnost) a aktualizuje `compliance-matrix.md`.

## Způsob práce s Gitem
- **`main` je chráněná větev.** Přímý push do `main` není povolen; každá změna jde přes pull request (PR).
- **Feature branches.** Každá funkcionalita nebo ucelený kus práce vzniká ve vlastní větvi odbočené z aktuálního `main`.
  - Pojmenování: `<typ>/<kratky-popis>`, typ je `feature`, `docs`, `adr`, `fix` nebo `chore` (např. `adr/0014-hosting`, `feature/evidence-klientu`).
  - **Velikost:** jedna větev = jeden smysluplný, samostatně reviewovatelný celek (např. jedno ADR s navazujícími úpravami přehledu a compliance matice, jedna funkce včetně testů). Ne mega-větev na víc nesouvisejících věcí, ale ani samostatná větev na každou drobnost — související drobné úpravy se sdružují.
  - Větev je krátkodobá: po mergi PR se smaže.
- Claude větev ani PR nevytváří, necommituje ani nepushuje bez výslovného pokynu. Když práce začíná na `main`, nejdřív navrhne název feature branche.

## Jak tu Claude pracuje
- Architektura se vede metodou intake: concern map je tracker pokrytí; nejdřív se rozhodují `one-way` oblasti, pak výchozí volby pro `two-way`. Hodnoty statusů v concern map zůstávají anglicky.
- Než cokoli navrhne, přečte `docs/00-context/`, rejstřík ADR a přehled architektury.
- Když session vyústí v rozhodnutí, nabídne jeho zachycení jako navržené ADR.
- Když vznikne otázka, na kterou zatím nikdo nezná odpověď, zapíše ji do `open-questions.md`.
- **Nevymýšlí si fakta o českém právu.** Co závisí na legislativě, uvede jako předpoklad s odkazem na zdroj, nebo jako otevřenou otázku k ověření.
- Soubory drží krátké a zaměřené; místo duplikování obsahu odkazuje.

