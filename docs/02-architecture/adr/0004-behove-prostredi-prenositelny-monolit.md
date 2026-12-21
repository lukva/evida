# 0004. Běhové prostředí: přenositelný modulární monolit, na GCP serverless

- **Stav:** Přijato
- **Datum:** 2026-12-19
- **Rozhodli:** Vašek

## Kontext
3–5 uživatelů, provoz zajišťuje jeden člověk, náklady mají být minimální (i 30 USD měsíčně je hodně). Single-tenant (ADR 0003) a možné budoucí nasazení na serveru jiné firmy vyžaduje, aby jádro nebylo vázané na proprietární služby jednoho cloudu. Aplikace se nemá platit, když ji nikdo nepoužívá.

## Zvažované varianty
1. **Čistě GCP-nativní** (Cloud Run, Cloud SQL, Cloud Storage, KMS, Identity Platform) — nejméně provozu, ale nasazení mimo GCP by znamenalo přepsat přihlašování a šifrování.
2. **Přenositelný modulární monolit**, na GCP provozovaný serverless — zvoleno.
3. **Jedna VM s docker compose** — přenositelné, ale patche, zálohy a certifikáty nese provozovatel; VM se platí, i když běží naprázdno (pokud ji nevypínáme rozvrhem).

## Rozhodnutí
- Evida je **jeden modulární monolit** (Django, ADR 0005) v **jednom kontejneru**.
- Závislosti jen standardní a přenositelné: **PostgreSQL**, úložiště dokumentů přes **S3 kompatibilní rozhraní**, šifrovací klíče přes **tenkou abstrakci** (na GCP Cloud KMS, jinde lokální klíč nebo Vault). Přihlašování řeší aplikace sama (framework), ne služba cloudu.
- Na GCP: **Cloud Run** (škáluje na nulu, platí se jen při obsluze požadavků), **Cloud SQL for PostgreSQL** (nejmenší instance), **Cloud Storage**, **Cloud KMS**, **Secret Manager**, **Cloud Scheduler + Cloud Run Jobs** pro úlohy na pozadí. Region v EU (viz concern map).
- Mimo GCP: docker compose s PostgreSQL a MinIO (nebo jiným S3 úložištěm).
- **Žádná vlastní VM.** Požadavek „aplikace neběží, když ji nikdo nepoužívá“ splňuje Cloud Run sám, bez rozvrhu vypínání.

## Odhad nákladů (GCP, 3–5 uživatelů, orientačně)
| Položka | Měsíčně | Poznámka |
|---|---|---|
| Cloud Run (aplikace) | ~0 USD | při této zátěži v rámci bezplatné kvóty |
| Cloud SQL PostgreSQL, nejmenší sdílená instance (db-f1-micro, 0,6 GiB RAM) | ~8–9 USD | běží nepřetržitě; největší položka |
| Úložiště Cloud SQL (10 GB SSD) + zálohy | ~2–3 USD | |
| Cloud Storage (jednotky GB dokumentů) | < 0,5 USD | |
| Cloud KMS (1 softwarový klíč) | < 0,1 USD | |
| Secret Manager, Scheduler, Logging | ~0 USD | v rámci bezplatných kvót |
| **Celkem** | **~11–13 USD** | bez domény |

Volitelně: **zastavování Cloud SQL mimo pracovní dobu** rozvrhem ušetří zhruba 5–6 USD/měs. Cena: databáze startuje několik minut, aplikace musí umět počkat nebo ji nastartovat; mimo pracovní dobu nepoběží noční úlohy. Rozhodnuto samostatně (concern map: Náklady).

## Důsledky
- Minimum provozu: patche, zálohy a TLS řeší GCP.
- Studený start Cloud Run po nečinnosti: první požadavek ráno potrvá jednotky sekund.
- db-f1-micro je sdílená instance bez SLA — pro interní nástroj v pracovní době přijatelné; při potížích přejít na vyšší instanci (dvojnásobná cena).
- Abstrakce úložiště a klíčů = drobná práce navíc teď, umožní nasazení mimo GCP.

## Dopad na compliance
- Vše v EU regionu (S1). Šifrování v klidu u Cloud SQL i Cloud Storage výchozí; dokumenty navíc aplikačně šifrované klíčem z KMS (detail v ADR o dokumentech).
- Spravované zálohy Cloud SQL (S8).

## Revize
Pokud by náklady na Cloud SQL převážily nebo by bylo potřeba nasadit mimo GCP.
