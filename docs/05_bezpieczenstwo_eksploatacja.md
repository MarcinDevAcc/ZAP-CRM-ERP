# 5. Bezpieczeństwo, Infrastruktura i Eksploatacja

## 5.1. Model uwierzytelniania i autoryzacji

**Uwierzytelnianie:** użytkownicy wewnętrzni (`ACT-01`, `ACT-02`, `ACT-03`) logują się adresem e-mail i hasłem przez `POST /api/v1/auth/logowanie` (`API-01`), zgodnie z `ADR-003`. Hasła przechowywane są w kolumnie `UZYTKOWNIK.haslo_hash` wyłącznie jako skróty `Argon2id` obliczane pakietem `pwdlib[argon2]` (`NFR-03`). W wersji `v1.0` system nie obejmuje integracji SSO (OpenID Connect / LDAP) ani MFA; warstwa zależności `Depends` w FastAPI umożliwia ich dodanie w kolejnych wydaniach bez zmian w logice domenowej. Aktor systemowy `ACT-04` nie loguje się do panelu webowego i nie posiada rekordu w tabeli `UZYTKOWNIK`.

**Mechanizm sesji i ochrony żądań:** po poprawnym uwierzytelnieniu aplikacja tworzy serwerową sesję w tabeli `SESJA_UZYTKOWNIKA` (PostgreSQL 18, `ADR-003`). Do przeglądarki przekazywany jest kryptograficznie losowy identyfikator sesji w ciasteczku z flagami `HttpOnly`, `Secure` oraz `SameSite=Lax`. W bazie przechowywane są wyłącznie skróty SHA-256 (`token_hash` i `csrf_token_hash`), nigdy wartości jawne. Identyfikator sesji ulega rotacji przy każdym logowaniu (ochrona przed *session fixation*). Żądania modyfikujące stan (`POST`, `PATCH`) wymagają poprawnego nagłówka `X-CSRF-Token`. Czas bezczynności sesji wynosi 30 min (`wygasa_w`), a cykliczne zadanie procesu `worker` usuwa rekordy z `wygasa_w < now()`. Wylogowanie (`API-02`), zmiana roli albo dezaktywacja konta (`API-15`, `aktywny = false`) natychmiast unieważniają aktywne sesje danego użytkownika w `SESJA_UZYTKOWNIKA`.

**Polityka haseł, kont i sekretów integracyjnych:** minimalna długość hasła wynosi 12 znaków; podczas tworzenia konta lub zmiany hasła zalecana jest weryfikacja względem lokalnej listy haseł skompromitowanych (bez wymogu wywołania zewnętrznych usług sieciowych w `v1.0`). Ochrona przed atakami siłowymi (*brute force*) zakłada opóźnienie oraz czasową blokadę logowania na 15 min po 5 kolejnych nieudanych próbach z zapisem zdarzenia w `LOG_AUDYTU` (`uzytkownik_id = NULL` dla prób bez sesji). Sekrety i tokeny API systemów `ACT-04` (`ZAL-02`), hasło początkowego konta `ACT-03` oraz klucze dostępu do kopii zapasowych przekazywane są wyłącznie przez zmienne środowiskowe (`NFR-03`); repozytorium nie zawiera żadnych haseł, tokenów ani plików `.env`. W tabeli `LOG_AUDYTU` oraz logach aplikacyjnych obowiązuje bezwzględny zakaz zapisywania haseł, tokenów sesji, tokenów CSRF i sekretów `ACT-04`.

*Uwaga projektowa (cz. 2):* obecny słownik encji `UZYTKOWNIK` (rozdz. 4.1) nie zawiera pól `nieudane_proby` ani `zablokowane_do`. Aby blokada po 5 próbach przetrwała restart kontenera `app` i była spójna między procesami, w implementacji (migracja Alembic w cz. 2) należy dodać te kolumny do `UZYTKOWNIK` albo osobną tabelę prób logowania.

### Macierz uprawnień (RBAC)

Legenda: `✔` pełny dostęp do operacji, `własne` dostęp ograniczony wyłącznie do rekordów powiązanych z własnym `uzytkownik_id`, `publiczny` endpoint dostępny bez sesji w celu jej utworzenia, `✖` brak dostępu (zwraca `HTTP 403` lub `401` bez sesji w formacie RFC 9457).

| Endpoint | Metoda i ścieżka | FR | ACT-01 Specjalista ds. Rozliczeń | ACT-02 Audytor / Kontroler Finansowy | ACT-03 Administrator Integracji | ACT-04 System CRM / ERP (API) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| API-01 | `POST /api/v1/auth/logowanie` | FR-10 | publiczny | publiczny | publiczny | ✖ |
| API-02 | `POST /api/v1/auth/wylogowanie` | FR-10 | ✔ | ✔ | ✔ | ✖ |
| API-03 | `POST /api/v1/synchronizacje` | FR-01 | ✖ | ✖ | ✔ | ✖ |
| API-04 | `POST /api/v1/synchronizacje/csv` | FR-02 | ✖ | ✖ | ✔ | ✖ |
| API-05 | `GET /api/v1/synchronizacje` | FR-11 | ✔ | ✔ | ✔ | ✖ |
| API-06 | `GET /api/v1/kwarantanna` | FR-03 | ✖ | ✖ | ✔ | ✖ |
| API-07 | `GET /api/v1/wyjatki` (filtry, paginacja) | FR-05 | ✔ | ✔ | ✖ | ✖ |
| API-08 | `GET /api/v1/wyjatki/{id}` | FR-05 | ✔ | ✔ | ✖ | ✖ |
| API-09 | `PATCH /api/v1/wyjatki/{id}` | FR-06, FR-07 | ✔ | ✖ | ✖ | ✖ |
| API-10 | `GET /api/v1/audyt` (filtry `od`, `do`, `uzytkownik_id`) | FR-07 | własne | ✔ | ✔ | ✖ |
| API-11 | `GET /api/v1/audyt/eksport` (`csv\|json`) | FR-08 | ✖ | ✔ | ✖ | ✖ |
| API-12 | `PATCH /api/v1/konektory/{id}` | FR-09 | ✖ | ✖ | ✔ | ✖ |
| API-13 | `POST /api/v1/uzytkownicy` | FR-10 | ✖ | ✖ | ✔ | ✖ |
| API-14 | `GET /api/v1/uzytkownicy` | FR-10 | ✖ | ✖ | ✔ | ✖ |
| API-15 | `PATCH /api/v1/uzytkownicy/{id}` | FR-10 | ✖ | ✖ | ✔ | ✖ |

**Uwagi egzekwowania RBAC:**
- `ACT-04` nie otrzymuje uprawnień do endpointów `API-01..API-15`; proces `worker` odpytuje `ACT-04` jednostronnie metodą `HTTP GET` przez HTTPS (`OUT-01`, `ADR-004`) z tokenem API przekazywanym wyłącznie w zmiennych środowiskowych (`NFR-03`, `ZAL-02`).
- Dla `API-10` podanie przez `ACT-01` parametru `uzytkownik_id` różnego od własnego identyfikatora skutkuje `HTTP 403 Forbidden` (RFC 9457) i zapisem próby w `LOG_AUDYTU`. Metody mutujące (`POST`, `PUT`, `PATCH`, `DELETE`) na `/api/v1/audyt` zwracają `HTTP 405 Method Not Allowed` i rejestrują próbę w `LOG_AUDYTU`; zasób `/api/v1/audyt/{id}` nie jest udostępniany (`HTTP 404 Not Found`).
- Każda próba dostępu poza macierzą (`HTTP 403`) jest rejestrowana w `LOG_AUDYTU` bez zapisywania wrażliwego ładunku żądania.

## 5.2. Ochrona danych osobowych i zgodność z regulacjami (RODO)

System `ZAP-CRM-ERP` nie wystawia faktur ani nie przetwarza płatności; obejmuje wyłącznie konta personelu wewnętrznego oraz minimalny zakres danych kontrahentów B2B pobieranych jednokierunkowo z CRM i ERP (`NFR-04`, `OUT-01`). Wszystkie dane w dokumentacji i przyszłym środowisku testowym są fikcyjne lub zanonimizowane (`ZAL-01`).

| Kategoria danych i encje ERD | Przykłady pól | Cel przetwarzania | Podstawa prawna (art. 6 RODO) | Okres przechowywania | Kto ma dostęp |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Konta użytkowników (`UZYTKOWNIK`, `ROLA`) | `email`, `haslo_hash` (`Argon2id`), `rola_id`, `aktywny`, `utworzono_w` | uwierzytelnianie, autoryzacja RBAC i rozliczalność decyzji | art. 6 ust. 1 lit. f (uzasadniony interes: bezpieczeństwo systemu i rozliczalność; zależnie od relacji pracowniczej do potwierdzenia z IOD) | czas aktywności konta; po zakończeniu dostępu dezaktywacja (`aktywny = false`) i zachowanie klucza `id` dla integralności audytu, anonimizacja `email` po upływie 5 lat od ostatniego powiązanego zdarzenia | `ACT-03` (zarządzanie kontami); użytkownik w zakresie własnego kontekstu sesji |
| Sesje użytkowników (`SESJA_UZYTKOWNIKA`) | `token_hash`, `csrf_token_hash`, `uzytkownik_id`, `wygasa_w`, `utworzono_w` | utrzymanie sesji HTTP i ochrona CSRF | art. 6 ust. 1 lit. f (bezpieczeństwo aplikacji) | do wylogowania, zmiany roli/dezaktywacji konta lub upływu 30 min bezczynności; usuwane automatycznie przez `worker` | wyłącznie `app` i zadanie czyszczące `worker` (brak ekspozycji w API) |
| Dane kontaktowe B2B kontrahentów (`REKORD_ZRODLOWY`, `WYJATEK_ROZBIEZNOSCI`) | minimalny zestaw w `dane_paczki`, `wartosc_crm`, `wartosc_erp` (np. NIP, nazwa firmy, służbowy kontakt B2B jeśli występuje w źródle), `komentarz_decyzji` | wykrywanie duplikatów i ręczne uzgadnianie rozbieżności (`FR-04`, `FR-05`, `FR-06`) | art. 6 ust. 1 lit. f (uzasadniony interes: spójność ewidencji B2B i kontrola finansowa; `NFR-04`) | okres roboczy nie jest narzucony przez `NFR-04` (do potwierdzenia z Zamawiającym / IOD w cz. 2; założenie robocze: 2 lata od rozstrzygnięcia wyjątku lub zamknięcia sesji, następnie anonimizacja pól kontaktowych) | `ACT-01` (odczyt i rozstrzyganie), `ACT-02` (odczyt i raportowanie); brak dostępu dla `ACT-03` |
| Paczki kwarantanny i staging CSV (`KWARANTANNA_PACZKI`, `IMPORT_CSV_STAGING`) | `powod`, `dane_surowe`, `nazwa_pliku`, `zawartosc_utf8`, `suma_sha256`, `retencja_do` | diagnostyka błędów schematu (`FR-03`) i przekazanie awaryjnego pliku CSV z `app` do `worker` (`FR-02`) | art. 6 ust. 1 lit. f (ciągłość i poprawność integracji) | 30 dni od utworzenia (`retencja_do = utworzono_w + 30 dni`), automatyczne usuwanie przez `worker` (`NFR-04`) | `ACT-03` (wyłącznie `KWARANTANNA_PACZKI` przez `API-06`); `IMPORT_CSV_STAGING` wyłącznie technicznie przez `app` i `worker` |
| Logi audytowe (`LOG_AUDYTU`) | `uzytkownik_id` (nullable), `zlecenie_id`, `wyjatek_id`, `zdarzenie`, `szczegoly` (ew. adres IP bez sekretów), `utworzono_w` | rozliczalność decyzji, wykrywanie prób `HTTP 403`/`405` i kontrola finansowa (`FR-07`, `CEL-03`) | art. 6 ust. 1 lit. f (bezpieczeństwo i rozliczalność) oraz art. 6 ust. 1 lit. c (w zakresie wynikającym z obowiązków dowodowych i kontrolnych podmiotu) | minimum 5 lat (`NFR-04`); usuwanie lub archiwizacja starszych wpisów wyłącznie przez rolę DBA na poziomie partycji rocznych po `utworzono_w` | `ACT-01` (własne wpisy), `ACT-02` (odczyt i eksport `API-11`), `ACT-03` (odczyt) |

**Realizacja praw osób, których dane dotyczą (art. 15-22 RODO):**
- *Dostęp i przenoszenie (art. 15, art. 20):* obsługa wniosków kierowanych do administratora danych / IOD; dane audytowe i wybrane zestawienia można wyeksportować w formacie CSV lub JSON (`API-11`, `ACT-02`), a dane z `UZYTKOWNIK` lub `REKORD_ZRODLOWY` przekazać na podstawie kontrolowanego zapytania DBA.
- *Sprostowanie (art. 16):* dla danych kontrahentów B2B poprawka odbywa się w systemach źródłowych CRM/ERP (brak zapisu zwrotnego, `OUT-01`) i zostaje pobrana w kolejnej sesji synchronizacji; dla kont wewnętrznych `UZYTKOWNIK` aktualizację wykonuje `ACT-03`.
- *Usunięcie, ograniczenie i sprzeciw (art. 17, art. 18, art. 21):* rekordy `KWARANTANNA_PACZKI` i `IMPORT_CSV_STAGING` są usuwane automatycznie po 30 dniach (`NFR-04`); konta `UZYTKOWNIK` podlegają dezaktywacji i późniejszej anonimizacji `email` bez naruszania referencji audytowych; dane osobowe B2B w rekordach archiwalnych można zanonimizować z zachowaniem kwot i kluczy technicznych; wpisy `LOG_AUDYTU` w okresie 5 lat pozostają niezmienne na podstawie prawnej obrony roszczeń i rozliczalności (art. 17 ust. 3 lit. b/e RODO).

**Środki techniczne i organizacyjne (art. 32 RODO):** szyfrowanie transmisji `TLS 1.2+` (panel webowy na `caddy`, odczyt `ACT-04`, wysyłka kopii `S3 API`), szyfrowanie kopii zapasowych w spoczynku (AES-256 po stronie narzędzia backupowego oraz szyfrowanie wolumenu VPS w regionie UE zgodnie z `OGR-01`), skróty `Argon2id` dla haseł i `SHA-256` dla tokenów sesji/CSRF, minimalizacja atrybutów w `REKORD_ZRODLOWY.dane_paczki`, brak dostępu roli technicznej `ACT-03` do kolejki wyjątków, zakaz `UPDATE`/`DELETE` dla roli aplikacyjnej na `LOG_AUDYTU` (`NFR-03`) oraz pełna separacja danych testowych (`ZAL-01`). Użytkownicy powinni również stosować zakaz wpisywania zbędnych danych osobowych w polu `komentarz_decyzji`.

**Dane szczególnych kategorii (art. 9 RODO) i dane dzieci (art. 8 RODO):** nie występują i nie są przetwarzane; zakres systemu dotyczy wyłącznie podmiotów B2B i kont personelu wewnętrznego. Nieoczekiwane pola lub niezgodna struktura paczek źródłowych są kierowane przez walidator (`FR-03`) do kwarantanny i usuwane po 30 dniach.

*Uwaga retencji kopii zapasowych:* fizyczne usunięcie paczki z `KWARANTANNA_PACZKI` lub `IMPORT_CSV_STAGING` po 30 dniach następuje w aktywnej bazie danych, ale rekord może pozostawać w zaszyfrowanych kopiach pełnych przez czas trwania ich retencji (30 dni). Daje to maksymalny łączny okres ekspozycji archiwalnej do 60 dni; fakt ten należy uwzględnić w rejestrze czynności przetwarzania RODO.

## 5.3. Wymagania infrastrukturalne i środowiskowe

Wszystkie zasoby produkcyjne i kopie zapasowe znajdują się wyłącznie w regionie Unii Europejskiej (`OGR-01`). Wskazane poniżej parametry sprzętowe stanowią wstępny szacunek do weryfikacji testem obciążeniowym (`k6` / `JMeter`, `NFR-01`) oraz testem przetwarzania wsadowego 10 000 rekordów (`NFR-02`) w cz. 2 projektu.

| Środowisko | Przeznaczenie | Parametry (rekomendowane) | Uwagi |
| :--- | :--- | :--- | :--- |
| Produkcyjne | Eksploatacja docelowa (`caddy`, `app`, `worker`, `db` PostgreSQL 18 w Docker Compose) | VPS w regionie UE: 4 vCPU, 8 GB RAM, 100 GB NVMe/SSD (z limitami CPU/RAM oddzielającymi `worker` od `app`) + magazyn obiektowy `backup_s3` w drugiej lokalizacji UE | `OGR-01`, `NFR-01`, `NFR-02`, `NFR-05`; pojedynczy VPS stanowi SPOF (szczegóły poniżej) |
| Testowe (`staging`) | Testy integracyjne, wydajnościowe (`NFR-01`, `NFR-02`), testy WCAG 2.1 AA (`NFR-06`) oraz kwartalne testy odtwarzania backupu | VPS lub izolowany projekt Docker Compose w regionie UE: 2 vCPU, 4 GB RAM, 40 GB SSD + makiety API `ACT-04` | wyłącznie dane fikcyjne lub zanonimizowane (`ZAL-01`) |
| Deweloperskie | Lokalna implementacja i testy jednostkowe/kontraktowe (`pytest`, `NFR-07`) | Stacja robocza z Docker Compose (`caddy`, `app`, `worker`, `db`), min. 4 GB RAM dla kontenerów; wspólny obraz `Python 3.13` dla `app` i `worker` | uruchomienie z czystego klonu repozytorium (`NFR-08`), dane fikcyjne (`ZAL-01`) |

**Sieć i bezpieczeństwo brzegowe:**
- Cały ruch przychodzący z przeglądarek (`ACT-01..ACT-03`) kończy się na `Caddy 2.11` z wymuszeniem `TLS 1.2+` / `1.3`, automatycznym zarządzaniem certyfikatami, przekierowaniem `HTTP -> HTTPS` oraz nagłówkami bezpieczeństwa (`Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` lub odpowiadająca dyrektywa `Content-Security-Policy`).
- Komunikacja `caddy -> app` odbywa się wyłącznie w izolowanej sieci wewnętrznej Dockera. Port `5432` bazy `db` (PostgreSQL 18) nie jest wystawiany do sieci publicznej; dostęp mają wyłącznie kontenery `app` i `worker` z osobnymi uprawnieniami roles/privileges w miarę potrzeb.
- Zapora sieciowa na hoście dopuszcza z zewnątrz wyłącznie porty `80/TCP` i `443/TCP`; dostęp administracyjny SSH wymaga uwierzytelniania kluczami i ograniczenia źródeł (VPN lub stałe IP).
- Ruch wychodzący z `worker` do `ACT-04` dopuszcza wyłącznie `HTTPS` (`TLS 1.2+`, metoda `GET`), a archiwizacja `db -> backup_s3` korzysta z `S3 API / HTTPS`.

**Monitoring i logowanie (powiązanie z `NFR-05`, `NFR-01`, `NFR-02`):**
- *Dostępność panelu (`NFR-05`):* zewnętrzna lub lokalna sonda HTTP co 1 min sprawdzająca stan aplikacji (docelowo techniczny endpoint `/healthz` w `app`; należy dopisać go do specyfikacji API w cz. 2). Alarm po 2 kolejnych nieudanych odpytaniach.
- *Proces roboczy:* cykliczny znacznik *heartbeat* zapisywany przez `worker` do bazy; alarm przy braku aktualizacji przez ponad 5 min.
- *Wydajność i pojemność:* monitorowanie czasu odpowiedzi `p95` żądań `FR-05`/`FR-07` (ostrzeżenie `>= 400 ms`, alarm `>= 500 ms`, `NFR-01`), czasu trwania sesji `PROC-01` (alarm `> 5 min`, `NFR-02`), użycia dysku, RAM i CPU (ostrzeżenie `>= 75%`, alarm `>= 85%`).
- *Kopie zapasowe i błędy integracji:* alarm przy braku dziennej kopii pełnej albo opóźnieniu archiwizacji `WAL` ponad 15 min (`NFR-05`). Zdarzenia `ZAKONCZONA_BLEDEM` i `KWARANTANNA` uruchamiają opcjonalny alert przez bramkę `notify` (`FR-12`).
- *Format logów:* ustrukturyzowane wpisy JSON na `stdout`/`stderr` kontenerów (poziom, znacznik czasu UTC, moduł, korelacja `zlecenie_id`) bez haseł, tokenów i surowych danych kontrahentów.

**Gotowość na automatyzację (CI/CD w cz. 2):** architektura przygotowana jest pod wdrożenie kontenerowe zgodnie z zasadami aplikacji konfigurowanej zmiennymi środowiskowymi (`NFR-03`, `NFR-08`): wspólny obraz `Python 3.13` dla `app` i `worker`, migracje schematu zarządzane przez `Alembic`, testy automatyczne `pytest` z pomiarem pokrycia `pytest-cov` (`>= 70%` dla `MOD-02` i `FR-10`, testy kontraktowe RFC 9457, `NFR-07`), skanowanie sekretów i analiza statyczna SAST (`NFR-03`). W semestrze zimowym (cz. 1) pliki `Dockerfile`, `docker-compose.yml` oraz potoki `.github/workflows/` nie są tworzone (`OGR-02`).

*Uwaga dotycząca pojedynczego punktu awarii (SPOF):* przy pojedynczym serwerze VPS utrzymanie dostępności `>= 99,5%` (ok. 3,6 h niedostępności w miesiącu 30-dniowym poza oknem serwisowym) oraz `RTO <= 2 h` wymaga powtarzalnej procedury szybkiego odtworzenia VPS i kontenerów oraz sprawnego pobrania backupu z `backup_s3`. Jeśli w środowisku docelowym wymagany będzie wyższy margines niezawodności, rekomendowane jest przejście na zarządzaną bazę PostgreSQL w UE z repliką HA.

## 5.4. Polityka backupu i scenariusze awaryjne (Disaster Recovery)

Parametry odpowiadają wymaganiu `NFR-05` oraz decyzji `ADR-002`. Przed wdrożeniem produkcyjnym w cz. 2 należy jawnie ustalić strefę czasową dla okna serwisowego (niedziele `02:00-04:00`) i harmonogramu kopii pełnej (`UTC` względem `Europe/Warsaw`).

| Parametr | Wartość | Uzasadnienie |
| :--- | :--- | :--- |
| **Dostępność docelowa** | `>= 99,5%` miesięcznie (poza oknem serwisowym nd. `02:00-04:00`) | Spójne z `NFR-05` (budżet niedostępności ok. 3,6 h dla miesiąca 30-dniowego) |
| **RPO** (maks. akceptowalna utrata danych) | `<= 15 min` | Spójne z `NFR-05`; ogranicza utratę decyzji `ACT-01` i wpisów `LOG_AUDYTU` między pełnymi kopiami |
| **RTO** (maks. czas przywrócenia działania) | `<= 2 h` | Spójne z `NFR-05` (bez rozciągania niedostępności ponad budżet miesięczny) |
| Kopia pełna | codziennie o `02:00`, szyfrowana (AES-256), retencja 30 dni (np. `pgBackRest` lub `wal-g`) | Odtwarzanie punktu bazowego i spójność z okresem czyszczenia kwarantanny (`NFR-04`) |
| Kopia przyrostowa / WAL | ciągła archiwizacja segmentów `WAL` z wymuszeniem `archive_timeout <= 900 s` (15 min) | Realizuje `RPO <= 15 min` i odtwarzanie *Point-in-Time Recovery* (PITR) w PostgreSQL 18 |
| Lokalizacja kopii | magazyn `S3-compatible` w drugiej, fizycznie niezależnej lokalizacji na terenie UE (`backup_s3`) | Zgodność z `OGR-01` i odporność na awarię głównego centrum danych |
| Test odtworzenia | raz na kwartał na izolowanym środowisku `staging`, udokumentowany krótkim protokołem z pomiarem czasu | Potwierdzenie integralności kopii (`LOG_AUDYTU`, `WYJATEK_ROZBIEZNOSCI`) i realnej osiągalności `RTO <= 2 h` |

### Scenariusze awaryjne

| ID | Scenariusz | Wykrycie | Reakcja | Czas przywrócenia |
| :--- | :--- | :--- | :--- | :--- |
| DR-01 | Awaria kontenera lub serwera aplikacji (`caddy`, `app`, `worker`) | Sonda HTTP (`app`, 2 kolejne błędy), brak *heartbeat* `worker` (`> 5 min`) lub alert hosta | Automatyczny restart kontenera (`unless-stopped`); przy awarii hosta VPS odtworzenie instancji w UE, pobranie obrazów kontenerów, podłączenie zmiennych środowiskowych i wolumenu `db` (lub uruchomienie procedury `DR-02`) | `<= 15 min` (restart kontenera) / `<= 2 h` (odtworzenie VPS, `<= RTO`) |
| DR-02 | Utrata lub uszkodzenie bazy danych (`db`, PostgreSQL 18) | Błędy połączeń SQL, awaria wolumenu dyskowego lub błąd integralności danych / brak `WAL` | Zatrzymanie `app` i `worker`, uruchomienie czystej instancji PostgreSQL 18, odtworzenie ostatniej kopii pełnej oraz sekwencji `WAL` (PITR) z `backup_s3`, weryfikacja liczby rekordów i ostatnich wpisów `LOG_AUDYTU`, uruchomienie `app` i `worker` | `<= 2 h` (`<= RTO`), utrata danych `<= 15 min` (`<= RPO`) |
| DR-03 | Niedostępność systemu zewnętrznego `ACT-04` (CRM/ERP API) lub opcjonalnej usługi `notify` (`FR-12`) | Wyjątki `httpx` w `worker` (timeout, `HTTP 5xx`, stały `HTTP 401`/`403`), status sesji `ZAKONCZONA_BLEDEM` w `ZLECENIE_SYNCHRONIZACJI` i `LOG_AUDYTU` | Dla timeout/`5xx`: ponowienia z *exponential backoff*; dla `401`/`403`: natychmiastowe zatrzymanie prób, weryfikacja tokenu API w ENV przez `ACT-03` i uruchomienie awaryjnego importu CSV UTF-8 (`FR-02`, `API-04`). Przy niedostępności `notify`: zapis błędu w logu bez przerywania sesji uzgadniania | Panel webowy pozostaje dostępny (bez wpływu na `NFR-05`); obejście CSV dostępne natychmiast, powrót synchronizacji API zależny od SLA `ACT-04` |