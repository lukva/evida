# Compliance matice

Dohledatelnost: **požadavek → jak ho Evida plní → čím se to dokládá**. Slouží při kontrole (FAÚ, ÚOOÚ), auditu a pro správce při revizi aplikace. Požadavky jsou popsány v `../00-context/compliance.md`; zde je jejich naplnění.

Důležité: Evida firmě plnění povinností **usnadňuje a dokládá**, odpovědnost za plnění nese firma jako povinná osoba a správce. Matice proto rozlišuje, co dělá aplikace a co zůstává na procesech firmy.

Stav: `planned` (navrženo), `implemented` (hotovo), `verified` (ověřeno testem / revizí), `org` (řeší proces firmy, ne aplikace).

| Požadavek | Zdroj | Jak Evida plní | ADR / návrh | Doklad | Stav |
|---|---|---|---|---|---|
| A1 Uchování údajů 10 let od ukončení vztahu | § 16 AML zákona | retence per obchodní vztah, datum ukončení vztahu, upozornění k výmazu | ADR 0002, ADR 0007 | test výpočtu termínu výmazu; auditní stopa | planned |
| A2 Kopie průkazu totožnosti (čitelná, s vyobrazením, uchovatelná) | § 8, § 10 odst. 4 AML zákona; MP FAÚ č. 8 | nahrání dokumentu k identifikaci ve vztahu; šifrované úložiště | ADR 0004, ADR 0007 | — | planned |
| G2 Minimalizace údajů | čl. 5 GDPR | jen pole, která AML vyžaduje; RČ šifrovaně | ADR 0007 | revize datového modelu | planned |
| G3 Omezení uložení | čl. 5 GDPR | upozornění k výmazu, pravidlo výmazu sdílených subjektů | ADR 0002, ADR 0007 | auditní stopa výmazů | planned |
| S1 Data v EU | zadání | GCP europe-west1 | ADR 0006 | konfigurace infrastruktury | planned |
| S7 Auditní stopa (kdo, kdy, co, vč. prohlížení) | zadání; čl. 5 odst. 2 GDPR (odpovědnost) | append-only `AuditEvent`, hash chain, archiv se zámkem retence | ADR 0008 | test zápisu auditu u každé akce; ověření hash chainu | planned |
| G8 Doložení porušení zabezpečení | čl. 33 GDPR | audit přihlášení, zobrazení a exportů | ADR 0008 | — | planned |
| S3/S4 Šifrování v klidu, neveřejné úložiště | zadání; čl. 32 GDPR | GCS výchozí šifrování, prevence veřejného přístupu, stahování přes aplikaci; RČ šifrované v DB | ADR 0010 | konfigurace bucketu; test, že RČ v DB není v čitelné podobě | planned |
| S6 Řízení přístupu, MFA | zadání; čl. 32 GDPR | povinné TOTP, Argon2, omezení pokusů, timeout 90 min, reset přes admina | ADR 0009 | test vynucení MFA; audit přihlášení | planned |
| Klasifikace údajů (kde jsou jaké údaje) | čl. 30, čl. 32 GDPR | třída C1–C3 u každého pole modelu | ADR 0011 | výpis polí s třídami; test C3 mimo logy | planned |
| Kontrola vynášení dat | čl. 32 GDPR | žádné hromadné exporty; stažení jen pověřená osoba s důvodem, auditované | ADR 0011 | audit stažení | planned |
| S8 Šifrované zálohy v EU | čl. 32 GDPR | zálohy Cloud SQL šifrované Googlem, region EU, přístup jen přes GCP projekt | ADR 0004, ADR 0006, ADR 0011 | konfigurace záloh Cloud SQL | planned |
| Hodnocení rizik zpracování | čl. 32, čl. 35 GDPR | stručný threat model | threat-model.md | dokument | planned |
| Ochrana tajemství a oprávnění k infrastruktuře | čl. 32 GDPR | hodnoty tajemství jen v Secret Manageru, ne v kódu ani ve stavu Terraformu; oddělená práva správce a CI | ADR 0014 | revize Terraform kódu a stavu; výpis IAM rolí | planned |
| S10 RČ ne v klíčích, URL, logech | zadání | UUID klíče, blind index | ADR 0007 | test / revize logů | planned |

Pravidla:
- Každé nové ADR, které se dotýká compliance, přidá nebo upraví řádek zde.
- Testy, které ověřují požadavek, nesou jeho ID v názvu (např. `test_A1_...`), aby šlo doklad dohledat.
