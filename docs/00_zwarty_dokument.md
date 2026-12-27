# PROJEKT SYSTEMU INFORMATYCZNEGO: ZAP-CRM-ERP (System Uzgadniania Danych i Rozliczeń CRM i ERP)

**Dokumentacja Projektowa Techniczna** | Wersja: 0.9 (wersja robocza) | Data: 2026-12-27

**Zespół Wykonawczy:** realizacja jednoosobowa: Marcin Wójtowicz (`@MarcinDevAcc`) | **Grupa:** grupa 2 | **Repozytorium:** https://github.com/MarcinDevAcc/ZAP-CRM-ERP

**Zamawiający:** Dział Finansów i Rozliczeń oraz Dział IT średniego przedsiębiorstwa B2B (w roli Zamawiającego: prowadzący zajęcia)
**Przedmiot:** Zaawansowany projekt zespołowy cz. 1

| Rola | Imię i nazwisko |
|---|---|
| Project Manager | Marcin Wójtowicz (`@MarcinDevAcc`) |
| Analityk Biznesowy | Marcin Wójtowicz (`@MarcinDevAcc`) |
| Architekt Systemu | Marcin Wójtowicz (`@MarcinDevAcc`) |
| Projektant Danych i Bezpieczeństwa | Marcin Wójtowicz (`@MarcinDevAcc`) |
| QA / Tech Writer | Marcin Wójtowicz (`@MarcinDevAcc`) |

## Historia zmian

| Wersja | Data | Autor(zy) | Zakres zmian | Recenzent / status |
|---|---|---|---|---|
| 0.5 | 2026-12-18 | Marcin Wójtowicz | Rozdz. 1-2 kompletne (`ACT-01..ACT-04`, `PROC-01..PROC-02`, `FR-01..FR-14`, `GWT-01..GWT-19`, `NFR-01..NFR-08`), wstępna macierz śledzenia (6.1-6.3) | brak recenzenta (tag `v0.5`, `dbc18ab`, PR #1, #3, #5, #7, #9, #11, #12) |
| 0.9 | w przygotowaniu (plan: 2027-01-28) | Marcin Wójtowicz | Decyzje `ADR-001..ADR-004` (PR #16), rozdz. 3 (PR #18), rozdz. 4 (PR #21), rozdz. 5, domknięcie rozdz. 6 i naprawa sekcji 2.1 (PR #25), korekty spójności po `v0.5` (PR #14, #19, #23), porządki dokumentacyjne (PR #26), aktualizacja `README.md` (PR #27), korekta metadanych i historii zmian (PR #28) | brak recenzenta; kandydat do odbioru (bez tagu `v0.9`) |
| 1.0 | do ustalenia | Marcin Wójtowicz | Planowane wydanie odbiorowe po weryfikacji końcowej, ewentualnych poprawkach oraz dołączeniu `prezentacja.pdf` i `protokol_odbioru.md` (opcjonalnie podpisany `protokol_odbioru.pdf`) | Planowane (bez tagu `v1.0`) |

## Spis treści

1. Karta Projektu i Uzasadnienie Biznesowe
2. Specyfikacja Wymagań Systemowych
3. Architektura Systemu i Decyzje Technologiczne
4. Szczegółowy Projekt Danych i Logiki
5. Bezpieczeństwo, Infrastruktura i Eksploatacja
6. Macierz Śledzenia Wymagań (Traceability Matrix)

Załączniki: Załącznik A: Rejestr decyzji architektonicznych (ADR) · Katalog repozytorium: Załączniki i makiety (opcjonalnie, brak PNG w v0.9) · Załącznik B: Recenzje i odbiór

<div style="page-break-after: always;"></div>

@import "01_karta_projektu.md"

<div style="page-break-after: always;"></div>

@import "02_wymagania.md"

<div style="page-break-after: always;"></div>

@import "03_architektura.md"

<div style="page-break-after: always;"></div>

@import "04_dane_i_logika.md"

<div style="page-break-after: always;"></div>

@import "05_bezpieczenstwo_eksploatacja.md"

<div style="page-break-after: always;"></div>

@import "06_macierz_sledzenia.md"

<div style="page-break-after: always;"></div>

## Załącznik A. Rejestr decyzji architektonicznych

ADR (*Architecture Decision Record*) to krótki zapis jednej istotnej decyzji projektowej: kontekstu, rozważanych wariantów, wyboru i konsekwencji. Minimum w projekcie to **3 ADR**.

| ID | Tytuł | Status | Data | Powiązane wymagania |
| :--- | :--- | :---: | :---: | :--- |
| `ADR-001` | Styl architektury monolitu modularnego i stos aplikacji webowej | przyjęta | 2026-12-21 | MOD-01..MOD-05, FR-01..FR-12, NFR-01, NFR-02, NFR-03, NFR-06, NFR-07, NFR-08, OUT-02, OGR-01, OGR-02, ZAL-01 |
| `ADR-002` | Relacyjna baza danych PostgreSQL z archiwizacją WAL | przyjęta | 2026-12-21 | FR-03, FR-04, FR-06, FR-07, NFR-01, NFR-02, NFR-03, NFR-04, NFR-05, OGR-01, CEL-02, CEL-03 |
| `ADR-003` | Uwierzytelnianie sesyjne w bazie danych, Argon2id i model RBAC | przyjęta | 2026-12-21 | ACT-01..ACT-04, FR-06, FR-07, FR-10, GWT-14, GWT-17..GWT-19, NFR-03, NFR-04, NFR-07, OGR-01, ZAL-02 |
| `ADR-004` | Przetwarzanie wsadowe w osobnym procesie roboczym, odczyt HTTP read-only i awaryjny import CSV | przyjęta | 2026-12-21 | MOD-01, MOD-02, MOD-04, MOD-05, PROC-01, FR-01..FR-04, FR-09, FR-12, GWT-01..GWT-09, NFR-01..NFR-04, NFR-08, OUT-01, OUT-04, ZAL-02 |

@import "adr/ADR-001-styl-architektury-i-stos.md"
@import "adr/ADR-002-relacyjna-baza-danych.md"
@import "adr/ADR-003-uwierzytelnianie-i-rbac.md"
@import "adr/ADR-004-przetwarzanie-wsadowe-i-ekstrakcja.md"

<div style="page-break-after: always;"></div>

## Załącznik B. Recenzje i odbiór

Rejestr uwag z recenzji krzyżowej i od Zamawiającego: Issues z etykietami `recenzja`, `uwaga-prowadzacego` i `uwaga-odbioru` w repozytorium. Protokół zdawczo-odbiorczy: `zalaczniki/protokol_odbioru.md` (opcjonalnie podpisany `zalaczniki/protokol_odbioru.pdf`; planowane do dołączenia i akceptacji na sesji odbiorczej przed wydaniem `v1.0`).