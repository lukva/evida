# Drivery, sizing a rozsah

Stav: potvrzeno Vaškem 2026-12-19, není-li u položky uvedeno jinak.

## Účel
Evida eviduje klienty české povinné osoby (finance a daně) a plnění jejích AML povinností. Firma díky ní při kontrole FAÚ doloží identifikaci a kontrolu klientů, uhlídá lhůty a bezpečně uchová citlivé dokumenty. V první řadě **interní nástroj jedné firmy**; časem možná nasazení u dalších firem, vždy jako samostatná instance (ADR 0003).

## Uživatelé a aktéři
| Aktér | Počet | Poznámka |
|---|---|---|
| Uživatel (poradce, asistent) | 3–5 celkem | interní zaměstnanci |
| Pověřená osoba pro AML | 1 (jeden z uživatelů) | předpoklad: vidí vše, schvaluje |
| Administrátor | jeden z uživatelů | admin v omezeném rozsahu: uživatelé, role, číselníky a nastavení (typy dokumentů, retenční lhůty, rizikové faktory). Žádný builder formulářů. |
| Externí systémy | — | ARES, sankční seznamy, případně zdroje PEP |
| Klient | — | do aplikace nepřistupuje (v1) |

## Kvalitativní požadavky (pořadí rozhoduje spory)
1. Ochrana osobních údajů a bezpečnost
2. Doložitelnost a auditní stopa (obstát při kontrole)
3. Správnost lhůt a retence
4. Jednoduchost a rychlost dodání v1
5. Rozšiřitelnost o moduly a přenositelnost na jiný server

Dostupnost: pracovní doba, krátký výpadek je přijatelný.

## Pevná omezení
- Data, zálohy a logy v EU.
- UI i dokumentace česky.
- AML retence 10 let od ukončení obchodního vztahu (`compliance.md` A1).
- Přihlášení **jménem a heslem + MFA**, bez Google Workspace / Microsoft 365.
- Single-tenant: jedna instance = jedna firma (ADR 0003). Možnost nasazení na serveru jiné firmy → nevázat jádro na proprietární služby jednoho cloudu (předpoklad, viz concern map).
- Tým: Vašek + AI agenti; provoz taktéž Vašek. → preferovat spravované služby, minimum vlastního provozu.
- Termín: potřeba okamžitá, cíl v1 za 3–4 týdny v pomalém tempu.

## Rozsah v1
- Evidence subjektů a klientů, role (klient, skutečný majitel, zástupce…).
- AML modul: identifikace a kontrola klienta, hodnocení rizika, dokumenty.
- Napojení na veřejné zdroje: **ARES**, **sankční seznamy**, **PEP** (pokud lze z veřejného zdroje).
- Co veřejně dostupné není: ruční zadání s podporou — odkazy na příslušné stránky a import dokumentů.
- Lhůty a upozornění, vč. upozornění k výmazu (ADR 0002).
- Auditní stopa.

## Mimo rozsah v1
- Klientský portál.
- Automatické mazání (ADR 0002).
- Builder formulářů a hluboké customizace.
- SSO přes Google / Microsoft.

## Sizing
| Dimenze | Hodnocení | Proč |
|---|---|---|
| Škála a zátěž | **S** | 3–5 uživatelů, stovky až tisíce klientů, jeden region |
| Kritičnost a regulace | **L** | AML, rodná čísla, kopie dokladů, kontroly FAÚ, 10letá retence |
| Organizační složitost | **S** | jedna firma, jeden člověk staví a provozuje, několik veřejných integrací. Přehodnotit, pokud se Evida začne nasazovat u dalších firem. |

## Jazyk identifikátorů
- Rozhodnuto 2026-12-19: kód anglicky (`Subject`, `Client`, `BeneficialOwner`), UI česky; glosář mapuje český pojem → identifikátor v kódu.
