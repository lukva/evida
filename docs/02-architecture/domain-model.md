# Doménový model

Zdroj rozhodnutí: ADR 0007. Kód anglicky, UI česky.

```mermaid
erDiagram
    Subject ||--o{ SubjectIdentifier : "má"
    Subject ||--o{ BusinessRelationship : "je klientem v"
    BusinessRelationship ||--o{ RelationshipRole : "obsahuje"
    Subject ||--o{ RelationshipRole : "vystupuje v"
    BusinessRelationship ||--o{ AmlRecord : "AML záznamy (modul AML)"
    BusinessRelationship ||--o{ Document : "dokumenty"
```

Popis diagramu:
- `Subject` má 0..N `SubjectIdentifier`.
- `Subject` je klientem v 0..N `BusinessRelationship` (v čase po sobě).
- `BusinessRelationship` obsahuje 0..N `RelationshipRole`; každá role odkazuje na jeden `Subject` (osoba v roli).
- Na `BusinessRelationship` visí záznamy AML modulu (`AmlRecord` — upřesní návrh AML modulu) a `Document`.

## Entity

| Kód | Česky | Klíčové atributy |
|---|---|---|
| `Subject` | Subjekt | `id` (UUID), `subject_type` (`natural_person` / `legal_entity`), jméno / název, datum narození, adresy |
| `SubjectIdentifier` | Identifikátor subjektu | `subject_id`, `identifier_type` (`ico`, `dic`, `birth_number`, `id_document`…), `value` (RČ šifrovaně), `value_hmac` (pro RČ), platnost |
| `BusinessRelationship` | Obchodní vztah | `id` (UUID), `client_subject_id`, `started_on`, `ended_on`, stav |
| `RelationshipRole` | Role ve vztahu | `relationship_id`, `subject_id`, `role` (`beneficial_owner`, `representative`, `statutory_body`…), `valid_from`, `valid_to` |

## Pravidla
- Jediný klíč pro propojování je `Subject.id` / `BusinessRelationship.id` (UUID).
- IČO je unikátní mezi `SubjectIdentifier`; RČ se hlídá na duplicitu přes `value_hmac`.
- Retence se počítá per `BusinessRelationship` od `ended_on`.
- Subjekt lze vymazat, až když nemá žádný vztah ani roli s běžící retencí.
- Identifikace ve vztahu ukládá snímek údajů subjektu v čase identifikace.

## Glosář pojem → kód
| Pojem (UI) | Identifikátor v kódu |
|---|---|
| Subjekt | `Subject` |
| Fyzická osoba | `natural_person` |
| Právnická osoba | `legal_entity` |
| Identifikátor | `SubjectIdentifier` |
| IČO | `ico` |
| DIČ | `dic` |
| Rodné číslo | `birth_number` |
| Doklad totožnosti | `id_document` |
| Obchodní vztah | `BusinessRelationship` |
| Role ve vztahu | `RelationshipRole` |
| Skutečný majitel | `beneficial_owner` |
| Jednající osoba / zástupce | `representative` |
| Statutární orgán | `statutory_body` |
| Klient | subjekt v pozici `client_subject` obchodního vztahu |
