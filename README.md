# ZAP-CRM-ERP: System Uzgadniania Danych i Rozliczeń CRM i ERP

> Dokumentacja projektowa realizowana w ramach przedmiotu **Zaawansowany projekt zespołowy cz. 1** (semestr zimowy 2026/2027, grupa 2, prowadzący: mgr Wojciech Moniuszko).

## Opis projektu

System webowy automatyzujący pobieranie, walidację oraz uzgadnianie rekordów kontrahentów i dokumentów rozliczeniowych pomiędzy systemem CRM a systemem ERP. Rozwiązanie obejmuje kolejkę wyjątków, panel ręcznej akceptacji rozbieżności przez operatora oraz rejestr audytu zmian.

W wersji v1.0 integracja z systemami źródłowymi CRM i ERP działa wyłącznie w trybie odczytu (*read-only*, `OUT-01`). W semestrze zimowym (cz. 1 przedmiotu) powstaje wyłącznie kompletna dokumentacja projektowa w Markdown i diagramy Mermaid, bez implementacji kodu aplikacji (`OGR-02`).

## Status dokumentacji

| Wersja | Status | Zakres | Data / plan |
| :---: | :--- | :--- | :--- |
| `v0.5` | Opublikowany tag (`dbc18ab`, PR `#1`, `#3`, `#5`, `#7`, `#9`, `#11`, `#12`) | Rozdz. 1-2 (`ACT-01..ACT-04`, `PROC-01..PROC-02`, `FR-01..FR-14`, `GWT-01..GWT-19`, `NFR-01..NFR-08`) oraz wstępna macierz śledzenia (`6.1-6.3`) | `2026-12-18` |
| `v0.9` | Kandydat do odbioru (bez tagu `v0.9`) | Rozdz. 3-6 (`PR #18`, `#21`, `#25`, w tym naprawa sekcji 2.1), `ADR-001..ADR-004` (`PR #16`), korekty spójności po `v0.5` (`PR #14`, `#19`, `#23`), porządki szablonów i `CHANGELOG.md` (`PR #26`), aktualizacja `README.md` (`PR #27`) oraz korekta `00_zwarty_dokument.md` (`PR #28`) | plan: `2027-01-28` |
| `v1.0` | Planowane wydanie odbiorowe | Korekty końcowe, eksport PDF oraz załączniki odbiorowe (`prezentacja.pdf`, `protokol_odbioru.md`, opcjonalnie podpisany `protokol_odbioru.pdf`) | do ustalenia |

## Zespół

| Nr | Imię i nazwisko | Login GitHub | Rola w projekcie | Zakres odpowiedzialności |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Marcin Wójtowicz | [`@MarcinDevAcc`](https://github.com/MarcinDevAcc) | Realizacja indywidualna (PM / BA / Architekt / Dane / QA) | Rozdziały 1-6 dokumentacji projektowej oraz ADR (zakres dostosowany indywidualnie) |

Projekt jest realizowany jednoosobowo, dlatego PR-y nie posiadają osobnego recenzenta (autokontrola za pomocą list kontrolnych i przeglądów spójności).

## Struktura repozytorium i dokumentacji

- [`docs/00_zwarty_dokument.md`](docs/00_zwarty_dokument.md): plik główny scalający rozdziały 1-6 oraz ADR dyrektywami `@import` pod eksport PDF
- [`docs/01_karta_projektu.md`](docs/01_karta_projektu.md): karta projektu, cele (`CEL-`), zakres (`MOD-`, `OUT-`), założenia (`ZAL-`), ograniczenia (`OGR-`), ryzyka i RACI
- [`docs/02_wymagania.md`](docs/02_wymagania.md): aktorzy (`ACT-`), procesy (`PROC-01`, `PROC-02` w Mermaid), wymagania funkcjonalne (`FR-`, `GWT-`) i niefunkcjonalne (`NFR-`)
- [`docs/03_architektura.md`](docs/03_architektura.md): diagramy C4 (Mermaid), stos technologiczny i odwołania do ADR
- [`docs/04_dane_i_logika.md`](docs/04_dane_i_logika.md): model ERD (Mermaid), słownik danych, diagramy sekwencji (`SEQ-01`, `SEQ-02` w Mermaid) i specyfikacja API (`API-01..API-15`)
- [`docs/05_bezpieczenstwo_eksploatacja.md`](docs/05_bezpieczenstwo_eksploatacja.md): uwierzytelnianie, RBAC, RODO, infrastruktura oraz parametry RTO/RPO
- [`docs/06_macierz_sledzenia.md`](docs/06_macierz_sledzenia.md): macierz śledzenia wymagań
- [`docs/adr/`](docs/adr/README.md): rejestr decyzji architektonicznych (`ADR-001..ADR-004`) oraz szablon `ADR-000-szablon.md`
- [`docs/diagramy/`](docs/diagramy/README.md): katalog rezerwowy na osobne źródła diagramów spoza Mermaid (wszystkie obecne diagramy znajdują się bezpośrednio w plikach `docs/02_wymagania.md`, `docs/03_architektura.md` i `docs/04_dane_i_logika.md`)
- [`docs/img/`](docs/img/): katalog docelowy dla eksportów graficznych diagramów (obecnie zawiera wyłącznie `.gitkeep`)
- [`docs/zalaczniki/`](docs/zalaczniki/README.md): dokumenty uzupełniające; na etapie `v0.9` brak makiet PNG, a planowane na `v1.0` załączniki odbiorowe to `prezentacja.pdf` i `protokol_odbioru.md` (opcjonalnie podpisany `protokol_odbioru.pdf`)
- [`CHANGELOG.md`](CHANGELOG.md): historia wersji i zmian w repozytorium
- [`CONTRIBUTING.md`](CONTRIBUTING.md): zasady współpracy w repozytorium

## Przeglądanie i eksport dokumentacji

- Diagramy `PROC-01`, `PROC-02`, C4 Context/Container, ERD oraz `SEQ-01`, `SEQ-02` zapisano w składni Mermaid i renderują się natywnie na GitHubie w plikach `docs/02_wymagania.md`, `docs/03_architektura.md` oraz `docs/04_dane_i_logika.md`.
- Plik `docs/00_zwarty_dokument.md` scala rozdziały 1-6 oraz `ADR-001..ADR-004` za pomocą 10 dyrektyw `@import` (z wbudowaną tabelą rejestru ADR; np. rozszerzenie *Markdown Preview Enhanced* w VS Code pod eksport PDF).
- Zgłoszenia i PR-y korzystają z szablonów w katalogu `.github/`.