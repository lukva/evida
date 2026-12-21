# 0003. Single-tenant: jedna instance Evidy na jednu firmu

- **Stav:** Přijato
- **Datum:** 2026-12-19
- **Rozhodli:** Vašek

## Kontext
Evida je v první řadě interní nástroj jedné firmy. Pokud by ji v budoucnu chtěly používat další firmy, žádná nebude chtít sdílet aplikaci ani data s ostatními klienty Evidy; může být požadováno i nasazení na serveru dané firmy.

## Zvažované varianty
1. **Multi-tenant** (jedna instance, více firem) — proti: firmy sdílení odmítnou, vyšší riziko úniku mezi tenanty, složitější datový model.
2. **Single-tenant, instance na firmu** — pro: izolace, jednodušší model, odpovídá požadavku firem.

## Rozhodnutí
Evida je single-tenant. Jedna nasazená instance (aplikace, databáze, úložiště dokumentů, klíče) slouží právě jedné firmě. Datový model nemá pojem „tenant“.

## Důsledky
- Jednodušší datový model, oprávnění i šifrování.
- Každá další firma = nové nasazení; nasazení musí být opakovatelné (infrastruktura jako kód).
- Případné nasazení u firmy na serveru vyžaduje, aby jádro nebylo pevně vázané na proprietární služby jednoho cloudu (řeší samostatné ADR o hostingu a přenositelnosti).

## Dopad na compliance
Fyzické oddělení dat firem zjednodušuje GDPR (jasný správce, žádné sdílení mezi správci) a snižuje dopad případného incidentu.

## Revize
Pokud by se objevila poptávka po hostované službě pro mnoho malých firem, kde by samostatné instance byly neúnosně drahé.
