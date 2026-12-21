# 0011. Klasifikace dat: tři třídy C1–C3 a pravidla pro exporty

- **Stav:** Přijato
- **Datum:** 2026-12-20
- **Rozhodli:** Vašek

## Kontext
Kritičnost L (AML, doklady totožnosti). Z klasifikace plyne, co se šifruje, loguje, smí exportovat a co nesmí do logů. Musí být jednoduchá, aby ji agenti i lidé dodržovali.

## Rozhodnutí
| Třída | Co do ní patří | Pravidla |
|---|---|---|
| **C3 Zvlášť citlivé** | rodné číslo, čísla dokladů, kopie dokladů totožnosti | šifrování navíc (RČ v DB, ADR 0010); zobrazení vždy auditované; **nikdy** v logu, URL, e-mailu ani názvu souboru |
| **C2 Osobní údaje** | jméno, adresa, datum narození, kontakty, role ve vztahu, hodnocení rizika, výsledky prověrek PEP a sankcí, smlouvy | výchozí šifrování; zobrazení detailu auditované; v logu jen UUID |
| **C1 Interní** | číselníky, nastavení, auditní stopa (bez osobních údajů), veřejné údaje firem z ARES | běžné zacházení |

- Každé pole modelu nese třídu v kódu (metadata pole); automatický test hlídá, že C3 pole se nedostane do logu ani URL.
- **Exporty:**
  - žádný hromadný export ani export do tabulek v aplikaci,
  - dokumenty se zobrazují v prohlížeči s hlavičkami `Cache-Control: no-store`,
  - stažení jednotlivého dokumentu jen pro pověřenou osobu pro AML, s povinným důvodem (např. žádost FAÚ, žádost subjektu podle čl. 15 GDPR); zapisuje se do auditní stopy,
  - úplný export dat (ukončení používání Evidy) je provozní postup admina (dump databáze a bucketu), ne funkce aplikace.
- Ochrana proti screenshotům se **nedělá** (nelze spolehlivě, obchází ji fotoaparát).
- Zálohy databáze (obsahují C2 data čitelně): šifrování záloh Cloud SQL od Googlu + přístup jen přes GCP projekt — přijato jako dostatečné.

## Důsledky
- Kontrola stažení na jednom člověku (pověřená osoba); každé vynesení dat doložené.
- Při kontrole ÚOOÚ lze doložit, kde jsou jaké údaje (třída u každého pole).

## Dopad na compliance
- Čl. 5 odst. 1 písm. f) a čl. 32 GDPR (integrita a důvěrnost), čl. 30 (podklad pro záznamy o činnostech zpracování), S7, S8, S10.
