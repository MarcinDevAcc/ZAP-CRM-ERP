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
| NFR-01 | [czas odpowiedzi < 500 ms] | [indeksy na TERMIN(poczatek), cache listy terminów] | 4.1, ADR-00x | test obciążeniowy |
| NFR-02 | [ ] | [ ] | 5.1 | |
| … | | | | |

## 6.3. Kontrola pokrycia

| Miara | Wartość |
|---|---|
| Liczba FR Must / pokrytych | 8 / 0 (uzupełnienie po rozdz. 3 i 4, etap v0.9) |
| Liczba NFR / pokrytych | [ ] / [ ] |
| Elementy architektury bez powiązanego wymagania | [lista lub „brak”] |
| Tabele ERD bez powiązanego wymagania | [lista lub „brak”] |
