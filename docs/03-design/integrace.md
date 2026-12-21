# Integrace s externími zdroji

Stav k 2026-12-20. Adaptéry žijí v Django aplikaci `integrations` (ADR 0012); o výsledku prověrky rozhoduje `aml`.

| Zdroj | Co dává | Formát / přístup | Ve v1 | Poznámka |
|---|---|---|---|---|
| **ARES** | údaje o právnických osobách a podnikatelích podle IČO | veřejné REST API | automaticky | předvyplnění subjektu podle IČO |
| **Sankční seznam EU** (konsolidovaný seznam finančních sankcí, FSF) | osoby a subjekty pod finančními sankcemi EU | XML / CSV; stažení robotem vyžaduje bezplatný účet EU Login (URL s tokenem) | automaticky, denní stažení | zdroj: Evropská komise, FSF |
| **Vnitrostátní sankční seznam ČR** (zákon č. 1/2023 Sb.) | osoby na českém sankčním seznamu | CSV v otevřených datech MZV | automaticky, denní stažení | zdroj: MZV, otevřená data |
| **Sankční seznam OSN** | konsolidovaný seznam Rady bezpečnosti OSN | XML (veřejně) | automaticky, denní stažení | ověřit při implementaci |
| **PEP** | — | veřejný jmenný seznam PEP v ČR neexistuje; FAÚ zveřejňuje **vnitrostátní seznam funkcí PEP** (příloha 1 metodického pokynu FAÚ č. 7) | ručně s podporou | čestné prohlášení klienta s vysvětlením pojmu PEP + kontrola uživatelem; odkaz na seznam funkcí; výsledek se zaznamená |
| **Evidence skutečných majitelů (ESM)** | skuteční majitelé právnických osob | od prosince 2025 veřejnosti nepřístupná; povinné osoby mají **dálkový přístup** přes webové rozhraní Ministerstva spravedlnosti (automatizovaná žádost) | ručně s podporou | uživatel ověří v ESM, Evida dá odkaz, uloží výsledek a nahraný výpis; případná nesrovnalost jako položka checklistu |

## Prověrka proti sankčním seznamům
- Noční Cloud Run Job stáhne seznamy, uloží je jako snímek s datem a verzí zdroje.
- Prověřují se všechny subjekty s aktivním vztahem nebo rolí (klient, skutečný majitel, jednající osoba), ne jen nově zakládaní.
- Shoda podle jména a data narození (fuzzy, bez diakritiky); **výsledek je jen podnět** — o skutečné shodě rozhoduje uživatel a rozhodnutí se zaznamená (kdo, kdy, s odůvodněním).
- Možná shoda u existujícího klienta vytvoří úkol pro pověřenou osobu.
- Selhání stažení → alert (concern map: monitoring) a úkol, protože prověrka proti starému seznamu je riziko.

## Komerční zdroje
Komerční PEP / sankční databáze: `deferred` — návrat, pokud ruční PEP kontrola nebude stačit nebo to vyžádá firma.

## Zdroje
- [MZV — Vnitrostátní sankční seznam (otevřená data, CSV)](https://mzv.gov.cz/jnp/cz/o_ministerstvu/otevrena_data/index_5.html)
- [Evropská komise — FSF, příručka](https://circabc.europa.eu/d/a/workspace/SpacesStore/9cf02a9e-7604-4178-a21d-d0b6bdcb4114/MA_FSF_EN.pdf)
- [FAÚ — Metodický pokyn č. 7, vnitrostátní seznam funkcí PEP](https://fau.gov.cz/files/mp-c-7-opatreni-vuci-pep-vnitrostatni-seznam-funkci-pep.pdf)
- [ČNB — dohledová zjištění AML/CFT (čestné prohlášení PEP)](https://CNB.cz/export/sites/cnb/cs/dohled-financni-trh/.galleries/vykon_dohledu/dohledova_zjisteni_AML_CFT/dohledova_zjisteni_AML_CFT.pdf)
- [Portál veřejné správy — Zřízení dálkového přístupu do ESM](https://portal.gov.cz/sluzby-vs/S15877)
- [FAÚ — Souhrnné informace k ESM](https://www.fau.gov.cz/assets/cs/cmsmedia/Souhrnn%c3%a9%20informace%20k%20ESM.pdf)
