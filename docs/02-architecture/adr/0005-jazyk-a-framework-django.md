# 0005. Jazyk a framework: Python + Django

- **Stav:** Přijato
- **Datum:** 2026-12-19
- **Rozhodli:** Vašek

## Kontext
Aplikaci staví AI agenti a Vašek kód reviewuje a provozuje. Jde o interní aplikaci s formuláři, evidencí, adminem v omezeném rozsahu, českým UI a přihlašováním jménem, heslem a MFA.

## Rozhodnutí
Python + Django. Využít vestavěné části: ORM a migrace, autentizace, admin (pro číselníky a správu uživatelů), i18n/l10n (čeština). MFA přes prověřenou knihovnu (konkrétní volba v ADR o autentizaci).

## Důsledky
- Vašek zná Django dobře → efektivní review agentního kódu.
- Django admin pokryje „admin v omezeném rozsahu“ bez vlastního vývoje.
- Monolit s Django aplikacemi jako moduly (jádro, AML).

## Dopad na compliance
Prověřené bezpečnostní mechanismy frameworku (CSRF, hashování hesel, ochrana proti SQL injection) místo vlastních.
