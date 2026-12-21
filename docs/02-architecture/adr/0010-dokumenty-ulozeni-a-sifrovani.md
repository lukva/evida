# 0010. Dokumenty: Cloud Storage s výchozím šifrováním, stahování přes aplikaci

- **Stav:** Přijato; bod o soft delete nahrazen ADR 0013
- **Datum:** 2026-12-20
- **Rozhodli:** Vašek

## Kontext
Evida ukládá kopie dokladů totožnosti a další dokumenty klientů (A2). Objem: stovky až tisíce souborů. Požadavky: šifrování v klidu (S3), neveřejné úložiště (S4), skutečný výmaz (G3), audit každého zobrazení (ADR 0008), přenositelnost (ADR 0004).

## Zvažované varianty
1. **Cloud Storage s výchozím šifrováním Googlu** — zvoleno pro v1.
2. **Cloud Storage s CMEK** (vlastní klíč v KMS na bucketu) — přidá riziko ztráty klíče, ale neumožní spálit jednotlivý dokument. Zamítnuto.
3. **Aplikační obálkové šifrování** (DEK na dokument, zabalený klíčem v KMS; crypto-shredding) — silné, ale pro v1 přepal: hlavní přínos (výmaz ze záloh mimo bucket) zatím nevyužijeme. Při tomto objemu lze přidat později jednorázovým přešifrováním → `deferred`.

## Rozhodnutí
- Dokumenty v **Cloud Storage**, region europe-west1, výchozí šifrování Googlu (AES-256 v klidu).
- Bucket: uniform bucket-level access, **vynucená prevence veřejného přístupu**, přístup jen servisní účet aplikace.
- **Soft delete vypnutý, verzování vypnuté** — výmaz podle ADR 0002 objekt skutečně odstraní.
- **Nahrávání i stahování jen přes Django**, žádné podepsané URL — každé zobrazení a stažení projde auditní stopou (ADR 0008).
- Názvy objektů = UUID dokumentu, žádné osobní údaje v cestě ani názvu souboru.
- Povolené typy PDF, JPG, PNG; limit 20 MB na soubor.
- Přístup k úložišti v kódu přes rozhraní `DocumentStorage` (S3 kompatibilní implementace, ADR 0004), aby šlo šifrování doplnit na jednom místě.
- **Rodné číslo** (ADR 0007): šifrování na úrovni pole v databázi klíčem ze Secret Manageru; pro blind index samostatný HMAC klíč. Bez KMS.

## Důsledky
- Minimum kódu a provozu; žádné riziko ztráty vlastního hlavního klíče.
- Kdo má v GCP projektu přístup ke Cloud Storage, dokumenty přečte → přísné IAM, přístup do projektu jen Vašek (testovací fáze).
- Ztráta klíče ze Secret Manageru = ztráta čitelnosti rodných čísel → klíč chránit (verze se nemažou, záloha hodnoty mimo projekt řešena v zálohování).

## Odloženo: obálkové šifrování dokumentů
Vrátit se k němu, když nastane jedno z: zálohy dokumentů mimo projekt, nasazení u jiné firmy, požadavek bezpečnostního posouzení.

## Dopad na compliance
- S3 šifrování v klidu (výchozí), S4 neveřejné úložiště, G3 skutečný výmaz (soft delete vypnut), S7 audit zobrazení.
