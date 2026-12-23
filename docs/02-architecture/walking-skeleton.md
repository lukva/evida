# Walking skeleton — první úkol pro build agenta

Cíl: tenký řez napříč celým systémem, který ověří rizikové části (přihlášení s MFA, šifrované RČ, dokument v úložišti, auditní stopa, úloha na pozadí, nasazení) na skutečné infrastruktuře. Žádná AML logika.

Před začátkem přečti: `CLAUDE.md`, `docs/00-context/`, `docs/02-architecture/` (concern map, ADR 0003–0014, domain-model.md, modules.md, threat-model.md).

## Rozsah

### 1. Repozitář a lokální běh
- Privátní GitHub repozitář. Python 3.12+, Django, závislosti zamčené přes `uv` (s hashi).
- Django projekt s aplikacemi `core`, `aml`, `integrations` (ADR 0012); `aml` a `integrations` zatím prázdné.
- `import-linter`: `core` nesmí importovat `aml`.
- `docker compose` pro lokální běh: aplikace, PostgreSQL, MinIO.
- Nastavení přes proměnné prostředí; tajemství nikdy v repozitáři.

### 2. Infrastruktura (Terraform, ADR 0014)
Projekt `evida-518416`, region `europe-west1` (ADR 0006), stav v bucketu `evida-tf-state`, každá vrstva pod vlastním prefixem. Terraform 1.11 nebo novější.

**Vrstva `bootstrap`** (`infra/terraform/bootstrap/`, spouští správce lokálně):
- Zapnutí API, budget (ekvivalent 20 USD měsíčně) a e-mailový notifikační kanál.
- Workload Identity Federation pro GitHub, servisní účet CI a servisní účet Cloud Run s minimálními rolemi; žádné JSON klíče.
- Cloud SQL PostgreSQL `db-f1-micro`, **automatické zálohy a PITR zapnuté** (pokud micro instance PITR neumožní, zapsat a nahradit noční zálohou na vyžádání).
- Dva databázoví uživatelé, aplikační a migrační. Hesla generuje Terraform a ukládá do Secret Manageru, do stavu se nezapisují.
- Secret Manager: prázdné secrety `DJANGO_SECRET_KEY`, `BIRTH_NUMBER_KEY`, `BIRTH_NUMBER_HMAC_KEY`; hodnoty vkládá správce ručně.
- Bucket na dokumenty: uniform access, vynucená prevence veřejného přístupu, soft delete 7 dní, verzování vypnuté (ADR 0010, ADR 0013).
- Bucket na archiv auditu: třída Archive, retention policy nastavená, **nezamknutá** (ADR 0008).

**Vrstva `platform`** (`infra/terraform/platform/`, spouští CI):
- Artifact Registry, Cloud Run služba a joby, Cloud Scheduler, monitoring a alerty (část 5).

Součástí je krátký návod k prvnímu nasazení: spuštění `bootstrap`, vložení tajemství, spuštění `platform`.

### 3. CI/CD (GitHub Actions)
- Na PR: ruff, pytest, import-linter, pip-audit.
- Na PR se změnou infrastruktury: kontrola formátu a validace Terraformu, bez přístupu do GCP.
- Po merge do `main`: Terraform `platform` → build image → Artifact Registry → Cloud Run Job s migracemi (migrační uživatel databáze) → nasazení Cloud Run služby. Přístup do GCP přes Workload Identity Federation, jen z větve `main`.

### 4. Aplikace — jeden průchod
1. **Přihlášení**: django-allauth, povinné TOTP při prvním přihlášení, Argon2, timeout 90 minut (ADR 0009). První admin se zakládá management commandem spuštěným jako Cloud Run Job.
2. **Subjekt**: formulář pro fyzickou osobu (jméno, datum narození, rodné číslo). RČ uložené šifrovaně + HMAC otisk (ADR 0007, ADR 0010). Pole nesou třídu C1–C3 (ADR 0011).
3. **Obchodní vztah**: založení vztahu ke klientskému subjektu (datum zahájení).
4. **Dokument**: nahrání kopie dokladu (PDF/JPG/PNG, max 20 MB) přes rozhraní `DocumentStorage` do bucketu; název objektu = UUID; datum platnosti dokladu.
5. **Zobrazení dokumentu**: streamování přes Django s `Cache-Control: no-store`; žádné podepsané URL.
6. **Auditní stopa**: `AuditEvent` pro přihlášení, založení subjektu, vztahu a dokumentu, zobrazení detailu subjektu a dokumentu; hash chain; databázová role aplikace bez `UPDATE`/`DELETE` na tabulce auditu (ADR 0008).
7. **Lhůta → úkol**: noční Cloud Run Job (Cloud Scheduler) projde dokumenty a pro doklad s platností do 30 dní vytvoří úkol; úvodní stránka zobrazí přehled úkolů (modules.md).

### 5. Provoz
- Strukturované logy bez osobních údajů; Error Reporting; uptime check; e-mailový alert na 5xx a na selhání noční úlohy.

## Akceptační kritéria
- [ ] `docker compose up` spustí aplikaci lokálně a průchod 1–7 funguje proti Postgres a MinIO.
- [ ] CI je zelené; porušení `import-linter` CI zastaví.
- [ ] Merge do `main` nasadí aplikaci na Cloud Run bez ručního kroku; migrace běží jako Cloud Run Job.
- [ ] Uživatel bez nastaveného TOTP se nedostane dál než na nastavení MFA.
- [ ] V databázi není RČ v čitelné podobě; vyhledání subjektu podle RČ funguje přes HMAC (`test_S10_...`, `test_S3_...`).
- [ ] Žádný log ani URL neobsahuje hodnotu C3 pole (`test_S10_...`).
- [ ] Každá akce z průchodu 1–6 vytvoří právě jeden `AuditEvent`; ověření hash chainu projde (`test_S7_...`).
- [ ] Pokus aplikace o `UPDATE` nebo `DELETE` v tabulce auditu selže.
- [ ] Bucket dokumentů nejde zveřejnit; dokument nejde stáhnout jinak než přes aplikaci.
- [ ] Noční úloha vytvoří úkol pro doklad s blížící se platností; úkol je na úvodní stránce.
- [ ] Na Cloud SQL jsou zapnuté automatické zálohy (a PITR, nebo zapsaná náhrada).
- [ ] Ve stavu Terraformu ani v repozitáři není žádná hodnota tajemství, ani heslo k databázi.
- [ ] Servisní účet CI nepřečte hodnoty tajemství, obsah bucketů s dokumenty a auditem ani stav vrstvy `bootstrap`.
- [ ] Budget existuje a má nastavená upozornění.
- [ ] Veškerá data v produkci jsou testovací (do převodu projektu na firmu).

## Mimo rozsah
AML checklist, prověrky (sankce, PEP), ARES, retence a výmaz, role kromě admina a uživatele, export auditu do archivu, právnické osoby a role ve vztahu, staging.

## Navazující milníky (orientačně, 3–4 týdny)
1. Walking skeleton (tento dokument).
2. Jádro evidence: právnické osoby, identifikátory, role ve vztahu, ARES, vyhledávání, role a oprávnění.
3. AML checklist (podle mockupu): identifikace, kontrola, PEP a ESM ručně s podporou, hodnocení rizika, verzovaná šablona.
4. Prověrky proti sankčním seznamům, AML lhůty, retence a úkoly k výmazu, export auditu do archivu.
5. Zpevnění: test obnovy ze zálohy, revize compliance matice, příprava předání firmě.
