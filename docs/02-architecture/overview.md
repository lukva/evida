# Přehled architektury

Sestaveno z přijatých ADR 0001–0014 (stav 2026-12-23).

```mermaid
flowchart LR
    user[Uživatelé 3–5\nprohlížeč] -->|HTTPS, MFA| run[Cloud Run\nDjango monolit: core, aml, integrations]
    run --> sql[(Cloud SQL\nPostgreSQL)]
    run --> gcs[(Cloud Storage\ndokumenty)]
    run --> sm[Secret Manager]
    jobs[Cloud Scheduler + Cloud Run Jobs\nlhůty, sankční seznamy, migrace] --> sql
    jobs --> ext[ARES, sankční seznamy EU / ČR / OSN]
    run --> ext
    run --> arch[(Cloud Storage Archive\nexport auditu)]
```

Popis:
- **Aplikace**: jeden Django monolit v kontejneru na Cloud Run (škáluje na nulu), moduly `core`, `aml`, `integrations` s vynuceným směrem závislostí (ADR 0004, 0005, 0012).
- **Data**: PostgreSQL na Cloud SQL (db-f1-micro), dokumenty v Cloud Storage s výchozím šifrováním, RČ šifrované v DB klíčem ze Secret Manageru (ADR 0007, 0010, 0013).
- **Úlohy na pozadí**: Cloud Scheduler spouští Cloud Run Jobs (lhůty a úkoly, stažení sankčních seznamů, migrace).
- **Externí zdroje**: ARES, sankční seznamy EU, ČR, OSN (integrace.md).
- **Bezpečnost**: povinné MFA (ADR 0009), auditní stopa bez osobních údajů s denním exportem do Archive (ADR 0008), klasifikace C1–C3 (ADR 0011).
- **Infrastruktura**: Terraform ve dvou vrstvách, `bootstrap` (spouští správce) a `platform` (spouští CI); hodnoty tajemství jen v Secret Manageru, ne ve stavu (ADR 0014).
- **Provoz**: single-tenant, region europe-west1, náklady ~11–13 USD/měsíc (ADR 0003, 0004, 0006).
