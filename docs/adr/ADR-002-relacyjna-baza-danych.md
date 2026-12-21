### ADR-002: Relacyjna baza danych PostgreSQL z archiwizacją WAL

| Pole | Wartość |
| :--- | :--- |
| **Status** | przyjęta |
| **Data** | 2026-12-21 |
| **Autor** | Marcin Wójtowicz (`@MarcinDevAcc`) |
| **Recenzent** | brak (realizacja jednoosobowa) |
| **Powiązane wymagania** | FR-03, FR-04, FR-06, FR-07, NFR-01, NFR-02, NFR-03, NFR-04, NFR-05, OGR-01, CEL-02, CEL-03 |

#### Kontekst

Wcześniejsze założenia wstępne projektu zawierały wzmiankę o prototypie w Pythonie z bazą MySQL. Natomiast przyjęte w bramce `v0.5` wymaganie `NFR-05` narzuca odtwarzanie awaryjne na poziomie `RPO <= 15 min` oraz `RTO <= 2 h` realizowane przez „kopię pełną dobową i przyrostową/WAL w drugiej lokalizacji na terenie UE” (`OGR-01`). Dziennik `WAL` (Write-Ahead Logging) jest rozwiązaniem właściwym dla PostgreSQL (odpowiednikiem w MySQL jest `binlog`). Należało rozstrzygnąć tę rozbieżność bez nieuzasadnionej zmiany zaakceptowanego wymagania `NFR-05`.

Dodatkowo model danych wymaga ścisłej spójności transakcyjnej ACID przy równoległej obsłudze wyjątków (`HTTP 409` w `FR-06` / `GWT-15`), wymuszenia charakteru wyłącznie dopisywanego (`append-only`) na tabeli audytu (`FR-07`, `NFR-03`), przechowywania zróżnicowanych migawek ładunków z CRM/ERP w kwarantannie (`FR-03`, automatyczne usuwanie po 30 dniach zgodnie z `NFR-04`) oraz utrzymania czasu odpowiedzi `p95 < 500 ms` dla 100 000 rekordów (`NFR-01`). Na dzień 2026-12-21 `PostgreSQL 18` (wydanie `18.7` z 2026-11-12, wsparcie bezpieczeństwa do 2030-11-14) jest dojrzałą gałęzią produkcyjną, podczas gdy `PostgreSQL 19.0` wydano dopiero 2026-11-19. Dostęp do bazy realizowany jest przez `SQLAlchemy` (gałąź `2.0`/`2.1`, np. `2.0.59` lub `2.1.10`).

#### Rozważane warianty

| Kryterium | Wariant A: PostgreSQL 18 (archiwizacja WAL, `JSONB`, `SQLAlchemy 2.x`) | Wariant B: MySQL 8.x (`binlog`) | Wariant C: SQLite (plik lokalny) |
| :--- | :--- | :--- | :--- |
| Zgodność z `NFR-05` (`WAL`, `RPO <= 15 min`) | Pełna natywna zgodność; ciągła archiwizacja WAL (PITR) do magazynu w UE | Wymaga zmiany treści `NFR-05` z WAL na `binlog` oraz osobnych procedur PITR | Brak natywnej archiwizacji WAL dla kopii w drugiej lokalizacji UE; ryzyko utraty danych |
| Zgodność z `NFR-01`, `FR-06` i `FR-07` | Silne indeksy B-tree/GIN, `JSONB`, `uuidv7()`, `SELECT ... FOR UPDATE`, precyzyjny `GRANT`/`REVOKE` dla `append-only` | Dobra wydajność odczytów, słabsza ergonomia indeksowania `JSON` i brak `uuidv7()` w porównaniu z PG 18 | Blokowanie zapisu całego pliku przy współbieżności 30 użytkowników i równoległym workerze |
| Zgodność z `NFR-04` (retencja) | Łatwe partycjonowanie lub zadanie cykliczne `DELETE` na tabelach kwarantanny i zachowanie audytu przez 5 lat | Wykonalne przez zadania okresowe | Brak rozbudowanej kontroli uprawnień ról na poziomie tabel (utrudnione `append-only`) |
| Koszt / licencja | Open source (PostgreSQL License), szeroka dostępność usług zarządzanych w UE | Open source (GPLv2) lub licencja komercyjna | Open source (domena publiczna), zerowy koszt utrzymania |
| Kompetencje zespołu | Standardowy SQL, wysoka zgodność z `SQLAlchemy` i `Alembic` | Znany ze wstępnego prototypu, niewielki narzut na migrację zapytań do PG | Najprostszy lokalnie, lecz nieodpowiedni dla docelowego systemu wieloużytkownikowego |
| Złożoność utrzymania | Średnia; wymaga konfiguracji archiwizacji WAL (np. `pgBackRest`) oraz monitoringu przestrzeni dyskowej | Średnia; zbliżony wysiłek administracyjny przy konieczności dostosowania `NFR-05` | Niska w dewelopmencie, nieakceptowalne ryzyko operacyjne w środowisku docelowym |

#### Decyzja

Wybieramy **Wariant A: relacyjną bazę danych PostgreSQL 18 (gałąź `18.x`, wydanie `18.7`) z archiwizacją dziennika WAL i dostępem przez `SQLAlchemy 2.x`**.

Wybór usuwa niespójność między wcześniejszymi notatkami o MySQL a wymogiem `WAL` w `NFR-05` bez zmiany zaakceptowanych wymagań `v0.5`. W porównaniu z MySQL i SQLite PostgreSQL 18 oferuje natywne przechowywanie surowych ładunków i błędów walidacji w kolumnach `JSONB` (`FR-03`, `FR-04`), bezpieczne uprawnienia bazy danych blokujące `UPDATE`/`DELETE` na rejestrze audytu (`FR-07`, `NFR-03`), natywną funkcję `uuidv7()` sprzyjającą wydajności indeksów B-tree przy dużych tabelach zdarzeń (`NFR-01`) oraz sprawdzony ekosystem odtwarzania do punktu w czasie (`PITR`). Świadomie nie wybieramy w v1.0 wydanego miesiąc wcześniej `PostgreSQL 19.0`, aby oprzeć projekt na gałęzi o potwierdzonej kompatybilności narzędzi backupowych i sterowników Python; aktualizacja do 19.x pozostaje możliwa po weryfikacji ekosystemu w kolejnych wydaniach.

#### Konsekwencje

* **Pozytywne:**
  * Bezpośrednie spełnienie zapisu o archiwizacji WAL w `NFR-05` (`RPO <= 15 min`, `RTO <= 2 h`, region UE zgodnie z `OGR-01`).
  * Możliwość technicznego wymuszenia trybu `append-only` dla tabeli audytu (`REVOKE UPDATE, DELETE`) niezależnie od kodu aplikacji (`NFR-03`, `CEL-03`).
  * Wspólna baza transakcyjna dla atomowego zapisu decyzji operatora, wpisu audytu (`FR-06`) i wykrywania konfliktów współbieżności (`HTTP 409`) oraz przechowywania sesji (`ADR-003`).
* **Negatywne / koszty:**
  * Konieczność przepisania ewentualnych zapytań lub schematów ze wstępnego prototypu MySQL na dialekt PostgreSQL (w tym migracji przez `Alembic`).
  * Większe zużycie pamięci RAM i bardziej złożona konfiguracja backupu (kopia bazowa + ciągłe przesyłanie segmentów WAL) niż w przypadku pojedynczego pliku SQLite.
* **Ryzyka i działania łagodzące:**
  * *Ryzyko zapełnienia dysku przez niezarchiwizowane segmenty WAL lub stare paczki kwarantanny:* konfiguracja monitoringu zajętości dysku, alertowanie błędów archiwizacji oraz cykliczne usuwanie paczek kwarantanny starszych niż 30 dni (`NFR-04`).
  * *Ryzyko nieskutecznego odtworzenia w razie awarii (niesprawdzony backup):* okresowy test odtwarzania kopii pełnej i WAL do izolowanego środowiska z pomiarem czasu względem progu `RTO <= 2 h` (`NFR-05`).