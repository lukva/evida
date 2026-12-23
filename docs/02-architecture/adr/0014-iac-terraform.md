# 0014. Infrastruktura jako kód: Terraform ve dvou vrstvách, tajemství mimo stav

- **Stav:** Přijato
- **Datum:** 2026-12-23
- **Rozhodli:** Vašek

## Kontext
Infrastruktura Evidy se zakládá Terraformem se stavem v GCS (concern map, `walking-skeleton.md`). Projekt `evida-518416` s přiřazeným billing accountem a bucket pro stav `evida-tf-state` vznikly ručně. Zbývá určit:
- co Terraform spravuje, včetně budgetu, který patří billing accountu, ne projektu,
- s jakými oprávněními ho spouští CI,
- jak zajistit, aby se tajemství nedostala do proměnných ani do stavu. Terraform ukládá do stavu hodnoty atributů v čitelné podobě, i když v `tfvars` nejsou.

Při předání se projekt převede do organizace a billingu firmy (concern map), konfigurace proto nesmí být svázaná s jedním billing accountem.

## Zvažované varianty
1. **Jedna vrstva, vše spouští CI**: nejjednodušší, ale CI by potřebovalo práva k billingu, IAM a tajemstvím. Zamítnuto.
2. **Jedna vrstva, vše spouští člověk**: CI bez rizikových práv, ale každá změna infrastruktury je ruční krok. Zamítnuto.
3. **Dvě vrstvy: `bootstrap` ručně, `platform` z CI**: o něco více struktury, citlivá práva zůstávají u člověka. Zvoleno.

## Rozhodnutí

### Vrstvy
| Vrstva | Spouští | Obsah |
|---|---|---|
| `bootstrap` | správce lokálně, pod svým účtem | zapnutí API, budget, notifikační kanál, Workload Identity Federation, servisní účty a role, Secret Manager, buckety na dokumenty a archiv auditu, Cloud SQL včetně databáze, uživatelů a hesel |
| `platform` | GitHub Actions přes WIF | Artifact Registry, Cloud Run služba a joby, Cloud Scheduler, monitoring a alerty |

- Obě vrstvy mají stav v `evida-tf-state`, každá pod vlastním prefixem. CI nemá přístup k prefixu `bootstrap`.
- Servisní účet CI nemá práva k billing accountu, k IAM projektu, k hodnotám tajemství ani k obsahu bucketů s dokumenty a auditem.
- Mimo Terraform zůstávají projekt, jeho napojení na billing a bucket se stavem.

### Budget
- Budget je v `bootstrap`, omezený filtrem na projekt. ID billing accountu je proměnná.
- Částka: ekvivalent **20 USD měsíčně** (odhad nákladů je 11–13 USD, ADR 0004). Upozornění e-mailem při 50, 90 a 100 % a při prognóze nad 100 %.
- Budget pouze upozorňuje, útratu nezastaví. Automatické odpojení billingu se nezavádí.

### Tajemství
- **Hodnoty tajemství nesmí být v `tfvars`, kódu, výstupech, plánu ani ve stavu.** Jsou jen v Secret Manageru.
- **Heslo k databázi vytváří Terraform** ve vrstvě `bootstrap`: vygeneruje ho jako dočasnou (ephemeral) hodnotu a přes write-only atributy ho nastaví databázovému uživateli a uloží do Secret Manageru. Do stavu se nezapíše.
- **Ostatní tajemství** (`DJANGO_SECRET_KEY`, `BIRTH_NUMBER_KEY`, `BIRTH_NUMBER_HMAC_KEY`): Terraform založí prázdný secret a přístup k němu, hodnotu vloží správce mimo Terraform.
- Nepoužívá se resource `random_password`, atributy `password` a `secret_data` ani datové zdroje, které hodnotu tajemství čtou. Všechny by ji zapsaly do stavu.
- `tfvars` obsahují jen necitlivou konfiguraci. Soubory se skutečnými hodnotami se necommitují, v repozitáři je `terraform.tfvars.example`.

### Přístup do databáze
- Aplikace se do databáze přihlašuje **jménem a heslem**. Heslo dostává na GCP ze Secret Manageru, lokálně z proměnných prostředí. Kód aplikace je všude stejný (ADR 0004).
- Lokální vývoj používá vlastní databázi v `docker compose`, ne databázi na GCP.
- Výjimečný přístup z lokálního počítače do databáze na GCP jde přes **Cloud SQL Auth Proxy**, bez autorizovaných sítí. Smí ho jen správce.

### Bucket se stavem
Zapnuté verzování, uniform access, vynucená prevence veřejného přístupu, region `europe-west1` (ADR 0006), přístup jen správce a servisní účet CI.

## Důsledky
- Změny v `bootstrap` (nové API, role, secret, nastavení databáze) jsou ruční krok správce.
- Nové prostředí nepoběží, dokud správce nevloží hodnoty ostatních tajemství. Postup musí být zapsaný v návodu k nasazení.
- Dodržení pravidla o tajemstvích se kontroluje při review, automatický sken v CI se nezavádí.
- Zbytkové riziko: CI nasazuje kód, který běží pod servisním účtem aplikace. Jeho kompromitace se tak může nepřímo dostat k datům a tajemstvím. Zmírnění: WIF jen pro tento repozitář a větev `main`, která je chráněná.
- Při převodu na firmu se změní ID billing accountu a budget se založí znovu.

## Dopad na compliance
- S1: všechny prostředky s daty i stav v EU regionu, definováno v kódu.
- S3, S4: konfigurace úložišť je dohledatelná v repozitáři, klíč pro RČ ani heslo k databázi nejsou v kódu ani ve stavu.
- S6: oddělená oprávnění správce a CI, žádné JSON klíče.
- Stav může obsahovat e-mail pro upozornění (osobní údaj), proto je přístup k bucketu omezený.

## Poznámky k implementaci
- Umístění: `infra/terraform/bootstrap/`, `infra/terraform/platform/`, sdílené moduly v `infra/terraform/modules/`. Modul zakládat až při opakovaném použití.
- Do `.gitignore` přidat `*.tfvars`, `.terraform/`, `*.tfstate*` a `*.tfplan`. Soubor `.terraform.lock.hcl` commitovat.
- CI dostává proměnné vrstvy `platform` z GitHub Variables jako `TF_VAR_*`. E-mail pro upozornění potřebuje jen `bootstrap`, je tedy v lokálním `tfvars`.
- `google_billing_budget`: zapnout `billingbudgets.googleapis.com`; správce potřebuje roli na billing accountu; v provideru nastavit `user_project_override` a `billing_project`. Částka se zadává v měně billing accountu.
- Potřeba je Terraform 1.11 nebo novější. Heslo k databázi: `ephemeral "random_password"`, `password_wo` v `google_sql_user` a `secret_data_wo` v `google_secret_manager_secret_version`.
- Heslo se mění zvýšením verze (`password_wo_version`, `secret_data_wo_version`). Obě řídit jednou proměnnou, aby se heslo v databázi a v Secret Manageru nerozešlo. Po změně nasadit novou revizi Cloud Run.
- Aplikační uživatel databáze nesmí mít `UPDATE` a `DELETE` na tabulce auditu (ADR 0008). Uživatel založený přes Cloud SQL proto nesmí zůstat s výchozími širokými právy; migrace potřebují vlastního uživatele s vlastním heslem.
- Ostatní tajemství vkládat přes `gcloud secrets versions add --data-file=-`, aby nezůstaly v historii shellu.
