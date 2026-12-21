# 2026-12-18 — Základ platformy a identita klienta

## Cíl session
Nastavit směr: Evida jako základní platforma připravená na rozšíření, AML jako první modul. Doplnit compliance požadavky.

## Dohodnuto (Vašek)
- Název produktu: **Evida**. Aplikace i dokumentace v češtině.
- AML modul je hlavní motivace a aktuální potřeba.
- Kolem něj postavit základ, aby aplikace mohla růst o další moduly.
- Od začátku je potřeba identifikace / evidence klienta s klíčem, přes který se vše propojuje.
- V prvních verzích žádná velká automatizace: místo automatického mazání aplikace upozorní, co se má podle data ukončení vztahu vymazat (→ ADR 0002).
- AML mockup existuje a je potřeba ho dotáhnout (Vašek dodá).
- Aplikace musí být compliant s GDPR a požadavky na informační bezpečnost — např. ukládání kopií občanských průkazů: EU region, automatický výmaz, šifrování při přenosu i v klidu. Viz `../../00-context/compliance.md`.

## Prozkoumané varianty (návrh Clauda, zatím nerozhodnuto)
- **Jádro vs. moduly:** jádro = subjekty/klienti, dokumenty, lhůty a úkoly, uživatelé a role, auditní stopa. Moduly (AML první) se věší na klíč klienta a využívají služby jádra.
- **Klíč klienta:** interní ID (UUID/ULID) jako jediný klíč, přes který se vše propojuje. Externí identifikátory (IČO, DIČ, rodné číslo, čísla dokladů) jako typované atributy, ne klíče: IČO nemá každý klient a rodné číslo je citlivý údaj.
- **Subjekt vs. role:** AML vyžaduje identifikovat nejen klienta, ale i skutečné majitele, jednající osoby a statutáry, kteří se mohou opakovat u více klientů. Osoby a firmy evidovat jako **subjekty**; „klient“, „skutečný majitel“, „zástupce“ jsou **role/vazby** mezi nimi.
- **Retence řízená událostí:** výmaz dokumentů se neplánuje od nahrání, ale od události (ukončení obchodního vztahu + 10 let dle § 16 AML zákona). Jádro proto potřebuje evidenci životního cyklu klienta a plánovač výmazů.
- Možné budoucí integrace: ARES (právnické osoby), evidence skutečných majitelů.

## Kandidáti na rozhodnutí → ADR
- [ ] Modulární platforma: jádro + moduly
- [ ] Identita klienta: interní klíč + model subjekt/role
- [x] Výmaz dat upozorněním, ne automaticky → ADR 0002 (Navrženo)
- [ ] Ukládání dokumentů: GCS v EU, šifrování, retence řízená aplikací
- [ ] Hosting v EU regionu

## Nové otevřené otázky
- Viz otevřené otázky #4–#9.
