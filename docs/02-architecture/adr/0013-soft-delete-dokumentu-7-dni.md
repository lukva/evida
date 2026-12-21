# 0013. Soft delete dokumentů na 7 dní

- **Stav:** Přijato
- **Datum:** 2026-12-20
- **Rozhodli:** Vašek
- **Nahrazuje:** bod „Soft delete vypnutý“ v ADR 0010

## Kontext
ADR 0010 vypnulo soft delete bucketu, aby výmaz podle retence objekt okamžitě odstranil. Důsledek: omylem smazaný dokument (chyba v kódu, chyba uživatele) nelze obnovit, protože bucket nemá jinou zálohu.

## Rozhodnutí
- Soft delete bucketu s dokumenty **zapnutý na 7 dní**. Verzování zůstává vypnuté.
- Výmaz podle retence (ADR 0002) tedy fyzicky proběhne nejpozději do 7 dnů od provedení v aplikaci.

## Důsledky
- Omyl jde do 7 dnů vrátit (obnova smazaného objektu).
- Výmaz je dokončen do 7 dnů — pro zálohy běžně přijímaná lhůta; uvést v záznamech o činnostech zpracování.

## Dopad na compliance
- G3: výmaz proběhne v přiměřené lhůtě (7 dní). S8: ochrana proti ztrátě dokumentů.
