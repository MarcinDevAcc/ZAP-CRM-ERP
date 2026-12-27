# 6. Macierz Śledzenia Wymagań (Traceability Matrix)

## 6.1. Wymagania funkcjonalne

| ID Wymagania | Opis skrócony | Priorytet | Proces | Kryteria GWT | Element Architektury (C4/API) | Tabela w ERD | Diagram Sekwencji | Cel (CEL) |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| FR-01 | Ekstrakcja paczek z REST API CRM/ERP (read-only) | Must | PROC-01 | `GWT-01..GWT-03` | `worker` (`connectors`), `app`; `ADR-004`; `API-03` | `KONFIGURACJA_KONEKTORA`, `ZLECENIE_SYNCHRONIZACJI`, `REKORD_ZRODLOWY` | `SEQ-01` | CEL-02 |
| FR-02 | Awaryjny import paczki z pliku CSV | Must | PROC-01 | `GWT-04`, `GWT-05` | `app` (upload), `worker`; `ADR-004`; `API-04` | `ZLECENIE_SYNCHRONIZACJI`, `IMPORT_CSV_STAGING`, `REKORD_ZRODLOWY` | `SEQ-01` | CEL-02 |
| FR-03 | Walidacja schematu i kwarantanna paczek | Must | PROC-01 | `GWT-06`, `GWT-07` | `worker` (`reconciliation`), `db`; `ADR-002`, `ADR-004`; `API-06` | `KWARANTANNA_PACZKI`, `ZLECENIE_SYNCHRONIZACJI` | `SEQ-01` | CEL-02 |
| FR-04 | Wykrywanie duplikatów i niezgodności | Must | PROC-01 | `GWT-08`, `GWT-09` | `worker` (`reconciliation`), `db`; `ADR-002`, `ADR-004` | `REKORD_ZRODLOWY`, `WYJATEK_ROZBIEZNOSCI` | `SEQ-01` | CEL-02 |
| FR-05 | Przeglądanie i filtrowanie kolejki wyjątków | Must | PROC-02 | `GWT-10`, `GWT-11` | `caddy`, `app` (`exceptions_ui`), `db`; `ADR-001`, `ADR-002`; `API-07`, `API-08` | `WYJATEK_ROZBIEZNOSCI` | `SEQ-02` | CEL-01 |
| FR-06 | Zatwierdzanie lub odrzucanie korekty z komentarzem | Must | PROC-02 | `GWT-12..GWT-15` | `caddy`, `app` (`exceptions_ui`), `db`; `ADR-001`, `ADR-002`, `ADR-003`; `API-09` | `WYJATEK_ROZBIEZNOSCI` | `SEQ-02` | CEL-01, CEL-03 |
| FR-07 | Niezmienny rejestr audytu decyzji i sesji | Must | PROC-01, PROC-02 | `GWT-16`, `GWT-17` | `app` (`audit`), `worker`, `db` (`append-only`); `ADR-002`, `ADR-003`; `API-09`, `API-10` | `LOG_AUDYTU` | `SEQ-01`, `SEQ-02` | CEL-03 |
| FR-08 | Eksport historii decyzji i raportów (CSV/JSON) | Should | PROC-02 | - | `app` (`audit`), `db`; `ADR-001`, `ADR-002`; `API-11` | `LOG_AUDYTU`, `WYJATEK_ROZBIEZNOSCI` | - | CEL-03 |
| FR-09 | Konfiguracja konektorów, reguł i harmonogramu | Should | PROC-01 | - | `app` (`admin_auth`), `worker`, `db`; `ADR-004`; `API-12` | `KONFIGURACJA_KONEKTORA` | - | CEL-02 |
| FR-10 | Zarządzanie kontami i egzekwowanie RBAC | Must | PROC-01, PROC-02 | `GWT-18`, `GWT-19` | `app` (`admin_auth`), `db`; `ADR-003`; `API-01`, `API-02`, `API-13`, `API-14`, `API-15` | `ROLA`, `UZYTKOWNIK`, `SESJA_UZYTKOWNIKA` | `SEQ-02` | CEL-03 |
| FR-11 | Podgląd historii sesji i wskaźników KPI | Should | PROC-01 | - | `app` (`audit`), `worker`, `db`; `ADR-001`, `ADR-004`; `API-05` | `ZLECENIE_SYNCHRONIZACJI` | - | CEL-01, CEL-02, CEL-03 |
| FR-12 | Zewnętrzne powiadomienia o awariach/kwarantannie | Could | PROC-01 | - | `worker` + `notify` (opcjonalnie); `ADR-004` | `ZLECENIE_SYNCHRONIZACJI`, `LOG_AUDYTU` | - | CEL-02 |
| FR-13 | Dwukierunkowy zapis zwrotny do CRM/ERP (OUT-01) | Won't (v1.0) | PROC-02 | poza zakresem v1.0 | poza zakresem v1.0 | poza zakresem v1.0 | poza zakresem v1.0 | poza zakresem v1.0 |
| FR-14 | Automatyczne rozstrzyganie wyjątków ML (OUT-04) | Won't (v1.0) | PROC-02 | poza zakresem v1.0 | poza zakresem v1.0 | poza zakresem v1.0 | poza zakresem v1.0 | poza zakresem v1.0 |

## 6.2. Wymagania niefunkcjonalne

| ID Wymagania | Opis skrócony | Element architektury / rozwiązanie | Rozdział / ADR | Sposób weryfikacji |
| :--- | :--- | :--- | :--- | :--- |
| NFR-01 | Czas odpowiedzi p95 < 500 ms (30 uż., 100 tys. rek.) | `app` (FastAPI), izolacja `worker`, indeksy i paginacja w `db` (PostgreSQL 18) | 3.2, 3.3, 4.1, 4.3, ADR-001, ADR-002, ADR-004 | test obciążeniowy (k6 / JMeter) |
| NFR-02 | Synchronizacja 10 000 rekordów <= 5 min | `worker` (`APScheduler 3.11`, `httpx 0.29`, `csv`), indeks `(nip_kontrahenta, typ_dokumentu)` | 3.2, 3.3, 4.1, 4.2, ADR-001, ADR-002, ADR-004 | test wydajnościowy zadania wsadowego |
| NFR-03 | Argon2id, TLS 1.2+, sekrety z ENV, audyt append-only | `caddy`, `app` (`pwdlib[argon2]`, sesje, CSRF, ENV), `worker`, `db` (`LOG_AUDYTU` append-only) | 3.1, 3.2, 3.3, 4.1, 4.3, 5.1, 5.3, ADR-001..ADR-004 | przegląd konfiguracji, SAST, testy HTTP 403/405 |
| NFR-04 | Minimalizacja RODO, retencja 5 lat / 30 dni | `db` (`KWARANTANNA_PACZKI.retencja_do` i `IMPORT_CSV_STAGING.retencja_do` +30 dni, `LOG_AUDYTU` 5 lat), minimalizacja `dane_paczki` | 3.2, 3.3, 4.1, 5.2, ADR-002..ADR-004 | przegląd schematu DB i test retencji |
| NFR-05 | Dostępność >= 99,5%, RPO <= 15 min, RTO <= 2 h | `db` (PostgreSQL 18 + kopia pełna i `WAL`) + magazyn S3-compatible w drugiej lokalizacji UE (`backup_s3`, koncepcja) | 3.1, 3.2, 3.3, 5.3, 5.4, ADR-002 | monitoring uptime i test odtworzenia backupu |
| NFR-06 | Zgodność interfejsu webowego z WCAG 2.1 AA | `app` (`Jinja2 3.1.6` + `htmx 2.x`, semantyczny HTML i CSS o kontraście >= 4,5:1, nawigacja klawiaturą) | 3.2, 3.3, ADR-001 | audyt Lighthouse/axe i test manualny |
| NFR-07 | Pokrycie testami >= 70%, błędy RFC 9457 | `app` (błędy `application/problem+json` RFC 9457 w `API-01..API-15`), `pytest` / `pytest-cov` | 3.3, 4.3, 5.1, 5.3, ADR-001, ADR-003 | raport pokrycia CI i testy kontraktowe API |
| NFR-08 | Konteneryzacja Docker Compose, 2 ostatnie wersje przeglądarek | `Docker Compose` (`caddy`, `app`, `worker`, `db`, wspólny obraz Python 3.13), UI >= 1280x720 px | 3.2, 3.3, 5.3, ADR-001, ADR-003, ADR-004 | test czystego uruchomienia i testy w przeglądarkach |

## 6.3. Kontrola pokrycia

| Miara | Wartość |
| :--- | :--- |
| Liczba FR Must / pokrytych | 8 / 8 (pełne pokrycie w rozdz. 2, 3, 4 i `ADR-001..ADR-004`; kryteria `GWT-01..GWT-19`) |
| Liczba NFR / pokrytych | 8 / 8 (pełne pokrycie w rozdz. 2, 3, 4, 5 i `ADR-001..ADR-004`) |
| Elementy architektury bez powiązanego wymagania | brak (`caddy`, `app`, `worker`, `db`, `notify`, `backup_s3` powiązane z `FR-01..FR-12`, `NFR-01..NFR-08`, `OGR-01`) |
| Tabele ERD bez powiązanego wymagania | brak (wszystkie 10 tabel `ROLA`..`LOG_AUDYTU` powiązane z `FR-01..FR-12` oraz `NFR-01..NFR-04`) |