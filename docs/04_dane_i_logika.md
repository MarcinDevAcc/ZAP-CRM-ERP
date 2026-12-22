# 4. Szczegółowy Projekt Danych i Logiki

## 4.1. Logiczny i fizyczny model bazy danych

Docelowym silnikiem bazy danych jest **PostgreSQL 18** (`ADR-002`). Wszystkie daty i znaczniki czasu przechowywane są jako `TIMESTAMPTZ` w strefie UTC. Identyfikatory encji biznesowych używają typu `BIGINT` (`GENERATED ALWAYS AS IDENTITY`), a dane surowe i migawki porównywanych obiektów zapisywane są w kolumnach `JSONB`.

### Diagram ERD

```mermaid
erDiagram
    ROLA ||--o{ UZYTKOWNIK : "definiuje uprawnienia"
    UZYTKOWNIK ||--o{ SESJA_UZYTKOWNIKA : "posiada"
    UZYTKOWNIK ||--o{ ZLECENIE_SYNCHRONIZACJI : "zleca ręcznie"
    ZLECENIE_SYNCHRONIZACJI ||--o| IMPORT_CSV_STAGING : "pobiera plik z"
    ZLECENIE_SYNCHRONIZACJI ||--o{ KWARANTANNA_PACZKI : "kieruje błędną paczkę do"
    ZLECENIE_SYNCHRONIZACJI ||--o{ REKORD_ZRODLOWY : "utrwala"
    ZLECENIE_SYNCHRONIZACJI ||--o{ WYJATEK_ROZBIEZNOSCI : "generuje"
    UZYTKOWNIK ||--o{ WYJATEK_ROZBIEZNOSCI : "rozstrzyga"
    ZLECENIE_SYNCHRONIZACJI ||--o{ LOG_AUDYTU : "dokumentuje"
    WYJATEK_ROZBIEZNOSCI ||--o{ LOG_AUDYTU : "rejestruje zmiany"
    UZYTKOWNIK ||--o{ LOG_AUDYTU : "wykonuje operację"
    KONFIGURACJA_KONEKTORA ||--o{ ZLECENIE_SYNCHRONIZACJI : "określa źródło"

    ROLA {
        bigint id PK
        varchar kod UK
        varchar opis
    }
    UZYTKOWNIK {
        bigint id PK
        varchar email UK
        varchar haslo_hash
        bigint rola_id FK
        boolean aktywny
        timestamptz utworzono_w
    }
    SESJA_UZYTKOWNIKA {
        bigint id PK
        varchar token_hash UK
        varchar csrf_token_hash
        bigint uzytkownik_id FK
        timestamptz wygasa_w
        timestamptz utworzono_w
    }
    KONFIGURACJA_KONEKTORA {
        bigint id PK
        varchar kod UK
        varchar adres_bazowy
        varchar harmonogram_cron
        jsonb reguly_mapowania
        boolean aktywny
        timestamptz zaktualizowano_w
    }
    ZLECENIE_SYNCHRONIZACJI {
        bigint id PK
        bigint konektor_id FK
        bigint zlecone_przez_id FK
        varchar tryb
        varchar status
        int liczba_rekordow
        timestamptz utworzono_w
        timestamptz zakonczono_w
    }
    IMPORT_CSV_STAGING {
        bigint id PK
        bigint zlecenie_id FK, UK
        varchar nazwa_pliku
        text zawartosc_utf8
        varchar suma_sha256
        varchar status
        timestamptz retencja_do
        timestamptz utworzono_w
        timestamptz przetworzono_w
    }
    KWARANTANNA_PACZKI {
        bigint id PK
        bigint zlecenie_id FK
        text powod
        jsonb dane_surowe
        timestamptz retencja_do
        timestamptz utworzono_w
    }
    REKORD_ZRODLOWY {
        bigint id PK
        bigint zlecenie_id FK
        varchar system_zrodlowy
        varchar id_zewnetrzne
        varchar typ_dokumentu
        varchar nip_kontrahenta
        numeric kwota_brutto
        varchar waluta
        varchar status_zrodlowy
        jsonb dane_paczki
        timestamptz utworzono_w
    }
    WYJATEK_ROZBIEZNOSCI {
        bigint id PK
        bigint zlecenie_id FK
        bigint rozstrzygnal_id FK
        varchar typ_rozbieznosci
        varchar kod_reguly
        varchar klucz_biznesowy
        jsonb wartosc_crm
        jsonb wartosc_erp
        numeric roznica_kwoty
        varchar status
        text komentarz_decyzji
        int wersja
        timestamptz utworzono_w
        timestamptz rozstrzygnieto_w
    }
    LOG_AUDYTU {
        bigint id PK
        bigint zlecenie_id FK
        bigint wyjatek_id FK
        bigint uzytkownik_id FK
        varchar zdarzenie
        jsonb szczegoly
        timestamptz utworzono_w
    }
```

### Słownik danych

#### Encja: `ROLA`

**Opis:** Słownik ról użytkowników zgodny z rozdziałem 2.1 (`ACT-01..ACT-03`).

| Atrybut | Typ | Wymagany | Ograniczenia / reguły | Opis |
| --- | --- | :---: | --- | --- |
| id | BIGINT | tak | PK, IDENTITY | Identyfikator roli |
| kod | VARCHAR(32) | tak | UK, `{ACT-01, ACT-02, ACT-03}` | Kod roli z modelu RBAC |
| opis | VARCHAR(120) | tak | niepusty | Nazwa biznesowa roli |

**Reguły integralności:** `ACT-04` (system zewnętrzny CRM/ERP) nie otrzymuje konta ludzkiego w tabeli `UZYTKOWNIK`.

#### Encja: `UZYTKOWNIK`

**Opis:** Konto operatora, audytora lub administratora logującego się do panelu webowego.

| Atrybut | Typ | Wymagany | Ograniczenia / reguły | Opis |
| --- | --- | :---: | --- | --- |
| id | BIGINT | tak | PK, IDENTITY | Identyfikator użytkownika |
| email | VARCHAR(255) | tak | UK, format e-mail (lowercase) | Login użytkownika |
| haslo_hash | VARCHAR(255) | tak | hash `Argon2id` (`ADR-003`) | Skrót hasła |
| rola_id | BIGINT | tak | FK → `ROLA.id` | Przypisana rola RBAC |
| aktywny | BOOLEAN | tak | domyślnie `true` | Czy konto może się logować |
| utworzono_w | TIMESTAMPTZ | tak | domyślnie `now()` | Data utworzenia konta (UTC) |

**Reguły integralności:** Dezaktywacja konta (`aktywny = false`) nie usuwa powiązań w `LOG_AUDYTU` i `WYJATEK_ROZBIEZNOSCI`.

#### Encja: `SESJA_UZYTKOWNIKA`

**Opis:** Serwerowa sesja uwierzytelniania przechowywana w PostgreSQL (`ADR-003`).

| Atrybut | Typ | Wymagany | Ograniczenia / reguły | Opis |
| --- | --- | :---: | --- | --- |
| id | BIGINT | tak | PK, IDENTITY | Identyfikator rekordu sesji |
| token_hash | VARCHAR(64) | tak | UK, SHA-256 tokenu z cookie | Skrót identyfikatora sesji |
| csrf_token_hash | VARCHAR(64) | tak | SHA-256 tokenu CSRF | Ochrona żądań mutujących |
| uzytkownik_id | BIGINT | tak | FK → `UZYTKOWNIK.id` | Właściciel sesji |
| wygasa_w | TIMESTAMPTZ | tak | indeks B-tree | Czas wygaśnięcia sesji |
| utworzono_w | TIMESTAMPTZ | tak | domyślnie `now()` | Moment logowania (UTC) |

**Reguły integralności:** Surowy token sesji i token CSRF nie są zapisywane w bazie; cykliczne zadanie `worker` usuwa rekordy z `wygasa_w < now()`.

#### Encja: `KONFIGURACJA_KONEKTORA`

**Opis:** Konfiguracja źródłowych systemów CRM/ERP i harmonogramu ekstrakcji (`FR-09`).

| Atrybut | Typ | Wymagany | Ograniczenia / reguły | Opis |
| --- | --- | :---: | --- | --- |
| id | BIGINT | tak | PK, IDENTITY | Identyfikator konektora |
| kod | VARCHAR(32) | tak | UK, `{CRM, ERP}` | Identyfikator systemu źródłowego |
| adres_bazowy | VARCHAR(512) | tak | HTTPS (`NFR-03`) | Adres bazowy REST API |
| harmonogram_cron | VARCHAR(64) | tak | poprawny wyraz cron | Harmonogram dla `APScheduler` |
| reguly_mapowania | JSONB | tak | domyślnie `'{}'`, poprawny obiekt JSON | Mapowanie pól źródłowych na schemat kanoniczny (`FR-09`) |
| aktywny | BOOLEAN | tak | domyślnie `true` | Czy harmonogram jest włączony |
| zaktualizowano_w | TIMESTAMPTZ | tak | domyślnie `now()` | Ostatnia zmiana konfiguracji |

**Reguły integralności:** Sekrety autoryzacyjne API (`ACT-04`) nie są przechowywane w tej tabeli; pochodzą wyłącznie ze zmiennych środowiskowych (`NFR-03`).

#### Encja: `ZLECENIE_SYNCHRONIZACJI`

**Opis:** Pojedyncza sesja ekstrakcji danych uruchomiona harmonogramem lub ręcznie przez `ACT-03` (`PROC-01`).

| Atrybut | Typ | Wymagany | Ograniczenia / reguły | Opis |
| --- | --- | :---: | --- | --- |
| id | BIGINT | tak | PK, IDENTITY | Identyfikator sesji synchronizacji |
| konektor_id | BIGINT | tak | FK → `KONFIGURACJA_KONEKTORA.id` | Konfiguracja źródła |
| zlecone_przez_id | BIGINT | nie | FK → `UZYTKOWNIK.id` | NULL dla startu z harmonogramu |
| tryb | VARCHAR(16) | tak | `{API, CSV}` | Źródło danych paczki |
| status | VARCHAR(32) | tak | `{URUCHOMIONA, ZAKONCZONA, ZAKONCZONA_Z_WYJATKAMI, ZAKONCZONA_BLEDEM, KWARANTANNA}` | Status sesji z rozdz. 2.2 |
| liczba_rekordow | INT | tak | domyślnie `0`, `>= 0` | Liczba wczytanych rekordów |
| utworzono_w | TIMESTAMPTZ | tak | domyślnie `now()`, indeks | Start sesji (UTC) |
| zakonczono_w | TIMESTAMPTZ | nie | `>= utworzono_w` | Zakończenie sesji (UTC) |

**Reguły integralności:** Indeks złożony `(status, utworzono_w DESC)` wspiera podgląd historii sesji i KPI (`FR-11`, `NFR-01`).

#### Encja: `IMPORT_CSV_STAGING`

**Opis:** Tabela pośrednia służąca do przekazywania awaryjnego pliku CSV UTF-8 z `app` do `worker` (`FR-02`).

| Atrybut | Typ | Wymagany | Ograniczenia / reguły | Opis |
| --- | --- | :---: | --- | --- |
| id | BIGINT | tak | PK, IDENTITY | Identyfikator wpisu staging |
| zlecenie_id | BIGINT | tak | FK → `ZLECENIE_SYNCHRONIZACJI.id`, UK | Powiązane zlecenie |
| nazwa_pliku | VARCHAR(255) | tak | rozszerzenie `.csv` | Nazwa przesłanego pliku |
| zawartosc_utf8 | TEXT | tak | niepuste, limit rozmiaru w `app` | Surowa treść CSV (UTF-8) |
| suma_sha256 | VARCHAR(64) | tak | hex SHA-256 | Integralność paczki |
| status | VARCHAR(24) | tak | `{OCZEKUJE, PRZETWORZONO, BLAD}` | Stan odbioru przez `worker` |
| retencja_do | TIMESTAMPTZ | tak | `utworzono_w + interval '30 days'`, indeks | Termin usunięcia surowego pliku (`NFR-04`) |
| utworzono_w | TIMESTAMPTZ | tak | domyślnie `now()` | Moment wgrania |
| przetworzono_w | TIMESTAMPTZ | nie | `>= utworzono_w` | Moment zakończenia importu |

**Reguły integralności:** `worker` pobiera oczekujące wpisy atomowo przez `SELECT ... FOR UPDATE SKIP LOCKED`, aby uniknąć podwójnego przetworzenia. Zadanie czyszczące `worker` usuwa wpisy po przekroczeniu `retencja_do` (30 dni, spójnie z `KWARANTANNA_PACZKI` i `NFR-04`).

#### Encja: `KWARANTANNA_PACZKI`

**Opis:** Przechowuje paczki odrzucone na etapie walidacji schematu (`FR-03`) do diagnozy przez `ACT-03`.

| Atrybut | Typ | Wymagany | Ograniczenia / reguły | Opis |
| --- | --- | :---: | --- | --- |
| id | BIGINT | tak | PK, IDENTITY | Identyfikator kwarantanny |
| zlecenie_id | BIGINT | tak | FK → `ZLECENIE_SYNCHRONIZACJI.id` | Sesja, która wykryła błąd |
| powod | TEXT | tak | niepusty | Opis niezgodności schematu |
| dane_surowe | JSONB | tak | surowy ładunek / wiersze | Dane do inspekcji |
| retencja_do | TIMESTAMPTZ | tak | `utworzono_w + interval '30 days'`, indeks | Termin usunięcia (`NFR-04`) |
| utworzono_w | TIMESTAMPTZ | tak | domyślnie `now()` | Moment zapisu (UTC) |

**Reguły integralności:** Zadanie czyszczące `worker` usuwa rekordy po przekroczeniu `retencja_do` (30 dni zgodnie z `NFR-04`).

#### Encja: `REKORD_ZRODLOWY`

**Opis:** Znormalizowane rekordy kontrahentów i dokumentów pobrane z CRM lub ERP w trybie read-only (`OUT-01`).

| Atrybut | Typ | Wymagany | Ograniczenia / reguły | Opis |
| --- | --- | :---: | --- | --- |
| id | BIGINT | tak | PK, IDENTITY | Identyfikator rekordu |
| zlecenie_id | BIGINT | tak | FK → `ZLECENIE_SYNCHRONIZACJI.id` | Sesja źródłowa |
| system_zrodlowy | VARCHAR(16) | tak | `{CRM, ERP}` | System pochodzenia |
| id_zewnetrzne | VARCHAR(128) | tak | niepuste | ID rekordu w systemie źródłowym |
| typ_dokumentu | VARCHAR(32) | tak | `{KONTRAHENT, FAKTURA, ZAMOWIENIE}` | Typ obiektu biznesowego |
| nip_kontrahenta | VARCHAR(20) | tak | cyfry, indeks | Klucz uzgodnienia |
| kwota_brutto | NUMERIC(14,2) | nie | `>= 0` | Kwota dokumentu |
| waluta | VARCHAR(3) | nie | kod ISO 4217 | Waluta kwoty |
| status_zrodlowy | VARCHAR(40) | tak | niepusty | Status w CRM/ERP |
| dane_paczki | JSONB | tak | zminimalizowany zestaw pól (`NFR-04`) | Dodatkowe atrybuty bez zbędnych danych osobowych |
| utworzono_w | TIMESTAMPTZ | tak | domyślnie `now()` | Czas zapisu (UTC) |

**Reguły integralności:** Unikalność w obrębie jednej paczki: `UNIQUE (zlecenie_id, system_zrodlowy, id_zewnetrzne)`. Indeks na `(nip_kontrahenta, typ_dokumentu)` przyspiesza uzgadnianie i wykrywanie duplikatów (`FR-04`, `NFR-02`).

#### Encja: `WYJATEK_ROZBIEZNOSCI`

**Opis:** Wykryta niezgodność (duplikat, różnica kwoty lub statusu) oczekująca na decyzję człowieka (`FR-04`, `FR-05`, `FR-06`, `OUT-04`).

| Atrybut | Typ | Wymagany | Ograniczenia / reguły | Opis |
| --- | --- | :---: | --- | --- |
| id | BIGINT | tak | PK, IDENTITY | Identyfikator wyjątku |
| zlecenie_id | BIGINT | tak | FK → `ZLECENIE_SYNCHRONIZACJI.id` | Sesja, która utworzyła wyjątek |
| rozstrzygnal_id | BIGINT | nie | FK → `UZYTKOWNIK.id` | Operator (`ACT-01`) |
| typ_rozbieznosci | VARCHAR(32) | tak | `{DUPLIKAT, ROZNICA_KWOTY, ROZNICA_STATUSU}` | Klasa wyjątku |
| kod_reguly | VARCHAR(32) | tak | niepusty, np. `REG_DUP_NIP` | Kod reguły porównawczej (`GWT-09`, `GWT-10`) |
| klucz_biznesowy | VARCHAR(128) | tak | indeks | Klucz dopasowania (np. NIP + nr dok.) |
| wartosc_crm | JSONB | nie | migawka CRM | Stan w systemie CRM |
| wartosc_erp | JSONB | nie | migawka ERP | Stan w systemie ERP |
| roznica_kwoty | NUMERIC(14,2) | nie | może być ujemna | Wyliczona różnica kwot |
| status | VARCHAR(20) | tak | `{NOWA, ZATWIERDZONA, ODRZUCONA}` | Status z rozdz. 2.2 |
| komentarz_decyzji | TEXT | warunkowo | wymagany gdy status != `NOWA` | Uzasadnienie decyzji (`FR-06`) |
| wersja | INT | tak | domyślnie `1` | Blokada optymistyczna (`HTTP 409`) |
| utworzono_w | TIMESTAMPTZ | tak | domyślnie `now()` | Moment utworzenia |
| rozstrzygnieto_w | TIMESTAMPTZ | nie | wymagany gdy status != `NOWA` | Moment decyzji |

**Reguły integralności:** Ograniczenie `CHECK` wymusza niepusty `komentarz_decyzji` i `rozstrzygnieto_w` dla statusów `ZATWIERDZONA` oraz `ODRZUCONA`. Indeksy `(status, utworzono_w DESC)`, `(zlecenie_id)` oraz `(typ_rozbieznosci)` wspierają filtrowanie kolejki wyjątków (`FR-05`, `NFR-01`).

#### Encja: `LOG_AUDYTU`

**Opis:** Niezmienny (`append-only`) rejestr operacji biznesowych, decyzji i zdarzeń systemowych (`FR-07`, `NFR-03`, `NFR-04`).

| Atrybut | Typ | Wymagany | Ograniczenia / reguły | Opis |
| --- | --- | :---: | --- | --- |
| id | BIGINT | tak | PK, IDENTITY | Kolejny numer wpisu |
| zlecenie_id | BIGINT | nie | FK → `ZLECENIE_SYNCHRONIZACJI.id` | Powiązana sesja |
| wyjatek_id | BIGINT | nie | FK → `WYJATEK_ROZBIEZNOSCI.id` | Powiązany wyjątek |
| uzytkownik_id | BIGINT | nie | FK → `UZYTKOWNIK.id` | NULL dla procesu `worker` oraz nieudanych prób uwierzytelniania bez sesji (`HTTP 401`) |
| zdarzenie | VARCHAR(64) | tak | np. `WYJATEK_ZATWIERDZONY`, `HTTP_403` | Kod zdarzenia audytowego |
| szczegoly | JSONB | tak | bez haseł i tokenów | Kontekst zdarzenia |
| utworzono_w | TIMESTAMPTZ | tak | domyślnie `now()`, indeks | Czas zdarzenia (UTC) |

**Reguły integralności:** Rola bazodanowa aplikacji posiada wyłącznie uprawnienia `INSERT` i `SELECT` (brak `UPDATE` i `DELETE`). Minimalna retencja wynosi 5 lat (`NFR-04`); usuwanie wpisów starszych niż 5 lat realizuje osobna procedura administracyjna (partycjonowanie roczne po `utworzono_w` i usuwanie/archiwizacja partycji przez rolę DBA, nie rolę aplikacji).

## 4.2. Projekt przepływów danych: diagramy sekwencji

### SEQ-01: Ekstrakcja paczki, walidacja schematu i kwarantanna (FR-01, FR-02, FR-03, FR-04, FR-07; PROC-01)

```mermaid
sequenceDiagram
    autonumber
    actor A3 as ACT-03 Administrator
    participant APP as app (FastAPI)
    participant WRK as worker (APScheduler)
    participant DB as db (PostgreSQL 18)
    participant EXT as ACT-04 CRM/ERP API

    A3->>APP: POST /api/v1/synchronizacje (lub /csv)
    APP->>DB: INSERT ZLECENIE_SYNCHRONIZACJI (status: URUCHOMIONA)
    opt tryb CSV (FR-02)
        APP->>DB: INSERT IMPORT_CSV_STAGING (status: OCZEKUJE)
    end
    APP-->>A3: 202 Accepted {id, status: URUCHOMIONA}

    WRK->>DB: Pobiera zlecenie URUCHOMIONA (FOR UPDATE SKIP LOCKED)
    alt tryb API (FR-01)
        WRK->>EXT: GET /eksport (read-only, OUT-01)
        EXT-->>WRK: 200 OK (paczka JSON) lub błąd HTTP/timeout
    else tryb CSV (FR-02)
        WRK->>DB: SELECT zawartosc_utf8 FROM IMPORT_CSV_STAGING
    end

    alt błąd trwały (401/403) lub wyczerpane ponowienia (timeout/5xx)
        WRK->>DB: UPDATE ZLECENIE_SYNCHRONIZACJI (ZAKONCZONA_BLEDEM)
        WRK->>DB: INSERT LOG_AUDYTU (SESJA_BLAD)
    else schemat paczki niepoprawny (FR-03)
        WRK->>DB: INSERT KWARANTANNA_PACZKI (JSONB, retencja +30 dni)
        WRK->>DB: UPDATE ZLECENIE_SYNCHRONIZACJI (KWARANTANNA)
        WRK->>DB: INSERT LOG_AUDYTU (PACZKA_W_KWARANTANNIE)
    else schemat poprawny (FR-04)
        WRK->>DB: INSERT REKORD_ZRODLOWY + wykryte WYJATEK_ROZBIEZNOSCI (NOWA)
        WRK->>DB: UPDATE ZLECENIE_SYNCHRONIZACJI (ZAKONCZONA lub ZAKONCZONA_Z_WYJATKAMI)
        WRK->>DB: INSERT LOG_AUDYTU (SESJA_ZAKONCZONA)
    end
```

**Opis:** Proces `app` nie blokuje żądania HTTP (`NFR-01`); przekazuje zlecenie (a dla trybu awaryjnego również treść pliku CSV) przez PostgreSQL do `worker`. Ponowienia z wykładniczym odstępem czasu dotyczą wyłącznie błędów przejściowych (`timeout`, `5xx`), a błędy stałe (`401`/`403`) kończą sesję natychmiast.

### SEQ-02: Rozstrzygnięcie wyjątku z kontrolą RBAC, konfliktu i zapisem audytu (FR-05, FR-06, FR-07, FR-10; PROC-02)

```mermaid
sequenceDiagram
    autonumber
    actor A1 as ACT-01 Specjalista
    participant APP as app (FastAPI)
    participant DB as db (PostgreSQL 18)

    A1->>APP: PATCH /api/v1/wyjatki/{id} {status, komentarz, wersja}
    APP->>DB: Sprawdzenie sesji, CSRF i roli ACT-01
    alt brak uprawnień (np. ACT-02 lub brak sesji)
        APP->>DB: INSERT LOG_AUDYTU (HTTP_403 lub HTTP_401)
        APP-->>A1: 403/401 application/problem+json (RFC 9457)
    else brak wymaganego komentarza
        APP-->>A1: 400 Bad Request (RFC 9457: KOMENTARZ_WYMAGANY)
    else poprawne dane i uprawnienia
        APP->>DB: SELECT status, wersja FROM WYJATEK_ROZBIEZNOSCI WHERE id = :id FOR UPDATE
        alt status != NOWA lub wersja niezgodna
            APP->>DB: INSERT LOG_AUDYTU (HTTP_409_KONFLIKT)
            APP-->>A1: 409 Conflict (RFC 9457: KONFLIKT_WERSJI)
        else status = NOWA i wersja zgodna
            APP->>DB: UPDATE WYJATEK_ROZBIEZNOSCI (status, komentarz, wersja+1, rozstrzygnal_id)
            APP->>DB: INSERT LOG_AUDYTU (WYJATEK_ROZSTRZYGNIETY)
            APP-->>A1: 200 OK {id, status, wersja, rozstrzygnietoW}
        end
    end
```

**Opis:** Blokada wiersza `FOR UPDATE` połączona z polem `wersja` chroni przed równoległym nadpisaniem decyzji przez dwóch operatorów (`GWT-15`, `HTTP 409`). Aktualizacja statusu oraz wpis w `LOG_AUDYTU` wykonują się w jednej transakcji bazodanowej.

## 4.3. Specyfikacja interfejsów komunikacyjnych (API)

**Konwencje:**
* Prefiks `/api/v1`, format wymiany JSON (UTF-8), daty w ISO 8601 (UTC).
* Uwierzytelnianie sesyjne (`ADR-003`): ciasteczko sesyjne `HttpOnly`, `Secure`, `SameSite=Lax` oraz nagłówek `X-CSRF-Token` dla metod mutujących (`POST`, `PATCH`).
* Błędy zwracane w jednolitym formacie **RFC 9457** (`Content-Type: application/problem+json`, `NFR-07`, `GWT-14`):

```json
{
  "type": "https://zap-crm-erp.local/bledy/konflikt-wersji",
  "title": "Konflikt wersji rekordu",
  "status": 409,
  "detail": "Wyjątek został już rozstrzygnięty lub zmodyfikowany przez innego użytkownika.",
  "instance": "/api/v1/wyjatki/42"
}
```

### Zestawienie endpointów

| ID | Metoda | Ścieżka | Opis | Rola | FR | Kody odpowiedzi |
| --- | --- | --- | --- | --- | --- | --- |
| API-01 | POST | `/api/v1/auth/logowanie` | Utworzenie sesji w `SESJA_UZYTKOWNIKA` | publiczny | FR-10 | 200, 400, 401 |
| API-02 | POST | `/api/v1/auth/wylogowanie` | Usunięcie bieżącej sesji | ACT-01, ACT-02, ACT-03 | FR-10 | 204, 401 |
| API-03 | POST | `/api/v1/synchronizacje` | Ręczne zlecenie ekstrakcji z API CRM/ERP | ACT-03 | FR-01 | 202, 400, 401, 403 |
| API-04 | POST | `/api/v1/synchronizacje/csv` | Wgranie awaryjnego pliku CSV UTF-8 (`multipart/form-data`) | ACT-03 | FR-02 | 202, 400, 401, 403, 413 |
| API-05 | GET | `/api/v1/synchronizacje` | Lista sesji i wskaźników KPI (paginacja) | ACT-01, ACT-02, ACT-03 | FR-11 | 200, 401 |
| API-06 | GET | `/api/v1/kwarantanna` | Lista paczek w kwarantannie (z `retencja_do`) | ACT-03 | FR-03 | 200, 401, 403 |
| API-07 | GET | `/api/v1/wyjatki?status={s}&data_od={iso}&data_do={iso}&zlecenie_id={id}&kontrahent={nip}&typ={t}&strona={n}` | Filtrowana lista wyjątków z paginacją (kontrahent po `klucz_biznesowy`) | ACT-01, ACT-02 | FR-05 | 200, 400, 401, 403 |
| API-08 | GET | `/api/v1/wyjatki/{id}` | Szczegóły wyjątku i porównanie CRM vs ERP | ACT-01, ACT-02 | FR-05 | 200, 401, 403, 404 |
| API-09 | PATCH | `/api/v1/wyjatki/{id}` | Decyzja `ZATWIERDZONA`/`ODRZUCONA` z komentarzem | ACT-01 | FR-06, FR-07 | 200, 400, 401, 403, 404, 409 |
| API-10 | GET | `/api/v1/audyt?od={iso}&do={iso}&uzytkownik_id={id}` | Odczyt rejestru `LOG_AUDYTU` (dla `ACT-01`: własne) | ACT-01, ACT-02, ACT-03 | FR-07 | 200, 400, 401, 403, 405 |
| API-11 | GET | `/api/v1/audyt/eksport?format={csv\|json}` | Eksport raportu audytowego | ACT-02 | FR-08 | 200, 400, 401, 403 |
| API-12 | PATCH | `/api/v1/konektory/{id}` | Aktualizacja adresu bazowego, `regulyMapowania` i harmonogramu cron | ACT-03 | FR-09 | 200, 400, 401, 403, 404 |
| API-13 | POST | `/api/v1/uzytkownicy` | Utworzenie konta i przypisanie roli RBAC | ACT-03 | FR-10 | 201, 400, 401, 403, 409 |
| API-14 | GET | `/api/v1/uzytkownicy` | Lista kont użytkowników i przypisanych ról | ACT-03 | FR-10 | 200, 401, 403 |
| API-15 | PATCH | `/api/v1/uzytkownicy/{id}` | Zmiana roli RBAC lub dezaktywacja konta (`aktywny = false`) | ACT-03 | FR-10 | 200, 400, 401, 403, 404 |

**Uwagi kontraktowe:**
- Dla `API-10` (`/api/v1/audyt`) metody mutujące (`POST`, `PUT`, `PATCH`, `DELETE`) zwracają `405 Method Not Allowed` (RFC 9457) i rejestrują próbę w `LOG_AUDYTU`; przekazanie przez `ACT-01` parametru `uzytkownik_id` innego niż własny identyfikator konta zwraca `403 Forbidden` (RFC 9457) i rejestruje próbę w `LOG_AUDYTU`; zasób `/api/v1/audyt/{id}` nie jest udostępniany (`404 Not Found`), a rola bazodanowa aplikacji nie ma uprawnień `UPDATE`/`DELETE` (`GWT-17`).
- Dla `API-15` zmiana roli lub ustawienie `aktywny = false` natychmiast unieważnia aktywne sesje użytkownika w `SESJA_UZYTKOWNIKA` (`ADR-003`).

### Szczegóły wybranych endpointów

#### API-03: `POST /api/v1/synchronizacje`

**Żądanie:**

```json
{ "konektorKod": "ERP" }
```

**Odpowiedź `202 Accepted`:**

```json
{ "id": 108, "tryb": "API", "status": "URUCHOMIONA", "utworzonoW": "2026-12-21T14:15:00Z" }
```

**Błędy (RFC 9457):** `400` nieznany `konektorKod` · `401` brak sesji · `403` rola inna niż `ACT-03`

#### API-04: `POST /api/v1/synchronizacje/csv`

**Żądanie:** `multipart/form-data` z polami `konektorKod` (`CRM` lub `ERP`) oraz `plik` (UTF-8, rozszerzenie `.csv`).

**Odpowiedź `202 Accepted`:**

```json
{ "id": 109, "tryb": "CSV", "status": "URUCHOMIONA", "sumaSha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08" }
```

**Błędy (RFC 9457):** `400` błędne kodowanie UTF-8, rozszerzenie inne niż `.csv` lub pusty plik (odrzucenie synchroniczne przed utworzeniem sesji; brak kolumn nagłówka wykryty w `worker` skutkuje statusem `KWARANTANNA` wg `FR-03`) · `401` brak sesji · `403` rola inna niż `ACT-03` · `413` przekroczony limit rozmiaru

#### API-09: `PATCH /api/v1/wyjatki/{id}`

**Żądanie:**

```json
{ "status": "ZATWIERDZONA", "komentarz": "Potwierdzono korektę kwoty z fakturą źródłową FV/2026/12.", "wersja": 1 }
```

**Odpowiedź `200 OK`:**

```json
{ "id": 42, "status": "ZATWIERDZONA", "wersja": 2, "rozstrzygnalId": 7, "rozstrzygnietoW": "2026-12-21T14:22:10Z" }
```

**Błędy (RFC 9457):** `400` brak komentarza lub niedozwolony status · `401` brak sesji · `403` rola inna niż `ACT-01` · `404` brak rekordu · `409` status inny niż `NOWA` lub niezgodna `wersja`