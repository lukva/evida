# 0009. Autentizace: Django auth + django-allauth s povinným MFA

- **Stav:** Přijato
- **Datum:** 2026-12-20
- **Rozhodli:** Vašek

## Kontext
3–5 interních uživatelů, přihlášení jménem a heslem + MFA, bez Google Workspace / Microsoft 365 (drivers.md). Provoz na jednom člověku vylučuje samostatný identity server. Kritičnost L (AML, doklady totožnosti).

## Zvažované varianty
1. **Django auth + django-allauth (modul MFA)** — zvoleno: TOTP a záložní kódy hotové, později passkeys, aktivně udržované.
2. **django-two-factor-auth (django-otp)** — zralé, starší UI, bez passkeys.
3. **Vlastní Keycloak** — další kontejner a databáze k provozu; pro 5 lidí přepal. Zamítnuto.

## Rozhodnutí
- Django auth + django-allauth s modulem MFA; sociální přihlášení a samoregistrace vypnuté.
- **MFA (TOTP) povinné pro všechny**, nastavení vynucené při prvním přihlášení; záložní kódy.
- Hesla: Argon2, minimální délka 12 znaků, Django validátory hesel.
- Omezení neúspěšných pokusů (např. django-axes).
- **Odhlášení po 90 minutách nečinnosti** (rozhodnutí Vaška).
- Účty zakládá admin; zablokování účtu působí okamžitě (ukončí aktivní relace).
- **Reset hesla jen přes admina**: admin nastaví dočasné heslo, uživatel ho musí při dalším přihlášení změnit. Admin umí resetovat i MFA (ztracený telefon). Obojí se zapisuje do auditní stopy (ADR 0008).
- **Nouzový přístup (break-glass):** když jediný admin ztratí MFA, reset jeho účtu provede Django management command spuštěný jako Cloud Run Job (vyžaduje přístup do GCP projektu); použití se loguje.
- Reset hesla e-mailem: `deferred` — až se aplikace osvědčí a firma bude chtít.

## Důsledky
- Žádná další infrastruktura; vše v monolitu.
- Bez SSO je odchod zaměstnance ruční — v adminu musí být zřejmé blokování účtu.
- 90 minut nečinnosti zvyšuje riziko u neuzamčeného počítače — zmírnit zámkem obrazovky na stanicích (proces firmy).
- Doporučeno alespoň 2 uživatelé s rolí admin, aby break-glass byl výjimkou.

## Dopad na compliance
- S6 řízení přístupu, S7 audit přihlášení a resetů, čl. 32 GDPR (přiměřené zabezpečení).
