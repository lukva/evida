# Threat model (stručný)

Hloubka L kvůli kritičnosti (drivers.md). Aktualizovat při každé změně hranic důvěry.

## Hranice důvěry
1. Prohlížeč uživatele ↔ Cloud Run (internet, TLS)
2. Cloud Run ↔ Cloud SQL, Cloud Storage, Secret Manager (GCP, servisní účet)
3. Cloud Run ↔ veřejné zdroje (ARES, sankční seznamy) — odchozí volání
4. Správce ↔ GCP projekt (konzole, IAM)

## Hrozby
| Hrozba | Opatření | Zbytkové riziko / vlastník |
|---|---|---|
| Ukradené heslo uživatele | povinné MFA, omezení pokusů (ADR 0009) | nízké |
| Zaměstnanec si prohlíží, co nemá | audit zobrazení (ADR 0008), role | audit musí někdo procházet — proces firmy |
| Únik zálohy databáze | RČ šifrované (ADR 0010); zálohy šifrované Googlem, přístup jen přes projekt (ADR 0011) | C2 data v záloze čitelná — přijato |
| Špatně nastavený bucket | vynucená prevence veřejného přístupu (ADR 0010) | nízké |
| Napadený účet správce do GCP | MFA na Google účtu, minimální role | vysoký dopad — jediný správce (testovací fáze) |
| Vynesení dokumentů | žádné hromadné exporty; stažení jen pověřená osoba s důvodem (ADR 0011) | focení obrazovky — nelze zabránit |
| Zranitelná závislost | prověřené knihovny; kontrola závislostí v CI | two-way, řeší výchozí volby |
| Webové útoky (XSS, CSRF, SQL injection) | ochrany Djanga, žádné surové SQL s uživatelským vstupem | standardní |
| Podvržený soubor při nahrání | povolené typy a limit velikosti (ADR 0010) | antivirová kontrola — two-way, výchozí volby |
