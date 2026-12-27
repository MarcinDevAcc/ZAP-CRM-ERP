# Historia wersji

Format: każda wersja odpowiada tagowi Git i GitHub Release. Najnowsza na górze.

## [1.0] - do ustalenia (planowane)

### Planowane
- Poprawki po komisji próbnej i końcowej weryfikacji spójności.
- Finalny plik PDF Zwartego Dokumentu jako załącznik GitHub Release `v1.0`.
- Załączniki odbiorowe w `docs/zalaczniki/`: `prezentacja.pdf` i `protokol_odbioru.md` (opcjonalnie podpisany `protokol_odbioru.pdf`).

## [0.9] - w przygotowaniu (plan: 2027-01-28)

### Dodano
- `docs/adr/ADR-001-styl-architektury-i-stos.md` .. `ADR-004-przetwarzanie-wsadowe-i-ekstrakcja.md` oraz rejestr `docs/adr/README.md` z datą `2026-12-21` (PR #16, Closes #15).
- `docs/03_architektura.md`: architektura C4 (Context, Container) i stos technologiczny (2026-12-21, PR #18, Closes #17).
- `docs/04_dane_i_logika.md`: model ERD (10 tabel PostgreSQL 18, w tym `IMPORT_CSV_STAGING`), diagramy sekwencji `SEQ-01` i `SEQ-02` oraz specyfikacja REST API z obsługą błędów RFC 9457 (2026-12-21, PR #21, Closes #20).
- `docs/05_bezpieczenstwo_eksploatacja.md`: uwierzytelnianie sesyjne (`Argon2id`, CSRF, `ADR-003`), macierz RBAC dla `API-01..API-15`, analiza RODO, środowiska w UE (`OGR-01`), polityka kopii zapasowych oraz scenariusze awaryjne `DR-01..DR-03` (`NFR-05`) (2026-12-22, PR #25, Closes #24).

### Zmieniono
- `docs/02_wymagania.md`: aktualizacja powiązanych wymagań `FR` w metadanych `PROC-01` i `PROC-02` w sekcji 2.2 (2026-12-18, PR #14, Closes #13).
- `docs/06_macierz_sledzenia.md`: powiązania wymagań `FR-01..FR-14` i `NFR-01..NFR-08` z architekturą, tabelami ERD, diagramami sekwencji, `API-01..API-15` oraz sekcjami `5.1..5.4`; kontrola pokrycia zaktualizowana do `8 / 8` dla `FR Must` i `8 / 8` dla `NFR` (PR #21, #23, #25).
- `docs/00_zwarty_dokument.md`, `docs/diagramy/README.md`, `docs/zalaczniki/README.md`, `CHANGELOG.md`: usunięcie pozostałości szablonu i wyrównanie metadanych pod bramkę `v0.9` (2026-12-22, PR #26).
- `README.md`: aktualizacja opisu projektu, tabeli statusów, informacji o zespole, linków do struktury repozytorium i sekcji eksportu pod etap `v0.9` (2026-12-23, PR #27).

### Poprawiono
- `docs/01_karta_projektu.md` i `docs/03_architektura.md`: korekta odwołań z `rozdz. 5.3` na `rozdz. 5.4`, uzupełnienie opisu pod diagramem C4 Context i usunięcie nieaktualnego odsyłacza `(Issue #2)` przy `ZAL-02` (2026-12-21, PR #19).
- `docs/02_wymagania.md`, `docs/04_dane_i_logika.md`, `docs/06_macierz_sledzenia.md`: ujednolicenie macierzy RBAC, kontraktów API (`API-01..API-15`) i retencji CSV (2026-12-22, PR #23, Closes #22).
- `docs/02_wymagania.md`: przywrócenie tabeli aktorów `ACT-01..ACT-04` w sekcji 2.1 i usunięcie zdublowanej 6-wierszowej macierzy uprawnień (2026-12-22, PR #25, Closes #24).
- `docs/00_zwarty_dokument.md`: korekta metadanych (`grupa 2`), przypisań PR w tabeli `Historia zmian` i opisów załączników (2026-12-23, PR #28).

## [0.5] - 2026-12-18

### Dodano
- `docs/02_wymagania.md`: wymagania funkcjonalne `FR-01..FR-14` w formacie User Stories z priorytetami MoSCoW oraz kryteria akceptacji Given/When/Then (`GWT-01..GWT-19`) dla wszystkich wymagań `Must` (rozdz. `2.3`, PR #9, Closes #8).
- `docs/02_wymagania.md`: 8 mierzalnych wymagań niefunkcjonalnych `NFR-01..NFR-08` z 6 charakterystyk normy ISO/IEC 25010:2023 (rozdz. `2.4`, PR #11, Closes #10).
- `docs/06_macierz_sledzenia.md`: zaktualizowano sekcje `6.1`, `6.2` oraz `6.3` macierzy śledzenia wymagań (PR #9, PR #11).
