# 0006. Region Google Cloud: europe-west1 (Belgie)

- **Stav:** Přijato
- **Datum:** 2026-12-19
- **Rozhodli:** Vašek

## Kontext
Data musí zůstat v EU (compliance S1). ADR 0004 volí GCP serverless; region je drahé měnit (migrace databáze a dokumentů).

## Rozhodnutí
Všechny služby Evidy (Cloud Run, Cloud SQL, Cloud Storage, Cloud KMS, Secret Manager, Scheduler, zálohy) běží v regionu **europe-west1 (Belgie)**. Logy se ukládají do bucketu logů v EU.

## Důsledky
- Nejnižší ceny v EU; latence z Prahy pro interní aplikaci zanedbatelná.

## Dopad na compliance
Splňuje S1 (data v EU).
