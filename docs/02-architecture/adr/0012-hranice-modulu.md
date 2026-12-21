# 0012. Hranice modulů: `core`, `aml`, `integrations`

- **Stav:** Přijato
- **Datum:** 2026-12-20
- **Rozhodli:** Vašek

## Kontext
Evida je platforma s jádrem a moduly; AML je první modul, další přijdou. Kód píší převážně AI agenti, kteří bez vynucené hranice přirozeně míchají logiku modulů do jádra.

## Zvažované varianty
1. **Jedna Django aplikace** — nejrychlejší start, za rok propletenec.
2. **Jádro + modulové Django aplikace s vynuceným směrem závislostí** — zvoleno.
3. **Samostatné služby** — v rozporu s ADR 0004; pro 5 uživatelů nesmysl.

## Rozhodnutí
- Django aplikace: `core`, `aml`, `integrations` (obsah v `../modules.md`).
- **Závislosti jen směrem k jádru:** `aml` → `core`, `aml` → `integrations`; `core` nikdy neimportuje `aml`. Vynuceno kontrolou importů v CI (import-linter).
- Moduly volají jádro **jen přes servisní vrstvu**, nesahají přímo do jeho modelů (navazuje na ADR 0008: audit zobrazení žije v servisní vrstvě).
- **Lhůty jsou obecná služba jádra.** Moduly registrují své typy lhůt; jádro je hlídá a posílá upozornění.
- `integrations` obsahuje jen adaptéry na externí zdroje (ARES, sankční seznamy, PEP), bez doménové logiky.
- Komunikace mezi moduly v rámci procesu (volání servisní vrstvy, jednoduché události), žádná fronta zpráv.

## Důsledky
- Další modul = nová Django aplikace, která dostane subjekty, vztahy, dokumenty, lhůty a audit zadarmo.
- Agenti mají hranici vynucenou nástrojem, ne jen instrukcí.
- Mírně víc struktury na začátku (servisní rozhraní jádra).

## Dopad na compliance
Audit a klasifikace dat jsou v jádře, takže je každý modul dědí (S7, ADR 0011).
