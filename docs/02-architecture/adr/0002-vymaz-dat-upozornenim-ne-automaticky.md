# 0002. Výmaz dat po uplynutí retence: upozornění a ruční výmaz, ne automatika

- **Stav:** Přijato (2026-12-20)
- **Datum:** 2026-12-18
- **Rozhodli:** Vašek (směr), Claude (formulace)

## Kontext
Údaje a doklady z AML identifikace se uchovávají 10 let od ukončení obchodního vztahu (§ 16 AML zákona, požadavek A1). GDPR vyžaduje, aby se data po uplynutí lhůty skutečně vymazala (G3). V prvních verzích nechceme velkou automatizaci: automatický výmaz je nevratný a chyba v datu ukončení vztahu nebo v pravidlech by smazala data, která firma ze zákona musí mít.

## Zvažované varianty
1. **Automatický výmaz** podle plánovaného termínu — pro: nic se nezapomene; proti: nevratné, chyba v datech = porušení AML, náročnější na otestování.
2. **Upozornění + ruční výmaz** — pro: jednoduché, člověk má kontrolu, chyby se zachytí; proti: riziko, že upozornění nikdo nevyřeší.
3. **Nic, řešit mimo aplikaci** — proti: porušení G3, nedoložitelné.

## Rozhodnutí
V prvních verzích Evida **nemaže data automaticky**. Ke každému klientovi eviduje datum ukončení obchodního vztahu a z něj a z retenční lhůty typu dokumentu vypočítá **termín výmazu**. Když termín nastane, aplikace vytvoří **úkol** (kdo, co, do kdy, stav) s přesným seznamem toho, co je potřeba vymazat. Úkoly jsou obecná služba jádra (viz `../modules.md`). Výmaz provede uživatel v aplikaci jedním potvrzeným krokem; aplikace výmaz provede a **zaznamená do auditní stopy** (kdo, kdy, co, na základě jakého termínu).

## Důsledky
- Jádro potřebuje: datum ukončení vztahu u klienta, retenční pravidla podle typu dokumentu, výpočet termínu výmazu, seznam „k výmazu“ a upozornění.
- Nevyřešený úkol se nesmí ztratit: zůstává v přehledu „po termínu“ a je zvýrazněný; e-mailová eskalace ve v1 není.
- Úkol k výmazu se uzavře až provedením výmazu v aplikaci, ne ručním odškrtnutím.
- Výmaz musí zahrnout i odvozené kopie (náhledy, exporty); u záloh se data vytratí s jejich retencí — tu je třeba definovat.
- Pozdější přechod na automatický výmaz bude nové ADR, které toto nahradí; datový model se nemění.

## Dopad na compliance
- A1: data se nesmažou dřív, než zákon dovoluje — o výmazu rozhoduje člověk.
- G3: výmaz se reálně provede a je doložitelný z auditní stopy.
- S7: každý výmaz je v auditní stopě.

## Poznámky k implementaci
- Upozornění minimálně v aplikaci (přehled „k výmazu“); e-mail volitelně.
- Dokument se maže včetně objektu v úložišti, ne jen záznamu v databázi; metadata o tom, že dokument existoval a byl smazán, zůstávají v auditní stopě bez osobních údajů.
