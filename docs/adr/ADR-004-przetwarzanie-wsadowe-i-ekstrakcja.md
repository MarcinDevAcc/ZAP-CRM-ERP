### ADR-004: Przetwarzanie wsadowe w osobnym procesie roboczym, odczyt HTTP read-only i awaryjny import CSV

| Pole | Wartość |
| :--- | :--- |
| **Status** | przyjęta |
| **Data** | 2026-12-21 |
| **Autor** | Marcin Wójtowicz (`@MarcinDevAcc`) |
| **Recenzent** | brak (realizacja jednoosobowa) |
| **Powiązane wymagania** | MOD-01, MOD-02, MOD-04, MOD-05, PROC-01, FR-01, FR-02, FR-03, FR-04, FR-09, FR-12, GWT-01..GWT-09, NFR-01, NFR-02, NFR-03, NFR-04, NFR-08, OUT-01, OUT-04, ZAL-02 |

#### Kontekst

Proces `PROC-01` wymaga cyklicznego (harmonogram `FR-09`) lub ręcznego (`FR-01`) pobierania danych kontrahentów i dokumentów z systemów CRM i ERP (`ACT-04`) w trybie ściśle tylko do odczytu (`OUT-01`, brak żądań modyfikujących). Konektor musi odróżniać błędy tymczasowe (`timeout` / `HTTP 5xx`, ponawianie z `exponential backoff`, `GWT-02`) od błędów stałych (`HTTP 401`/`403`, natychmiastowe przerwanie i status `ZAKONCZONA_BLEDEM`, `GWT-03`), obsługiwać awaryjny import z pliku CSV w UTF-8 (`FR-02`, `GWT-04`, `GWT-05`) oraz kierować wadliwe paczki do kwarantanny (`FR-03`, `GWT-07`).

Przetwarzanie 10 000 rekordów w partii powinno zakończyć się w czasie do 5 min (`NFR-02`) bez pogarszania czasu odpowiedzi panelu webowego (`p95 < 500 ms`, `NFR-01`). Na dzień 2026-12-21 stabilnym wydaniem biblioteki harmonogramowania jest `APScheduler 3.11.3` (gałąź `4.0` pozostaje w fazie alpha jako `4.0.0a6`, dlatego należy przypiąć `APScheduler<4`), a stabilnym klientem HTTP jest `httpx 0.29.0` (linia `1.0` jest nadal na etapie wydań `dev`).

#### Rozważane warianty

| Kryterium | Wariant A: Osobny proces `worker` + `APScheduler 3.11.x` (`<4`) + `httpx 0.29.x` read-only + fallback CSV | Wariant B: Celery + broker Redis lub RabbitMQ | Wariant C: Webhooki push z CRM/ERP lub `BackgroundTasks` wewnątrz procesu API |
| :--- | :--- | :--- | :--- |
| Zgodność z `NFR-01` i `NFR-02` | Wysoka; ciężka walidacja i przetwarzanie partii odbywają się poza procesem webowym API | Wysoka; łatwe skalowanie wielu workerów, lecz zbędne dla partii 10 000 rekordów | Niska dla `BackgroundTasks` (obciąża proces API i ginie przy restarcie); webhooki trudne do testów wsadowych |
| Zgodność z `OUT-01`, `FR-01` i `FR-02` | Pełna; wrapper `httpx` dopuszcza wyłącznie metodę `GET`, jawne timeouty i przejście na parser CSV UTF-8 | Pełna, lecz wymaga dodatkowej serializacji parametrów zadania i ścieżki pliku przez broker | Webhooki naruszają założenie `ZAL-02` (nie ma gwarancji mechanizmu push po stronie CRM/ERP) |
| Zgodność z `NFR-08` (Docker Compose) | Minimalna; ten sam obraz aplikacji uruchamiany z innym poleceniem startowym (`worker`), brak brokera | Wysoka złożoność; wymaga dodatkowego kontenera Redis/RabbitMQ i monitoringu kolejki | Minimalna dla `BackgroundTasks`, wyższa dla webhooków (publiczny endpoint i weryfikacja podpisów) |
| Koszt / licencja | Open source (MIT / BSD), brak dodatkowych usług infrastrukturalnych | Open source, ale większe zużycie pamięci i nakład utrzymania brokera | Open source, lecz większy koszt ustaleń integracyjnych po stronie systemów źródłowych |
| Złożoność utrzymania | Niska; stan zadań i blokad współbieżności spoczywa w istniejącym PostgreSQL | Wysoka; dodatkowy komponent do backupu, aktualizacji i diagnozowania zablokowanych kolejek | Średnia/wysoka; ryzyko wielokrotnego odpalenia harmonogramu przy kilku procesach serwera webowego |

#### Decyzja

Wybieramy **Wariant A: wydzielony kontener `worker` (zbudowany z tego samego obrazu Docker co aplikacja webowa) wykorzystujący `APScheduler 3.11.x` (przypięcie `APScheduler<4`), klienta `httpx 0.29.x` ograniczonego wyłącznie do żądań `GET` oraz walidowane przetwarzanie partii dla REST API i awaryjnego importu CSV UTF-8**.

Odseparowanie procesu `worker` chroni panel webowy przed degradacją `p95` (`NFR-01`) podczas uruchamiania sesji wsadowych (`NFR-02`). Ręczne wyzwolenie sesji z panelu (`FR-01`) oraz harmonogramu (`FR-09`) zapisuje techniczne zlecenie uruchomienia w tabeli pomocniczej w PostgreSQL (bez wprowadzania dodatkowych biznesowych statusów poza zdefiniowanymi w `PROC-01`: `URUCHOMIONA`, `ZAKONCZONA`, `ZAKONCZONA_Z_WYJATKAMI`, `ZAKONCZONA_BLEDEM`, `KWARANTANNA`), a `worker` podejmuje je z wykorzystaniem cyklicznego odczytu (lub `LISTEN/NOTIFY`) i blokady `pg_try_advisory_lock`. Zastosowanie dedykowanego wrappera `httpx` blokującego metody inne niż `GET` wymusza `OUT-01` w kodzie. Wybór `APScheduler 3.11` eliminuje zależność od niestabilnej wersji alpha `4.0` i od zbędnego brokera Redis/Celery. Proces `worker` obsługuje również okresowe czyszczenie wygasłych sesji (`ADR-003`), usuwanie paczek kwarantanny starszych niż 30 dni (`NFR-04`) oraz opcjonalną wysyłkę powiadomień e-mail lub webhook (`FR-12`, priorytet `Could`).

#### Konsekwencje

* **Pozytywne:**
  * Brak dodatkowego brokera komunikatów w `Docker Compose` (`NFR-08`) przy zachowaniu izolacji obciążenia wsadowego od ruchu użytkowników (`NFR-01`).
  * Deterministyczne rozróżnienie błędów `5xx`/`timeout` i `401`/`403` (`GWT-02`, `GWT-03`) oraz spójny potok walidacji dla API i awaryjnego CSV (`FR-02`, `FR-03`).
  * Spójne miejsce dla zadań utrzymaniowych (`NFR-04` retencja kwarantanny, czyszczenie sesji z `ADR-003`).
* **Negatywne / koszty:**
  * Ręczne uruchomienie sesji z interfejsu nie jest wywoływane natychmiastowo jak w kolejce push; opóźnienie startu wynika z interwału sprawdzania bazy (np. kilka sekund) lub wymaga obsługi `LISTEN/NOTIFY`.
  * `APScheduler 3.11.x` posiada inne API niż planowane wydanie `4.0` (np. `add_job()` zamiast `add_schedule()`), więc przyszły awans do stabilnego `4.x` będzie wymagał refaktoryzacji konfiguracji harmonogramu.
  * Przy wzroście wolumenu powyżej skali v1.0 (dziesiątki równoległych konektorów lub miliony rekordów) pojedynczy `worker` bez brokera stanie się wąskim gardłem.
* **Ryzyka i działania łagodzące:**
  * *Ryzyko nakładających się uruchomień sesji dla tego samego źródła lub duplikatów:* zastosowanie blokady `pg_try_advisory_lock` w PostgreSQL oraz ustawienie `max_instances=1` w harmonogramie.
  * *Ryzyko błędów strefy czasowej przy zmianie czasu letniego/zimowego w `APScheduler 3.11`:* uruchamianie harmonogramu i zapisywanie wszystkich znaczników czasu wyłącznie w strefie `UTC` (zgodnie z `GWT-16`).
  * *Ryzyko cichej awarii procesu `worker` (zadanie nie wystartuje):* zapisywanie znacznika aktywności (*heartbeat*) i czasu ostatniego poprawnego przebiegu w bazie, widocznego w panelu sesji (`FR-11`) oraz alertowanego przez monitoring (`FR-12`).