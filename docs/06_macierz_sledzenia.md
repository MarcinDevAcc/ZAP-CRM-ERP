# 6. Matryca Śledzenia Wymagań (Traceability Matrix)

<!--
Właściciel wiodący: QA / Tech Writer. Aktualizuje ją autor każdego PR zmieniającego wymagania lub elementy projektu.
Minimum: 100% FR "Must" i 100% NFR ma powiązanie z co najmniej jednym elementem architektury/danych/sekwencji.
Typowe błędy: macierz uzupełniana w ostatniej chwili i niezgodna z treścią; ID nieistniejące w rozdziałach;
"osierocone" wymagania (brak realizacji) lub "osierocone" elementy projektu (brak wymagania, które uzasadnia ich istnienie).
-->

## 6.1. Wymagania funkcjonalne

| ID Wymagania | Opis skrócony | Priorytet | Proces | Element Architektury (C4/API) | Tabela w ERD | Diagram Sekwencji | Cel (CEL) |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| FR-01 | Ekstrakcja paczek z REST API CRM/ERP (read-only) | Must | PROC-01 | planowane (rozdz. 3, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-02 |
| FR-02 | Awaryjny import paczki z pliku CSV | Must | PROC-01 | planowane (rozdz. 3, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-02 |
| FR-03 | Walidacja schematu i kwarantanna paczek | Must | PROC-01 | planowane (rozdz. 3, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-02 |
| FR-04 | Wykrywanie duplikatów i niezgodności | Must | PROC-01 | planowane (rozdz. 3, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-02 |
| FR-05 | Przeglądanie i filtrowanie kolejki wyjątków | Must | PROC-02 | planowane (rozdz. 3, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-01 |
| FR-06 | Zatwierdzanie lub odrzucanie korekty z komentarzem | Must | PROC-02 | planowane (rozdz. 3, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-01, CEL-03 |
| FR-07 | Niezmienny rejestr audytu decyzji i sesji | Must | PROC-02 | planowane (rozdz. 3, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-03 |
| FR-08 | Eksport historii decyzji i raportów (CSV/JSON) | Should | PROC-02 | planowane (rozdz. 3, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-03 |
| FR-09 | Konfiguracja konektorów, reguł i harmonogramu | Should | PROC-01 | planowane (rozdz. 3, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-02 |
| FR-10 | Zarządzanie kontami i egzekwowanie RBAC | Must | PROC-01, PROC-02 | planowane (rozdz. 3, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-03 |
| FR-11 | Podgląd historii sesji i wskaźników KPI | Should | PROC-01 | planowane (rozdz. 3, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-01, CEL-02, CEL-03 |
| FR-12 | Zewnętrzne powiadomienia o awariach/kwarantannie | Could | PROC-01 | planowane (rozdz. 3, v0.9) | planowane (rozdz. 4, v0.9) | planowane (rozdz. 4, v0.9) | CEL-02 |
| FR-13 | Dwukierunkowy zapis zwrotny do CRM/ERP (OUT-01) | Won't (v1.0) | PROC-02 | poza zakresem v1.0 | poza zakresem v1.0 | poza zakresem v1.0 | poza zakresem v1.0 |
| FR-14 | Automatyczne rozstrzyganie wyjątków ML (OUT-04) | Won't (v1.0) | PROC-02 | poza zakresem v1.0 | poza zakresem v1.0 | poza zakresem v1.0 | poza zakresem v1.0 |

## 6.2. Wymagania niefunkcjonalne

| ID Wymagania | Opis skrócony | Element architektury / rozwiązanie | Rozdział / ADR | Sposób weryfikacji |
| :--- | :--- | :--- | :--- | :--- |
| NFR-01 | Czas odpowiedzi p95 < 500 ms (30 uż., 100 tys. rek.) | Indeksy na tabelach wyjątków i audytu, paginacja zapytań REST API (planowane) | 4.1, ADR (v0.9) | test obciążeniowy (k6 / JMeter) |
| NFR-02 | Synchronizacja 10 000 rekordów <= 5 min | Przetwarzanie wsadowe strumieniowe/partiami w `MOD-01` i `MOD-02` (planowane) | 3.x, 4.x (v0.9) | test wydajnościowy zadania wsadowego |
| NFR-03 | Argon2id, TLS 1.2+, sekrety z ENV, audyt append-only | Moduł auth/RBAC, brak uprawnień UPDATE/DELETE na tabeli audytu (planowane) | 5.1, ADR (v0.9) | przegląd konfiguracji, SAST, testy HTTP 403/405 |
| NFR-04 | Minimalizacja RODO, retencja 5 lat / 30 dni | Polityka retencji bazy danych i automatyczne czyszczenie kwarantanny (planowane) | 5.2 (v0.9) | przegląd schematu DB i test retencji |
| NFR-05 | Dostępność >= 99,5%, RPO <= 15 min, RTO <= 2 h | Kopia pełna + WAL w innej lokalizacji UE, monitoring SLA (planowane) | 5.3, 5.4 (v0.9) | monitoring uptime i test odtworzenia backupu |
| NFR-06 | Zgodność interfejsu webowego z WCAG 2.1 AA | Kontrast >= 4,5:1, obsługa klawiaturą formularza `FR-05`/`FR-06` (planowane) | 3.x (v0.9) | audyt Lighthouse/axe i test manualny |
| NFR-07 | Pokrycie testami >= 70%, błędy RFC 9457 | Testy jednostkowe/integracyjne `MOD-02` i RBAC, globalny handler wyjątków (planowane) | 4.x, 5.x (v0.9) | raport pokrycia CI i testy kontraktowe API |
| NFR-08 | Konteneryzacja Docker Compose, 2 ostatnie wersje przeglądarek | Obrazy Docker + `.env.example`, responsywny UI >= 1280x720 px (planowane) | 3.x, 5.x (v0.9) | test czystego uruchomienia i testy w przeglądarkach |

## 6.3. Kontrola pokrycia

| Miara | Wartość |
|---|---|
| Liczba FR Must / pokrytych | 8 / 0 (uzupełnienie po rozdz. 3 i 4, etap v0.9) |
| Liczba NFR / pokrytych | 8 / 0 (powiązania z architekturą i ADR do uzupełnienia w rozdz. 3-5, etap v0.9) |
| Elementy architektury bez powiązanego wymagania | [lista lub „brak”] |
| Tabele ERD bez powiązanego wymagania | [lista lub „brak”] |
