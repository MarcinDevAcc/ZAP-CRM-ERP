# 3. Architektura Systemu i Decyzje Technologiczne

## 3.1. Architektura wysokopoziomowa - C4 Context (system w otoczeniu)

```mermaid
flowchart TB
    act01["ACT-01: Specjalista ds. Rozliczeń<br/>[Osoba]<br/>Obsługuje kolejkę wyjątków"]
    act02["ACT-02: Audytor / Kontroler Finansowy<br/>[Osoba]<br/>Przegląda audyt i eksportuje raporty"]
    act03["ACT-03: Administrator Integracji<br/>[Osoba]<br/>Konfiguruje źródła, reguły i RBAC"]

    sys["ZAP-CRM-ERP<br/>[System - projektowany]<br/>Warstwa uzgadniania i audytu rozbieżności<br/>między CRM i ERP (read-only wobec źródeł)"]

    act04["ACT-04: Systemy CRM i ERP<br/>[System zewnętrzny]<br/>Źródła danych kontrahentów i dokumentów"]
    notify["Usługa powiadomień<br/>[System zewnętrzny, opcjonalnie FR-12]<br/>Bramka SMTP lub webhook HTTPS"]
    backup_s3["Magazyn obiektowy S3 (region UE)<br/>[System zewnętrzny, koncepcja OGR-01]<br/>Zewnętrzne kopie pełne i archiwum WAL"]

    act01 -- "Przegląda wyjątki, zatwierdza/odrzuca korekty<br/>[HTTPS]" --> sys
    act02 -- "Przegląda rejestr audytu i eksportuje zestawienia<br/>[HTTPS]" --> sys
    act03 -- "Zarządza kontami, regułami, uruchamia sesje, wgrywa CSV<br/>[HTTPS]" --> sys
    sys -- "Pobiera dane źródłowe (read-only, OUT-01)<br/>[REST GET / HTTPS]" --> act04
    sys -. "Wysyła alerty o błędach i kwarantannie (FR-12, Could)<br/>[SMTP / HTTPS]" .-> notify
    sys -. "Archiwizuje kopie pełne i WAL (koncepcja, rozdz. 5.4)<br/>[S3 API / HTTPS]" .-> backup_s3

    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef system fill:#1168bd,color:#fff,stroke:#0b4884
    classDef external fill:#999999,color:#fff,stroke:#6b6b6b
    class act01,act02,act03 person
    class sys system
    class act04,notify,backup_s3 external
```

**Opis:** System `ZAP-CRM-ERP` udostępnia panel webowy wyłącznie dla trzech wewnętrznych ról ludzkich (`ACT-01` Specjalista ds. Rozliczeń, `ACT-02` Audytor / Kontroler Finansowy, `ACT-03` Administrator Integracji), zdefiniowanych w rozdziale 2.1. Po stronie wejścia system pobiera paczki kontrahentów i dokumentów z zewnętrznych systemów CRM i ERP (`ACT-04`) w trybie ściśle tylko do odczytu (`OUT-01`, brak zapisu zwrotnego). W razie niedostępności API albo błędu stałego `HTTP 401`/`403` `ACT-03` wgrywa przez panel awaryjny plik CSV w UTF-8 (`FR-02`). Zależność `ZAL-02` (dostępność tokenowego REST API i awaryjnego eksportu CSV w systemach źródłowych) pozostaje do potwierdzenia z Zamawiającym. Połączenia przerywane oznaczają integracje opcjonalne lub infrastrukturalne: zewnętrzną bramkę alertów dla wymagania `FR-12` o priorytecie `Could` oraz docelowy magazyn S3-compatible w drugiej lokalizacji na terenie UE dla kopii zapasowych (`OGR-01`, `NFR-05`, koncepcja do rozdz. 5.4).

## 3.2. Architektura komponentowa - C4 Container

```mermaid
flowchart TB
    act01["ACT-01: Specjalista ds. Rozliczeń<br/>[Osoba / przeglądarka]"]
    act02["ACT-02: Audytor / Kontroler Finansowy<br/>[Osoba / przeglądarka]"]
    act03["ACT-03: Administrator Integracji<br/>[Osoba / przeglądarka]"]

    subgraph granica["System ZAP-CRM-ERP (granica systemu)"]
        proxy["Serwer reverse proxy<br/>[Kontener C4: Caddy 2.11]<br/>Terminacja TLS 1.2+/1.3, nagłówki bezpieczeństwa"]
        app["Aplikacja webowa i API<br/>[Kontener C4: Python 3.13 + FastAPI + Jinja2/htmx 2.x]<br/>UI SSR, REST API (RFC 9457), sesje, RBAC, start sesji"]
        worker["Proces roboczy ETL i utrzymania<br/>[Kontener C4: Python 3.13 + APScheduler 3.11 + httpx 0.29]<br/>Harmonogram, ekstrakcja GET, CSV, walidacja, retencja"]
        db[("Relacyjna baza danych<br/>[Kontener C4: PostgreSQL 18]<br/>Dane domenowe, kwarantanna JSONB, audyt append-only, sesje")]
    end

    act04["ACT-04: Systemy CRM i ERP<br/>[System zewnętrzny]"]
    notify["Usługa powiadomień<br/>[System zewnętrzny, FR-12]"]
    backup_s3["Magazyn obiektowy S3 (region UE)<br/>[System zewnętrzny, OGR-01]"]

    act01 -- "Obsługa kolejki wyjątków<br/>[HTTPS]" --> proxy
    act02 -- "Odczyt audytu i eksporty<br/>[HTTPS]" --> proxy
    act03 -- "Administracja, start sesji, upload CSV<br/>[HTTPS]" --> proxy
    proxy -- "Przekazuje ruch (sieć wewnętrzna)<br/>[HTTP]" --> app
    app -- "Odczyt/zapis, sesje, zlecenia sesji<br/>[SQL / TCP 5432]" --> db
    worker -- "Odbiór zleceń, zapis wyników, blokady<br/>[SQL / TCP 5432]" --> db
    worker -- "Odczyt danych (read-only, OUT-01)<br/>[REST GET / HTTPS]" --> act04
    worker -. "Wysyła alerty (opcjonalnie, FR-12)<br/>[SMTP / HTTPS]" .-> notify
    db -. "Archiwizacja WAL i kopia dobowa<br/>(koncepcja, rozdz. 5.4) [S3 API / HTTPS]" .-> backup_s3

    classDef person fill:#08427b,color:#fff,stroke:#052e56
    classDef container fill:#438dd5,color:#fff,stroke:#2e6295
    classDef external fill:#999999,color:#fff,stroke:#6b6b6b
    class act01,act02,act03 person
    class proxy,app,worker,db container
    class act04,notify,backup_s3 external
```

| Kontener C4 | Odpowiedzialność | Technologia | Komunikacja |
| :--- | :--- | :--- | :--- |
| Serwer reverse proxy (`caddy`) | Terminacja `TLS 1.2+` / `1.3`, automatyczna obsługa certyfikatów, przekierowanie HTTP na HTTPS, nagłówki bezpieczeństwa. | `Caddy 2.11` (`2.11.9`) | `HTTPS` z przeglądarkami `ACT-01..ACT-03`; `HTTP` w wewnętrznej sieci do `app`. |
| Aplikacja webowa i API (`app`) | Serwowanie widoków HTML (SSR), interaktywne filtrowanie fragmentów kolejki, REST API zgodne z OpenAPI 3 i błędami `RFC 9457`, uwierzytelnianie sesyjne, CSRF, RBAC (`Depends`), przyjmowanie ręcznych zleceń sesji (`FR-01`) i plików CSV (`FR-02`). | `Python 3.13` (`3.13.18`), `FastAPI 0.168.3`, `Pydantic v2`, `Jinja2 3.1.6`, `htmx 2.x`, `pwdlib[argon2] 0.4.2`, `SQLAlchemy 2.x` | `HTTP` od `proxy`; `SQL / TCP 5432` do `db`. |
| Proces roboczy ETL i utrzymania (`worker`) | Harmonogram `PROC-01` w strefie `UTC`, podejmowanie zleceń z `db` (polling lub `LISTEN/NOTIFY` z `pg_try_advisory_lock`), ekstrakcja `GET` (`exponential backoff` dla `timeout`/`5xx`), import CSV UTF-8, walidacja schematu, uzgadnianie, zapis *heartbeat*, usuwanie kwarantanny po 30 dniach (`NFR-04`) i wygasłych sesji (`ADR-003`), opcjonalne alerty (`FR-12`). | Ten sam obraz `Python 3.13` co `app`, `APScheduler 3.11.3` (`<4`), `httpx 0.29.0` (tylko `GET`), moduł standardowy `csv`, `SQLAlchemy 2.x` | `SQL / TCP 5432` do `db`; `REST GET / HTTPS` do `ACT-04`; opcjonalnie `SMTP / HTTPS` do `notify`. |
| Relacyjna baza danych (`db`) | Transakcyjne składowanie encji domenowych, surowych paczek kwarantanny (`JSONB`), niezmiennego audytu (`REVOKE UPDATE, DELETE` dla roli aplikacyjnej), sesji użytkowników oraz tabeli zleceń uruchomienia sesji. | `PostgreSQL 18` (`18.7`, wsparcie bezpieczeństwa do 2030-11-14), migracje schematu przez `Alembic` | `SQL / TCP 5432` z `app` i `worker`; docelowo `S3 API / HTTPS` do `backup_s3` (koncepcja z `ADR-002`). |

**Rozróżnienie kontenerów C4, usług Docker i modułów logicznych:**

* W modelu C4 kontener oznacza niezależnie uruchamialną jednostkę aplikacyjną lub magazyn danych. W docelowym pliku `Docker Compose` cztery kontenery C4 mapują się w relacji 1:1 na cztery usługi uruchomieniowe (`caddy`, `app`, `worker`, `db`), przy czym `app` i `worker` używają tego samego obrazu Python uruchamianego innym poleceniem startowym (`ADR-001`, `ADR-004`). Przeglądarka użytkownika wykonuje widoki `Jinja2 + htmx 2.x` i nie tworzy osobnego kontenera SPA.
* Magazyn obiektowy `backup_s3` i bramka `notify` leżą poza stosem `Docker Compose`. Zgodnie z `OGR-02` w cz. 1 przedmiotu nie powstają pliki `Dockerfile`, `docker-compose.yml` ani kod źródłowy aplikacji.
* Moduły funkcjonalne `MOD-01..MOD-05` z rozdziału 1.3 nie są osobnymi kontenerami ani mikroserwisami, lecz pakietami Python wewnątrz monolitu modularnego (wymuszenie granic importów testem w CI zgodnie z `ADR-001`).
* Ręczne zlecenia sesji zapisują wpis techniczny w tabeli pomocniczej w `db`, bez rozszerzania słownika statusów biznesowych `PROC-01` (`URUCHOMIONA`, `ZAKONCZONA`, `ZAKONCZONA_Z_WYJATKAMI`, `ZAKONCZONA_BLEDEM`, `KWARANTANNA`). Sposób przekazywania zawartości pliku CSV z `app` do `worker` (tabela stagingowa w `db` albo współdzielony wolumen) zostanie rozstrzygnięty w `docs/04_dane_i_logika.md`.

| Moduł (`MOD`) | Pakiet Python (monolit) | Kontener C4 wykonujący logikę | Zakres wymagań (`FR`) |
| :--- | :--- | :--- | :--- |
| `MOD-01` Konektor ekstrakcji CRM i ERP | `connectors` | `worker` (wykonanie), `app` (wyzwolenie ręczne, upload CSV) | `FR-01`, `FR-02`, `FR-12` (`Could`) |
| `MOD-02` Silnik walidacji i uzgadniania | `reconciliation` | `worker`, `db` | `FR-03`, `FR-04` |
| `MOD-03` Kolejka wyjątków i panel decyzji | `exceptions_ui` | `app`, `db` | `FR-05`, `FR-06` |
| `MOD-04` Rejestr audytu i raportowanie sesji | `audit` | `app` (odczyt, eksport), `worker` (zapis zdarzeń, *heartbeat*), `db` | `FR-07`, `FR-08`, `FR-11` |
| `MOD-05` Administracja integracją i RBAC | `admin_auth` | `app` (konta, RBAC, reguły), `worker` (harmonogram, retencja), `db` | `FR-09`, `FR-10` |

## 3.3. Stos technologiczny i uzasadnienie wyboru

Zestawienie odzwierciedla stabilne wydania bibliotek zweryfikowane w decyzjach `ADR-001..ADR-004` na dzień `2026-12-21`.

| Warstwa | Wybór | Uzasadnienie (odwołanie do NFR / ograniczeń) | Rozważane alternatywy | ADR |
| :--- | :--- | :--- | :--- | :--- |
| Backend i API | `Python 3.13` (`3.13.18`, PEP 719, wsparcie do X 2029) + `FastAPI 0.168.3` + `Pydantic v2` | Jeden język dla API, widoków HTML, ETL i testów; natywne OpenAPI 3 i globalny handler błędów `RFC 9457` (`NFR-01`, `NFR-07`, `NFR-08`, `ZAL-01`, `OGR-02`). | Django + DRF; mikroserwisy; `Python 3.14`/`3.15` | [ADR-001](adr/ADR-001-styl-architektury-i-stos.md) |
| Frontend (UI) | `Jinja2 3.1.6` + `htmx 2.x` (stabilny tag `latest`), semantyczny HTML i CSS | Eliminuje osobny build Node/Vite i konfigurację CORS; ułatwia dostępność WCAG 2.1 AA (kontrast >= 4,5:1, nawigacja klawiaturą) oraz obsługę przeglądarek >= 1280x720 px (`NFR-06`, `NFR-08`, `OUT-02`). Odrzucono `htmx 4.0.0` (tag `next`) z uwagi na zmiany niekompatybilne. | SPA (React / TypeScript); `htmx 4.0.0` | [ADR-001](adr/ADR-001-styl-architektury-i-stos.md) |
| Baza danych i migracje | `PostgreSQL 18` (`18.7`, wsparcie do XI 2030) + `SQLAlchemy 2.x` + `Alembic` | Natywna archiwizacja `WAL` pod `RPO <= 15 min` i `RTO <= 2 h` (`NFR-05`), `JSONB` dla kwarantanny (`FR-03`), `uuidv7()` i indeksy B-tree/GIN pod 100 tys. rekordów (`NFR-01`), uprawnienia `REVOKE UPDATE, DELETE` dla audytu `append-only` (`NFR-03`) oraz retencja (`NFR-04`). | MySQL 8.x (`binlog`); SQLite; `PostgreSQL 19.0` | [ADR-002](adr/ADR-002-relacyjna-baza-danych.md) |
| Uwierzytelnianie i RBAC | Sesje serwerowe w PostgreSQL (ciasteczko `HttpOnly`, `Secure`, `SameSite=Lax`) + `pwdlib[argon2] 0.4.2` (`Argon2id`) + CSRF + `Depends` | Natychmiastowe unieważnienie sesji przy wylogowaniu lub zmianie roli dla `ACT-01..ACT-03` (`FR-10`), `Argon2id` i sekrety z ENV (`NFR-03`), prosta testowalność macierzy uprawnień `HTTP 403`/`405` (`NFR-07`). | JWT (`access` + `refresh`); OpenID Connect (Keycloak) | [ADR-003](adr/ADR-003-uwierzytelnianie-i-rbac.md) |
| Przetwarzanie wsadowe i ekstrakcja | Proces `worker` + `APScheduler 3.11.3` (`<4`) + `httpx 0.29.0` (tylko `GET`) + moduł stdlib `csv` | Izoluje partię 10 000 rekordów (<= 5 min, `NFR-02`) od panelu webowego (`NFR-01`); blokada metod innych niż `GET` wymusza `OUT-01`; obsługuje ponowienia `timeout`/`5xx`, CSV UTF-8 (`FR-02`, `ZAL-02`), strefę `UTC` i czyszczenie kwarantanny po 30 dniach (`NFR-04`). | Celery + Redis/RabbitMQ; webhooki push / `BackgroundTasks`; `APScheduler 4.0.0a6`; `httpx 1.0` (`dev`) | [ADR-004](adr/ADR-004-przetwarzanie-wsadowe-i-ekstrakcja.md) |
| Protokoły i formaty | `REST + JSON` (OpenAPI 3), błędy `application/problem+json` (`RFC 9457`), CSV UTF-8, `TLS 1.2+` / `HTTPS` | Spójne błędy REST API (`NFR-07`), szyfrowana komunikacja (`NFR-03`), zgodność z awaryjnym importem i eksportem (`FR-02`, `FR-08`, `ZAL-02`). | GraphQL, gRPC | [ADR-001](adr/ADR-001-styl-architektury-i-stos.md), [ADR-004](adr/ADR-004-przetwarzanie-wsadowe-i-ekstrakcja.md) |
| Reverse proxy i uruchomienie | `Caddy 2.11` (`2.11.9`) + `Docker Compose` (`caddy`, `app`, `worker`, `db`) | Automatyczne `TLS 1.2+` i nagłówki bezpieczeństwa (`NFR-03`); uruchomienie z czystego klonu repozytorium bez ręcznej instalacji zależności (`NFR-08`). | Nginx + Certbot; uruchamianie bez kontenerów | [ADR-001](adr/ADR-001-styl-architektury-i-stos.md) |
| Hosting i kopie zapasowe | VPS w regionie UE + dobowa kopia pełna i ciągły `WAL` do storage S3-compatible w drugiej lokalizacji UE (np. `pgBackRest` lub `wal-g`, koncepcja do rozdz. 5.4) | Przetwarzanie i kopie wyłącznie w UE (`OGR-01`), odzyskiwanie `RPO <= 15 min` i `RTO <= 2 h`, dostępność >= 99,5% (`NFR-05`). | Pojedynczy dysk bez drugiej lokalizacji; regiony spoza UE | [ADR-002](adr/ADR-002-relacyjna-baza-danych.md) |
| Testy (cz. 2 projektu) | `pytest` + `pytest-cov` + `TestClient` (`httpx`) | Pokrycie testami jednostkowymi i integracyjnymi >= 70% dla `MOD-02` i `FR-10` oraz testy kontraktowe `RFC 9457` (`NFR-07`). | `unittest` | [ADR-001](adr/ADR-001-styl-architektury-i-stos.md) |

## 3.4. Kluczowe decyzje architektoniczne (ADR)

Pełna treść decyzji znajduje się w katalogu [adr/](adr/README.md). Zestawienie:

| ID | Decyzja | Status | Powiązane wymagania |
| :--- | :--- | :---: | :--- |
| [ADR-001](adr/ADR-001-styl-architektury-i-stos.md) | Styl architektury monolitu modularnego i stos aplikacji webowej | przyjęta | `MOD-01..MOD-05`, `FR-01..FR-12`, `NFR-01`, `NFR-02`, `NFR-03`, `NFR-06`, `NFR-07`, `NFR-08`, `OUT-02`, `OGR-01`, `OGR-02`, `ZAL-01` |
| [ADR-002](adr/ADR-002-relacyjna-baza-danych.md) | Relacyjna baza danych PostgreSQL z archiwizacją WAL | przyjęta | `FR-03`, `FR-04`, `FR-06`, `FR-07`, `NFR-01`, `NFR-02`, `NFR-03`, `NFR-04`, `NFR-05`, `OGR-01`, `CEL-02`, `CEL-03` |
| [ADR-003](adr/ADR-003-uwierzytelnianie-i-rbac.md) | Uwierzytelnianie sesyjne w bazie danych, Argon2id i model RBAC | przyjęta | `ACT-01..ACT-04`, `FR-06`, `FR-07`, `FR-10`, `GWT-14`, `GWT-17..GWT-19`, `NFR-03`, `NFR-04`, `NFR-07`, `OGR-01`, `ZAL-02` |
| [ADR-004](adr/ADR-004-przetwarzanie-wsadowe-i-ekstrakcja.md) | Przetwarzanie wsadowe w osobnym procesie roboczym, odczyt HTTP read-only i awaryjny import CSV | przyjęta | `MOD-01`, `MOD-02`, `MOD-04`, `MOD-05`, `PROC-01`, `FR-01..FR-04`, `FR-09`, `FR-12`, `GWT-01..GWT-09`, `NFR-01..NFR-04`, `NFR-08`, `OUT-01`, `OUT-04`, `ZAL-02` |