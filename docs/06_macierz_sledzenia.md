# 6. Matryca Śledzenia Wymagań (Traceability Matrix)

## 6.1. Wymagania funkcjonalne

| ID Wymagania | Opis skrócony | Priorytet | Proces | Element Architektury (C4/API) | Tabela w ERD | Diagram Sekwencji | Cel (CEL) |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| FR-01 | Ekstrakcja paczek z REST API CRM/ERP (read-only) | Must | PROC-01 | `worker` (`connectors` / `MOD-01`), `app` (start ręczny); `ADR-004` (API: rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-02 |
| FR-02 | Awaryjny import paczki z pliku CSV | Must | PROC-01 | `app` (`connectors` / `MOD-01`, upload CSV), `worker` (przetwarzanie); `ADR-004` (API: rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-02 |
| FR-03 | Walidacja schematu i kwarantanna paczek | Must | PROC-01 | `worker` (`reconciliation` / `MOD-02`), `db` (`JSONB`); `ADR-002`, `ADR-004` (API: rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-02 |
| FR-04 | Wykrywanie duplikatów i niezgodności | Must | PROC-01 | `worker` (`reconciliation` / `MOD-02`), `db`; `ADR-002`, `ADR-004` (API: rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-02 |
| FR-05 | Przeglądanie i filtrowanie kolejki wyjątków | Must | PROC-02 | `caddy`, `app` (`exceptions_ui` / `MOD-03`), `db`; `ADR-001`, `ADR-002` (API: rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-01 |
| FR-06 | Zatwierdzanie lub odrzucanie korekty z komentarzem | Must | PROC-02 | `caddy`, `app` (`exceptions_ui` / `MOD-03`), `db`; `ADR-001`, `ADR-002`, `ADR-003` (API: rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-01, CEL-03 |
| FR-07 | Niezmienny rejestr audytu decyzji i sesji | Must | PROC-02 | `app` (`audit` / `MOD-04`), `worker` (zapis), `db` (`append-only`); `ADR-002`, `ADR-003` (API: rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-03 |
| FR-08 | Eksport historii decyzji i raportów (CSV/JSON) | Should | PROC-02 | `app` (`audit` / `MOD-04`), `db`; `ADR-001`, `ADR-002` (API: rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-03 |
| FR-09 | Konfiguracja konektorów, reguł i harmonogramu | Should | PROC-01 | `app` (`admin_auth` / `MOD-05`), `worker` (`APScheduler`), `db`; `ADR-004` (API: rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-02 |
| FR-10 | Zarządzanie kontami i egzekwowanie RBAC | Must | PROC-01, PROC-02 | `app` (`admin_auth` / `MOD-05`, sesje i RBAC), `db`; `ADR-003` (API: rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-03 |
| FR-11 | Podgląd historii sesji i wskaźników KPI | Should | PROC-01 | `app` (`audit` / `MOD-04`), `worker` (*heartbeat*), `db`; `ADR-001`, `ADR-004` (API: rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-01, CEL-02, CEL-03 |
| FR-12 | Zewnętrzne powiadomienia o awariach/kwarantannie | Could | PROC-01 | `worker` + zewnętrzna usługa powiadomień (`notify`, opcjonalnie); `ADR-004` (API: rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-02 |
| FR-13 | Dwukierunkowy zapis zwrotny do CRM/ERP (OUT-01) | Won't (v1.0) | PROC-02 | poza zakresem v1.0 | poza zakresem v1.0 | poza zakresem v1.0 | poza zakresem v1.0 |
| FR-14 | Automatyczne rozstrzyganie wyjątków ML (OUT-04) | Won't (v1.0) | PROC-02 | poza zakresem v1.0 | poza zakresem v1.0 | poza zakresem v1.0 | poza zakresem v1.0 |

## 6.2. Wymagania niefunkcjonalne

| ID Wymagania | Opis skrócony | Element architektury / rozwiązanie | Rozdział / ADR | Sposób weryfikacji |
| :--- | :--- | :--- | :--- | :--- |
| NFR-01 | Czas odpowiedzi p95 < 500 ms (30 uż., 100 tys. rek.) | `app` (FastAPI), izolacja `worker`, `db` (PostgreSQL 18; indeksy i paginacja do opisania w rozdz. 4) | 3.2, 3.3, 4.1 (v0.9), ADR-001, ADR-002, ADR-004 | test obciążeniowy (k6 / JMeter) |
| NFR-02 | Synchronizacja 10 000 rekordów <= 5 min | `worker` (`APScheduler 3.11`, `httpx 0.29`, `csv`), przetwarzanie wsadowe poza procesem `app` | 3.2, 3.3, 4.x (v0.9), ADR-004 | test wydajnościowy zadania wsadowego |
| NFR-03 | Argon2id, TLS 1.2+, sekrety z ENV, audyt append-only | `caddy` (TLS 1.2+), `app` (`pwdlib[argon2]`, sesje, CSRF, ENV), `worker` (`GET`, ENV), `db` (audyt `append-only`) | 3.1, 3.2, 3.3, 5.1 (v0.9), ADR-001, ADR-002, ADR-003, ADR-004 | przegląd konfiguracji, SAST, testy HTTP 403/405 |
| NFR-04 | Minimalizacja RODO, retencja 5 lat / 30 dni | `db` (retencja 5 lat / 30 dni), `worker` (cykliczne czyszczenie kwarantanny i sesji), minimalizacja pól | 3.2, 3.3, 5.2 (v0.9), ADR-002, ADR-003, ADR-004 | przegląd schematu DB i test retencji |
| NFR-05 | Dostępność >= 99,5%, RPO <= 15 min, RTO <= 2 h | `db` (PostgreSQL 18 + kopia pełna i `WAL`) + magazyn S3-compatible w drugiej lokalizacji UE (`backup_s3`, koncepcja) | 3.1, 3.2, 3.3, 5.3, 5.4 (v0.9), ADR-002 | monitoring uptime i test odtworzenia backupu |
| NFR-06 | Zgodność interfejsu webowego z WCAG 2.1 AA | `app` (`Jinja2 3.1.6` + `htmx 2.x`, semantyczny HTML i CSS o kontraście >= 4,5:1, nawigacja klawiaturą) | 3.2, 3.3, ADR-001 | audyt Lighthouse/axe i test manualny |
| NFR-07 | Pokrycie testami >= 70%, błędy RFC 9457 | `app` (globalny handler błędów `RFC 9457`, Pydantic v2), `pytest` / `pytest-cov` / `TestClient` dla `MOD-02` i `FR-10` | 3.3, 4.x, 5.x (v0.9), ADR-001, ADR-003 | raport pokrycia CI i testy kontraktowe API |
| NFR-08 | Konteneryzacja Docker Compose, 2 ostatnie wersje przeglądarek | `Docker Compose` (`caddy`, `app`, `worker`, `db`, wspólny obraz Python 3.13), brak Node.js i brokera, UI >= 1280x720 px | 3.2, 3.3, 5.x (v0.9), ADR-001, ADR-003, ADR-004 | test czystego uruchomienia i testy w przeglądarkach |

## 6.3. Kontrola pokrycia

| Miara | Wartość |
| :--- | :--- |
| Liczba FR Must / pokrytych | 8 / 0 w pełni (8/8 ma GWT oraz kontener/moduł i ADR w rozdz. 3; brak encji/API z rozdz. 4) |
| Liczba NFR / pokrytych | 8 / 1 w pełni w dokumentacji (`NFR-06`); 7/8 powiązane z rozdz. 3 i `ADR-001..ADR-004`, szczegóły w rozdz. 4-5 |
| Elementy architektury bez powiązanego wymagania | brak (`caddy`, `app`, `worker`, `db`, `notify` i `backup_s3` powiązane z `FR-01..FR-12`, `NFR-01..NFR-08` i `OGR-01`) |
| Tabele ERD bez powiązanego wymagania | planowane (rozdz. 4, v0.9) |