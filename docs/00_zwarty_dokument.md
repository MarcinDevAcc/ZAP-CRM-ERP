# PROJEKT SYSTEMU INFORMATYCZNEGO: ZAP-CRM-ERP (System Uzgadniania Danych i Rozliczeń CRM i ERP)

**Dokumentacja Projektowa Techniczna** | Wersja: 0.9 (wersja robocza) | Data: 2026-12-22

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
| 0.9 | w przygotowaniu (plan: 2027-01-28) | Marcin Wójtowicz | Decyzje `ADR-001..ADR-004` (PR #16), rozdz. 3 (PR #18), rozdz. 4 (PR #21), rozdz. 5, domknięcie rozdz. 6 i naprawa sekcji 2.1 (PR #25), korekty spójności po `v0.5` (PR #14, #19, #23), porządki dokumentacyjne (PR #26), aktualizacja `README.md` (PR #27) | brak recenzenta; kandydat do odbioru (bez tagu `v0.9`) |
| 1.0 | do ustalenia | Marcin Wójtowicz | Planowane wydanie odbiorowe po weryfikacji końcowej, ewentualnych poprawkach oraz dołączeniu `prezentacja.pdf` i `protokol_odbioru.md` | Planowane (bez tagu `v1.0`) |

## Spis treści

1. [Karta Projektu i Uzasadnienie Biznesowe](01_karta_projektu.md)
2. [Specyfikacja Wymagań Systemowych](02_wymagania.md)
3. [Architektura Systemu i Decyzje Technologiczne](03_architektura.md)
4. [Szczegółowy Projekt Danych i Logiki](04_dane_i_logika.md)
5. [Bezpieczeństwo, Infrastruktura i Eksploatacja](05_bezpieczenstwo_eksploatacja.md)
6. [Matryca Śledzenia Wymagań (Traceability Matrix)](06_macierz_sledzenia.md)

Załączniki: Załącznik A: [Rejestr decyzji architektonicznych (ADR)](adr/README.md) · Katalog repozytorium: [Załączniki i makiety (opcjonalnie, brak PNG w v0.9)](zalaczniki/README.md) · Załącznik B: Recenzje i odbiór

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

@import "adr/README.md"

@import "adr/ADR-001-styl-architektury-i-stos.md"
@import "adr/ADR-002-relacyjna-baza-danych.md"
@import "adr/ADR-003-uwierzytelnianie-i-rbac.md"
@import "adr/ADR-004-przetwarzanie-wsadowe-i-ekstrakcja.md"

<div style="page-break-after: always;"></div>

## Załącznik B. Recenzje i odbiór

Rejestr uwag z recenzji krzyżowej i od Zamawiającego: Issues z etykietami `recenzja`, `uwaga-prowadzacego` i `uwaga-odbioru` w repozytorium. Protokół zdawczo-odbiorczy: `zalaczniki/protokol_odbioru.md` (planowane do dołączenia i akceptacji na sesji odbiorczej przed wydaniem `v1.0`).