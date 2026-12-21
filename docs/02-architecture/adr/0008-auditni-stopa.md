# 0008. Auditní stopa: vlastní append-only záznam bez osobních údajů

- **Stav:** Přijato
- **Datum:** 2026-12-20
- **Rozhodli:** Vašek

## Kontext
Doložitelnost je druhý nejvyšší kvalitativní požadavek (drivers.md). Auditní stopa musí doložit, kdo kdy s jakými daty pracoval, včetně **prohlížení** citlivých dat. Zároveň nesmí obcházet výmaz dat (G3): kdyby ukládala hodnoty osobních údajů, výmaz po uplynutí retence by data reálně nesmazal.

## Zvažované varianty
1. **Knihovna na historii modelů** (django-simple-history, django-auditlog) — ukládá celé verze záznamů včetně osobních údajů (konflikt s G3) a nezachytí prohlížení. Zamítnuto (Blocker).
2. **Pouze logy cloudu** (Cloud Audit Logs) — neznají obchodní akce, nejsou přenositelné. Zamítnuto.
3. **Vlastní append-only tabulka `AuditEvent`** — zvoleno.

## Rozhodnutí
- Model `AuditEvent`: čas, uživatel, akce, typ a UUID objektu, UUID obchodního vztahu (pokud existuje), názvy změněných polí, ID požadavku, IP adresa uživatele, hash předchozího záznamu.
- **Žádné hodnoty osobních údajů.** Hodnoty se ukládají jen u nesoukromých číselníků (např. rizikovost „nízká → vysoká“).
- Loguje se: každý zápis a výmaz, **každé zobrazení** detailu subjektu, vztahu a dokumentu, stažení dokumentu, přihlášení, MFA a neúspěšné pokusy, export, změny oprávnění a uživatelů.
- Záznam vzniká **ve stejné transakci** jako změna; zápis do auditu volá servisní vrstva aplikace (ne signály modelů), aby šlo logovat i čtení.
- Neměnnost:
  - aplikační role databáze má k tabulce jen `INSERT` a `SELECT`, bez `UPDATE` a `DELETE`; výmaz podle retence provádí samostatná úloha s vlastní rolí,
  - každý záznam nese hash předchozího (hash chain) — úprava je odhalitelná,
  - denní export do samostatného bucketu Cloud Storage ve třídě **Archive** s **retention policy (zámkem retence)**.
- Retence:
  - záznamy vázané na obchodní vztah se v databázi mažou spolu s daty vztahu (ADR 0002, ADR 0007),
  - záznamy o výmazech a bezpečnostní události zůstávají trvale,
  - archiv v bucketu se nemaže jednotlivě; neobsahuje osobní údaje klientů, jen UUID, která po výmazu dat nelze přiřadit k osobě (předpoklad — potvrdit s právníkem / DPO).

## Důsledky
- Kontrola dostane úplný přehled včetně toho, kdo si co prohlížel.
- Každé zobrazení citlivých dat musí jít přes servisní vrstvu, která zapisuje audit — pravidlo pro agenty: žádné přímé čtení citlivých modelů z views.
- Třída Archive: minimální doba uložení a poplatek za čtení nevadí — data se nikdy nemažou předčasně a čtou se jen při kontrole; objem jednotky MB.
- **Zámek retence bucketu je nevratný** — zamknout až po otestování exportu, s délkou retence potvrzenou v open-questions.
- IP adresy uživatelů (zaměstnanců) jsou osobní údaje zaměstnanců — oprávněný zájem, uvést v záznamech o činnostech zpracování.

## Dopad na compliance
- S7 auditní stopa, G8 doložení incidentu, G3 výmaz (audit neobsahuje osobní údaje klientů), A1 doložení identifikace.

## Revize
Pokud by objem logů rostl řádově nebo by kontrola vyžadovala hodnoty změn.
