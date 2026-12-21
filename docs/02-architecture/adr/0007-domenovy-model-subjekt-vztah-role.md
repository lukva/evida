# 0007. Doménový model: subjekt, obchodní vztah, role

- **Stav:** Přijato
- **Datum:** 2026-12-19
- **Rozhodli:** Vašek

## Kontext
AML vyžaduje identifikovat a kontrolovat nejen klienta, ale i skutečné majitele, jednající osoby a statutární orgány. Tytéž osoby se mohou opakovat u více klientů. Retence podle § 16 AML zákona běží od ukončení **obchodního vztahu**; klient se může po ukončení vztahu vrátit (nový vztah). Typy klientů: fyzická osoba, fyzická osoba podnikatel, právnická osoba. Svěřenské fondy se nevedou.

## Zvažované varianty
1. **Klient jako jedna entita** s podřízenými záznamy osob — jednoduché, ale stejná osoba existuje vícekrát, prověřuje se vícekrát, nelze ji sledovat napříč klienty.
2. **Subjekt + obchodní vztah + role** — zvoleno.
3. **Obecný party model s dynamickými atributy** — zbytečná složitost.

## Rozhodnutí
- `Subject` — fyzická nebo právnická osoba. **Interní UUID je jediný klíč**, přes který se vše propojuje. Typ: `natural_person`, `legal_entity`; podnikatel je `natural_person` s identifikátorem IČO.
- `SubjectIdentifier` — externí identifikátory jako typované hodnoty (IČO, DIČ, rodné číslo, číslo dokladu…), nikdy jako klíč. IČO je unikátní.
- `BusinessRelationship` — obchodní vztah s klientským subjektem; datum zahájení a ukončení. Jeden subjekt může mít více vztahů v čase.
- `RelationshipRole` — subjekt v roli ve vztahu (skutečný majitel, jednající osoba, statutární orgán…), s platností od–do.
- **Data AML modulu (identifikace, kontroly, hodnocení rizika, dokumenty) visí na `BusinessRelationship`**, ne na subjektu.
- **Rodné číslo** se ukládá šifrovaně; pro vyhledávání a hlídání duplicit slouží HMAC otisk (blind index). Nikdy v logu ani URL.

## Důsledky
- Jedna osoba = jeden subjekt = jedna prověrka proti sankčním seznamům a PEP, přehled napříč klienty.
- Opakovaný příchod klienta = nový vztah s vlastní retenční lhůtou.
- **Pravidlo výmazu:** po uplynutí retence vztahu se vymažou jen data, role a dokumenty patřící k tomuto vztahu. Subjekt sám jde k výmazu až tehdy, když nemá žádný vztah ani roli s běžící retencí.
- Údaje subjektu se v čase mění (adresa, doklad) → identifikace ve vztahu si drží **snímek** údajů platných v okamžiku identifikace.

## Dopad na compliance
- A1: retence per vztah odpovídá § 16.
- G2/S10: rodné číslo šifrované, minimalizované.
- G3: pravidlo výmazu sdílených subjektů.

## Revize
Pokud by firma začala obsluhovat svěřenské fondy nebo jiné typy (nový typ subjektu).
