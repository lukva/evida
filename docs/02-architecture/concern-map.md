# Concern map

Přehled všech oblastí, které musí architektura pokrýt. Udržuje se průběžně.

- **Status:** `decided` (rozhodl Vašek; one-way má ADR), `default` (standardní volba, přijatá), `assumed` (předpoklad, nepotvrzený), `open`, `deferred` (vědomě odloženo, s podmínkou návratu).
- **Reversibility:** `one-way` (drahé změnit), `two-way` (změnitelné za rozumnou cenu).
- **Depth:** podle sizingu v `../00-context/drivers.md` (škála S, kritičnost L, organizace S).

## Doména a data
| Concern | Status | Reversibility | Depth (S/M/L) | Decision or default | Notes / ADR |
|---|---|---|---|---|---|
| Doménový model: subjekt a role | decided | one-way | L | subjekt + obchodní vztah + role; AML data visí na vztahu | ADR 0007, domain-model.md |
| Klíč klienta a externí identifikátory | decided | one-way | L | interní UUID; identifikátory typované, RČ šifrovaně + HMAC | ADR 0007 |
| Klasifikace dat a osobní údaje | decided | one-way | L | třídy C1–C3 u každého pole; žádné hromadné exporty; stažení dokumentu jen pověřená osoba s důvodem | ADR 0011 |
| Retence a výmaz | decided | two-way | L | lhůta od ukončení vztahu; v1 úkol k výmazu + ruční výmaz; soft delete dokumentů 7 dní | ADR 0002, ADR 0013 |
| Rezidence dat | decided | one-way | L | EU | compliance S1 |
| Jazyk identifikátorů v kódu | decided | one-way | S | kód anglicky, UI česky, glosář mapuje pojem → identifikátor | drivers.md |

## Identita a přístup
| Concern | Status | Reversibility | Depth (S/M/L) | Decision or default | Notes / ADR |
|---|---|---|---|---|---|
| Tenancy | decided | one-way | L | single-tenant, instance na firmu | ADR 0003 |
| Autentizace | decided | one-way | L | Django auth + allauth MFA (TOTP povinné), Argon2, timeout 90 min, reset přes admina | ADR 0009 |
| Reset hesla e-mailem | deferred | two-way | S | návrat: až se aplikace osvědčí a firma o to požádá | ADR 0009 |
| Autorizace | default | two-way | L | role Uživatel, Pověřená osoba AML (dokončení AML kontroly, stahování, výmazy), Admin (uživatelé, číselníky); kombinovatelné; bez omezení po klientech | — |
| Auditní stopa | decided | one-way | L | vlastní append-only `AuditEvent`, bez osobních údajů, loguje i zobrazení; hash chain; denní export do GCS Archive se zámkem retence | ADR 0008 |
| Identita služeb a tajemství | default | two-way | L | vlastní servisní účet Cloud Run s minimálními rolemi; žádné JSON klíče | — |

## Struktura aplikace
| Concern | Status | Reversibility | Depth (S/M/L) | Decision or default | Notes / ADR |
|---|---|---|---|---|---|
| Architektonický styl | decided | one-way | S | modulární monolit, jeden kontejner | ADR 0004 |
| Jazyk a framework | decided | one-way | S | Python + Django | ADR 0005 |
| Hranice modulů (jádro × AML) | decided | one-way | M | Django aplikace `core`, `aml`, `integrations`; závislosti jen směrem k `core` (import-linter); lhůty obecné v `core` | ADR 0012, modules.md |
| AML checklist: pořadí, závislosti, verzování šablony | decided | two-way | M | volné pořadí; povinné položky před dokončením; několik závislostí; šablona v kódu, verzovaná; vyplněný checklist nese verzi | modules.md |
| Styl UI / API | default | two-way | S | Django šablony + HTMX; bez SPA; bez veřejného API ve v1 | — |
| Úlohy na pozadí (lhůty, kontroly seznamů) | default | two-way | S | Cloud Scheduler + Cloud Run Jobs (Django management commands) | ADR 0004 |

## Úložiště
| Concern | Status | Reversibility | Depth (S/M/L) | Decision or default | Notes / ADR |
|---|---|---|---|---|---|
| Primární databáze | decided | one-way | S | PostgreSQL (na GCP Cloud SQL, db-f1-micro) | ADR 0004; Firestore zvážen a zamítnut 2026-12-19 (nefunguje s Django ORM, není přenositelný, doména je relační) |
| Dokumenty a šifrování | decided | two-way | L | Cloud Storage, výchozí šifrování, soft delete a verzování vypnuté, stahování přes Django; RČ šifrované klíčem ze Secret Manageru | ADR 0010 (původně hodnoceno jako one-way; při malém objemu lze šifrování přidat později) |
| Obálkové šifrování dokumentů (KMS, crypto-shredding) | deferred | two-way | L | návrat: zálohy mimo projekt, nasazení u jiné firmy, nebo požadavek bezpečnostního posouzení | ADR 0010 |
| Vyhledávání | default | two-way | S | Postgres `unaccent` + `pg_trgm`; RČ přesnou shodou přes HMAC | — |

## Integrace
| Concern | Status | Reversibility | Depth (S/M/L) | Decision or default | Notes / ADR |
|---|---|---|---|---|---|
| ARES | decided | two-way | S | v1 ano | drivers.md |
| Sankční seznamy | decided | two-way | M | EU FSF, vnitrostátní seznam ČR (MZV CSV), OSN; denní stažení, prověrka všech aktivních subjektů, rozhoduje uživatel | integrace.md |
| PEP | decided | two-way | M | veřejný jmenný seznam neexistuje → čestné prohlášení + ruční kontrola s odkazem na seznam funkcí FAÚ; výsledek zaznamenán | integrace.md |
| Komerční PEP / sankční databáze | deferred | two-way | M | návrat: ruční PEP nestačí nebo to vyžádá firma | integrace.md |
| Ostatní zdroje (ESM apod.) | decided | two-way | S | ESM přes dálkový přístup povinné osoby: ruční ověření, odkaz, nahrání výpisu | integrace.md |
| Upozornění a úkoly | decided | two-way | M | úkoly v jádře (kdo, co, do kdy, stav); přehled na úvodní stránce; bez e-mailu ve v1 | ADR 0002, modules.md |

## Infrastruktura
| Concern | Status | Reversibility | Depth (S/M/L) | Decision or default | Notes / ADR |
|---|---|---|---|---|---|
| Hosting a region | decided | one-way | S | Google Cloud, Cloud Run, region europe-west1 (Belgie) | ADR 0004, ADR 0006 |
| Přenositelnost na jiný server | decided | one-way | S | standardní závislosti (Postgres, S3 rozhraní, abstrakce klíčů); mimo GCP docker compose | ADR 0004 |
| Infrastruktura jako kód | decided | two-way | S | Terraform, stav v GCS bucketu; vrstvy `bootstrap` (ručně) a `platform` (CI), tajemství mimo stav, heslo k DB generuje Terraform | ADR 0014, walking-skeleton.md |
| Prostředí | default | two-way | S | lokální (docker compose: Postgres, MinIO) + produkce GCP; testování v produkci s testovacími daty | — |
| Staging | deferred | two-way | S | návrat: před předáním firmě / před ostrými daty | — |
| Síťová expozice | default | two-way | L | Cloud Run veřejné HTTPS, HSTS, bezpečnostní hlavičky; Cloud SQL přes vestavěné připojení (Auth Proxy, IAM, SSL), bez autorizovaných sítí; bez IP allowlistu (cena LB + Cloud Armor) | threat-model.md |
| Tajemství a klíče | default | two-way | L | Secret Manager: Django SECRET_KEY, klíč pro RČ, HMAC klíč; klíč pro RČ měnit jen s migrační úlohou | ADR 0010 |

## Dodání
| Concern | Status | Reversibility | Depth (S/M/L) | Decision or default | Notes / ADR |
|---|---|---|---|---|---|
| Repozitář | decided | two-way | S | privátní GitHub repozitář (účet Vaška), jeden repozitář | — |
| CI/CD | default | two-way | S | GitHub Actions: ruff, pytest, import-linter, pip-audit, build do Artifact Registry (europe-west1), deploy na Cloud Run po merge do `main`; přístup do GCP přes Workload Identity Federation | — |
| Migrace DB | default | two-way | S | Django migrace jako Cloud Run Job před nasazením; destruktivní změny expand–contract | — |

## Provoz
| Concern | Status | Reversibility | Depth (S/M/L) | Decision or default | Notes / ADR |
|---|---|---|---|---|---|
| Logy, monitoring, alerting | default | two-way | S | Cloud Logging strukturovaně bez osobních údajů; Error Reporting; uptime check; e-mail alert na 5xx, selhané úlohy, změny IAM | S10 |
| Zálohy a obnova | default | two-way | L | Cloud SQL automatické denní zálohy + PITR (ověřit při zakládání instance na db-f1-micro); dokumenty soft delete 7 dní; test obnovy čtvrtletně jako doklad | ADR 0013 |
| Záloha mimo GCP projekt | deferred | two-way | L | návrat: při předání firmě | ADR 0010 |
| Vlastník provozu | decided | two-way | S | Vašek | drivers.md |
| Vlastnictví GCP projektu a billingu | decided | two-way | M | testovací fáze: účet Vaška; při předání převést projekt do organizace a billingu firmy. Reálná data klientů až po převodu (předpoklad) | — |
| Druhá osoba s nouzovým přístupem do GCP | deferred | two-way | M | návrat: při předání firmě | ADR 0009 |

## Kvalita
| Concern | Status | Reversibility | Depth (S/M/L) | Decision or default | Notes / ADR |
|---|---|---|---|---|---|
| Testovací strategie | default | two-way | S | pytest + pytest-django; důraz na servisní vrstvu (retence, checklist, audit, C3 mimo logy); testy nesou ID požadavku z compliance matice | compliance-matrix.md |
| Lokalizace | decided | two-way | S | čeština | — |

## Compliance a bezpečnost
| Concern | Status | Reversibility | Depth (S/M/L) | Decision or default | Notes / ADR |
|---|---|---|---|---|---|
| Regulatorní mapa | assumed | two-way | L | AML, GDPR; zákon č. 264/2025 Sb. (NIS2) se na malou firmu nejspíš nevztahuje — firma ověří kalkulačkou NÚKIB a uloží záznam o posouzení | compliance.md |
| Compliance matice (požadavek → plnění → doklad) | decided | two-way | L | vedena průběžně s každým ADR | compliance-matrix.md |
| Šifrování při přenosu a v klidu | default | two-way | L | TLS spravované Cloud Runem; SSL k DB; šifrování v klidu výchozí + RČ v DB | ADR 0010 |
| Threat model | decided | two-way | L | stručný threat model, aktualizovat při změně hranic důvěry | threat-model.md |
| Dodavatelský řetězec | default | two-way | M | zamčené závislosti s hashi (uv lock), pip-audit v CI, automatické PR s aktualizacemi, základní image připnutý na digest | — |
| Antivirová kontrola nahrávaných souborů | deferred | two-way | S | návrat: při rozšíření mimo interní uživatele | threat-model.md |

## Náklady
| Concern | Status | Reversibility | Depth (S/M/L) | Decision or default | Notes / ADR |
|---|---|---|---|---|---|
| Hlavní nákladové položky | decided | two-way | S | odhad ~11–13 USD/měs, hlavně Cloud SQL | ADR 0004 |
| Zastavování DB mimo pracovní dobu | decided | two-way | S | ne, DB běží nepřetržitě | ADR 0004 |
