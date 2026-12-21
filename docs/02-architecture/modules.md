# Moduly a jejich odpovědnosti

Zdroj rozhodnutí: ADR 0012.

```mermaid
flowchart LR
    aml[aml] --> core[core]
    aml --> integrations[integrations]
    future[další moduly] --> core
```
Popis: `aml` a budoucí moduly závisí na `core`; `aml` volá `integrations`. `core` nezávisí na žádném modulu.

## `core` — jádro
| Oblast | Co dělá |
|---|---|
| Subjekty a vztahy | evidence subjektů, identifikátorů, obchodních vztahů a rolí (ADR 0007) |
| Dokumenty | ukládání smluv, kopií dokladů a dalších dokumentů k obchodnímu vztahu; typ dokumentu, platnost (ADR 0010) |
| **Lhůty a úkoly** | obecná služba: typ lhůty (registruje ho modul nebo jádro), datum, opakování. Z lhůty vzniká **úkol**: co, kdo (výchozí řešitel podle typu, lze změnit), do kdy, stav (otevřený, v řešení, hotovo, zrušeno), vazba na vztah nebo subjekt. Přehled „blíží se / po termínu“ na úvodní stránce. Úkoly jen k datům v Evidě — řízení projektů zůstává v systému firmy. Některé úkoly (např. výmaz) se uzavřou až provedením akce. |
| Retence a výmaz | výpočet termínu výmazu, seznam k výmazu (ADR 0002) — sám je typ lhůty |
| Uživatelé a role | autentizace, role, admin (ADR 0009) |
| Auditní stopa | `AuditEvent` (ADR 0008) |

Typy lhůt jádra (příklady): platnost dokladu totožnosti, termín výmazu po retenci, smluvní lhůty.

## `aml` — modul AML
Dvě větve:
1. **AML checklist k obchodnímu vztahu** — identifikace a kontrola klienta, prověrky PEP a sankcí, hodnocení rizika. Položky se odškrtávají, u každé záznam kdo a kdy, případně dokument nebo výsledek prověrky.
2. **AML lhůty** — registruje do jádra své typy lhůt (např. pravidelná aktualizace kontroly klienta podle rizikovosti).

Checklist: volné pořadí, povinné položky musí být hotové před označením „AML kontrola dokončena“, několik závislostí (např. hodnocení rizika až po identifikaci a prověrkách). Šablona je v kódu a verzovaná; vyplněný checklist nese verzi šablony. Položky se upřesní podle mockupu (otevřená otázka #9).

## `integrations` — adaptéry
ARES, sankční seznamy, PEP. Vrací data, nerozhoduje; o výsledku prověrky rozhoduje `aml`.
