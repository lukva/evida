# Compliance požadavky

Aplikace musí být od návrhu v souladu s AML zákonem, GDPR a požadavky na informační bezpečnost. Každý požadavek je označen:
- **Ověřeno** — opřeno o zdroj (uveden).
- **Předpoklad** — rozumný výchozí požadavek, je třeba potvrdit (právník, pověřenec pro ochranu osobních údajů, FAÚ metodika).

Toto není právní posouzení. Před spuštěním je potřeba revize právníkem.

## 1. AML (zákon č. 253/2008 Sb.)
| # | Požadavek | Stav | Zdroj |
|---|---|---|---|
| A1 | Údaje a doklady z identifikace a kontroly klienta se uchovávají **10 let** od ukončení obchodního vztahu (resp. od obchodu mimo obchodní vztah). | Ověřeno | § 16 AML zákona |
| A2 | Povinná osoba je oprávněna pořizovat kopie průkazů totožnosti; kopie musí být čitelná, obsahovat vyobrazení osoby a být uchovatelná po dobu dle § 16. | Ověřeno | § 8, § 10 odst. 4 AML zákona; metodický pokyn FAÚ č. 8 |
| A3 | Konkrétní rozsah AML povinností této firmy (podle typu povinné osoby dle § 2) je potřeba určit. | Předpoklad | otevřená otázka #2 |

**Důsledek pro návrh:** lhůta výmazu se nepočítá od nahrání dokumentu, ale od **ukončení obchodního vztahu** + 10 let (nebo jiná lhůta dle typu dokumentu). Systém tedy musí evidovat datum ukončení vztahu a z něj odvozovat termín výmazu.

**Přístup v prvních verzích (směr dle Vaška, viz ADR 0002):** žádné automatické mazání. Aplikace v termínu **upozorní**, co se má podle data ukončení vztahu vymazat, a výmaz provede oprávněný uživatel ručně. Provedení výmazu se zaznamená do auditní stopy.

## 2. GDPR (nařízení EU 2016/679)
| # | Požadavek | Stav |
|---|---|---|
| G1 | Právní základ zpracování je u AML údajů plnění právní povinnosti (čl. 6 odst. 1 písm. c), ne souhlas. Pro jiné účely (marketing apod.) zvlášť. | Předpoklad — potvrdit s právníkem |
| G2 | **Minimalizace údajů**: ukládat jen to, co účel vyžaduje (např. z OP jen údaje a kopii, které vyžaduje AML). | Předpoklad |
| G3 | **Omezení uložení**: každý typ údaje/dokumentu má definovanou retenční lhůtu a spouštěcí událost; po uplynutí se data musí skutečně vymazat (vč. záloh v rozumné lhůtě). V prvních verzích upozornění + ruční výmaz s doložením (ADR 0002). | Předpoklad |
| G4 | Pravděpodobně nutné **posouzení vlivu na ochranu osobních údajů (DPIA)** — rozsáhlé zpracování dokladů totožnosti. | Předpoklad — ověřit |
| G5 | **Záznamy o činnostech zpracování** (čl. 30) — aplikace by měla umět dodat podklady. | Předpoklad |
| G6 | Práva subjektů údajů (přístup, oprava, výmaz, omezení) — s výjimkami, kde AML ukládá povinnost uchovat. | Předpoklad |
| G7 | Smlouvy o zpracování (čl. 28) s poskytovateli cloudu a dalšími zpracovateli. | Předpoklad |
| G8 | Hlášení porušení zabezpečení do 72 hodin (čl. 33) — aplikace musí umožnit incident zjistit a doložit (logy). | Předpoklad |

## 3. Informační bezpečnost
| # | Požadavek | Stav |
|---|---|---|
| S1 | **Data v EU**: všechna data, zálohy i logy v EU regionu (Google Cloud `europe-west1` Belgie, ADR 0006). | Předpoklad — požadavek zadání |
| S2 | **Šifrování při přenosu**: TLS 1.2+ všude, včetně interní komunikace. | Předpoklad |
| S3 | **Šifrování v klidu**: výchozí šifrování cloudu; rodné číslo navíc šifrované na úrovni pole (ADR 0010). | Rozhodnuto |
| S4 | **Úložiště dokumentů**: Google Cloud Storage, neveřejný bucket, uniform bucket-level access, vynucená prevence veřejného přístupu, přístup jen přes aplikaci (bez podepsaných URL). | Rozhodnuto (ADR 0010) |
| S5 | **Retence a výmaz**: termín výmazu odvozený od události (A1/G3). V prvních verzích aplikace upozorní a výmaz provede uživatel (ADR 0002); automatický výmaz a lifecycle pravidla bucketu až později. | Předpoklad |
| S6 | **Řízení přístupu**: role, nejmenší nutná oprávnění, MFA/SSO pro uživatele. | Předpoklad |
| S7 | **Auditní stopa**: kdo, kdy, k jakému klientovi/dokumentu přistoupil a co změnil; neměnné logy. | Předpoklad |
| S8 | Zálohy šifrované, v EU, s otestovanou obnovou a definovanou retencí. | Předpoklad |
| S9 | Zákon č. 264/2025 Sb. o kybernetické bezpečnosti (NIS2) se vztahuje na poskytovatele regulovaných služeb podle vyhlášky č. 408/2025 Sb.; malá firma pravděpodobně mimo. Firma provede sebeidentifikaci a uloží záznam o posouzení. | Předpoklad |
| S10 | Rodné číslo a čísla dokladů nepoužívat jako klíče ani v URL a logech. | Předpoklad |

## Zdroje
- Zákon č. 253/2008 Sb., § 16 Uchovávání údajů povinnou osobou.
- Finanční analytický úřad, metodický pokyn č. 8 — Kopírování průkazů totožnosti pro účely AML zákona.
- ÚOOÚ — Prokazování totožnosti a zpracování osobních údajů (zásada minimalizace).
