# 2. Specyfikacja Wymagań Systemowych

<!--
Właściciel wiodący: Analityk Biznesowy (FR, procesy) + QA / Tech Writer (NFR, testowalność). Termin: v0.5.
Minimum: ≥ 2 profile aktorów; ≥ 2 diagramy procesów (UML aktywności lub BPMN) ze ścieżkami błędów;
10–15 User Stories z MoSCoW, Given/When/Then dla każdego "Must"; 6–8 mierzalnych NFR z ≥ 4 charakterystyk ISO/IEC 25010.
Typowe błędy: wiele funkcji w jednej US ("…i…i…"); US z perspektywy systemu ("Jako system…");
NFR bez liczby i warunków pomiaru; diagram bez ścieżki błędu; inne nazwy aktorów w diagramie i w tabeli.
-->

## 2.1. Aktorzy systemu (role użytkowników i uprawnienia)

| ID | Aktor | Opis | Kluczowe uprawnienia | Interesariusz |
|---|---|---|---|---|
| ACT-01 | Specjalista ds. Rozliczeń | Pracownik operacyjny (profil biznesowy) weryfikujący niezgodności między CRM i ERP | Przegląd kolejki wyjątków, zatwierdzanie lub odrzucanie korekt z uzasadnieniem, filtrowanie sesji | INT-02 |
| ACT-02 | Audytor / Kontroler Finansowy | Profil biznesowy do kontroli i audytu (odczyt bez modyfikacji danych operacyjnych) | Podgląd rejestrów audytu, historii decyzji, raportów uzgodnień i eksport zestawień | INT-03 |
| ACT-03 | Administrator Integracji | Rola techniczna utrzymująca połączenia, harmonogramy i dostęp RBAC | Zarządzanie kontami i rolami, konfiguracja konektorów, reguł mapowania i harmonogramów | INT-04 |
| ACT-04 | System CRM / ERP (API) | Aktor systemowy dostarczający paczki danych kontrahentów i dokumentów | Autoryzowany odczyt i eksport danych źródłowych (zgodnie z `OUT-01` bez zapisu zwrotnego) | INT-05 |

### Macierz uprawnień (podstawa dla RBAC w rozdz. 5)

Legenda: `✔` pełny dostęp do operacji, `własne` dostęp ograniczony do własnych zapisów, `✖` brak dostępu.

| Operacja / zasób | ACT-01 Specjalista ds. Rozliczeń | ACT-02 Audytor / Kontroler Finansowy | ACT-03 Administrator Integracji | ACT-04 System CRM / ERP (API) |
|---|:-:|:-:|:-:|:-:|
| Odczyt kolejki wyjątków i sesji synchronizacji | ✔ | ✔ | ✔ | ✖ |
| Zatwierdzanie lub odrzucanie korekt z komentarzem | ✔ | ✖ | ✖ | ✖ |
| Podgląd i eksport rejestru audytu oraz raportów | własne | ✔ | ✔ | ✖ |
| Konfiguracja konektorów, reguł mapowania i harmonogramów | ✖ | ✖ | ✔ | ✖ |
| Zarządzanie kontami użytkowników i rolami (RBAC) | ✖ | ✖ | ✔ | ✖ |
| Przekazywanie danych źródłowych (odczyt / eksport) | ✖ | ✖ | ✖ | ✔ |

## 2.2. Modele procesów biznesowych

### PROC-01: Automatyczna synchronizacja i walidacja danych z CRM i ERP

**Wyzwalacz:** harmonogram zadań wsadowych (`MOD-05`) lub ręczne uruchomienie sesji przez Administratora Integracji (`ACT-03`).
· **Aktorzy:** `ACT-03`, `ACT-04` · **Moduły i cele:** `MOD-01`, `MOD-02`, `MOD-04`, `MOD-05`; `CEL-02`, `CEL-03`; wyłączenie `OUT-01` · **Powiązane wymagania:** `FR-01`, `FR-02`, `FR-03`, `FR-04`, `FR-09`, `FR-10` (przekrojowe), `FR-11`, `FR-12`

```mermaid
flowchart TD
    subgraph SYS["System ZAP-CRM-ERP (MOD-01, MOD-02, MOD-04)"]
        S(["Start: harmonogram lub start ręczny"]) --> S1["Tworzy sesję (status: URUCHOMIONA)"]
        S1 --> S2["Wysyła żądanie odczytu danych z REST API"]
    end
    subgraph SRC["System CRM / ERP API (ACT-04)"]
        S2 --> B1["Obsługuje żądanie odczytu API (read-only, OUT-01)"]
    end
    subgraph VAL["Walidacja i zapis (MOD-01, MOD-02, MOD-04)"]
        B1 --> D1{"Odpowiedź HTTP 200?"}
        D1 -- "nie" --> D2{"Błąd tymczasowy (timeout/5xx) i nie przekroczono limitu ponowień?"}
        D2 -- "tak" --> S3["Odczekuje (exponential backoff)"]
        S3 --> S2
        D2 -- "nie" --> D3{"Dostępny awaryjny plik CSV?"}
        D3 -- "tak" --> S4["Importuje paczkę z pliku CSV"]
        D3 -- "nie" --> ERR1["Zapisuje błąd w audycie (status sesji: ZAKONCZONA_BLEDEM)"]
        D1 -- "tak" --> S5["Waliduje schemat paczki danych"]
        S4 --> S5
        S5 --> D4{"Schemat poprawny?"}
        D4 -- "nie" --> ERR2["Kieruje paczkę do kwarantanny (status sesji: KWARANTANNA)"]
        D4 -- "tak" --> S6["Wykrywa duplikaty oraz różnice kwot i statusów"]
        S6 --> D5{"Wykryto niezgodności?"}
        D5 -- "tak" --> S7["Zapisuje poprawne rekordy i dodaje wyjątki (status wyjątku: NOWA)"]
        D5 -- "nie" --> S8["Zapisuje uzgodnione rekordy"]
        S7 --> S9["Zamyka sesję i zapisuje log (status: ZAKONCZONA_Z_WYJATKAMI)"]
        S8 --> S10["Zamyka sesję i zapisuje log (status: ZAKONCZONA)"]
    end
    subgraph ADM["Administrator Integracji (ACT-03)"]
        ERR1 --> A1["Otrzymuje alert i weryfikuje źródło, klucz API lub plik"]
        ERR2 --> A1
    end
    A1 --> E(["Koniec"])
    S9 --> E
    S10 --> E
```

**Opis:** Diagram przedstawia wsadowe pobieranie danych kontrahentów i dokumentów z systemów źródłowych w trybie wyłącznie do odczytu (`OUT-01`), walidację schematu oraz wykrywanie duplikatów i niezgodności. Ścieżki błędów obejmują: wykładnicze ponowienie (`backoff`) wyłącznie dla błędów tymczasowych (timeout/5xx), pominięcie ponowień przy błędach stałych (np. HTTP 401/403) z przejściem do awaryjnego pliku CSV albo statusem `ZAKONCZONA_BLEDEM`, oraz skierowanie niepoprawnej strukturalnie paczki do kwarantanny (`KWARANTANNA`) wraz z alertem dla `ACT-03`.

### PROC-02: Ręczna obsługa rozbieżności i kontrola audytowa

**Wyzwalacz:** pojawienie się wyjątku ze statusem `NOWA` w kolejce rozbieżności (wynik `PROC-01`) i otwarcie panelu przez Specjalistę ds. Rozliczeń (`ACT-01`). 
· **Aktorzy:** `ACT-01`, `ACT-02` · **Moduły i cele:** `MOD-03`, `MOD-04`; `CEL-01`, `CEL-03`; wyłączenia `OUT-01`, `OUT-04` · **Powiązane wymagania:** `FR-05`, `FR-06`, `FR-07`, `FR-08`, `FR-10` (przekrojowe); wyłączone w v1.0 (`Won't`): `FR-13` (`OUT-01`), `FR-14` (`OUT-04`)

```mermaid
flowchart TD
    subgraph SP["Specjalista ds. Rozliczeń (ACT-01)"]
        S(["Start: wyjątek NOWA w kolejce"]) --> P1["Filtruje kolejkę wyjątków i otwiera rekord"]
        P1 --> P2["Porównuje dane CRM i ERP oraz ocenia różnicę"]
        P2 --> P3["Wybiera decyzję i wpisuje komentarz"]
    end
    subgraph SYS["System ZAP-CRM-ERP (MOD-03, MOD-04)"]
        P3 --> V0{"Uprawnienie ACT-01 i status NOWA?"}
        V0 -- "nie" --> ERR1["Blokuje zapis (HTTP 403 lub 409) i loguje próbę"]
        V0 -- "tak" --> V1{"Podano wymagany komentarz?"}
        V1 -- "nie" --> ERR2["Odrzuca zapis i wyświetla komunikat błędu"]
        ERR2 --> P3
        V1 -- "tak" --> D1{"Rodzaj decyzji?"}
        D1 -- "zatwierdź" --> R1["Zapisuje korektę lokalnie (status: ZATWIERDZONA, bez zapisu w CRM/ERP, OUT-01)"]
        D1 -- "odrzuć" --> R2["Zapisuje odrzucenie lokalnie (status: ODRZUCONA)"]
        R1 --> R3["Dodaje niezmienny wpis audytu (kto, kiedy, powód, CEL-03)"]
        R2 --> R3
    end
    subgraph AUD["Audytor / Kontroler Finansowy (ACT-02)"]
        R3 --> AU1["Przegląda historię decyzji i eksportuje raport (odczyt)"]
    end
    ERR1 --> E(["Koniec"])
    AU1 --> E
```

**Opis:** Diagram obrazuje deterministyczną, wykonywaną przez człowieka obsługę wyjątków w panelu webowym (`OUT-04`) wraz z lokalnym zapisem decyzji (`OUT-01`, brak zapisu zwrotnego do CRM/ERP) oraz późniejszym odczytem śladu audytowego przez `ACT-02` (`CEL-03`). Ścieżki błędów obejmują blokadę nieuprawnionej lub równoległej zmiany tego samego rekordu (HTTP 403/409 z logowaniem próby) oraz odrzucenie decyzji bez wymaganego uzasadnienia z powrotem do formularza.

## 2.3. Wymagania funkcjonalne (User Stories)

Rozkład priorytetów MoSCoW (14 wymagań): `Must` 8 (57,1%), `Should` 3 (21,4%), `Could` 1 (7,1%), `Won't (v1.0)` 2 (14,3%). Wyłączenia `OUT-02` (dedykowana aplikacja mobilna) oraz `OUT-03` (obsługa KSeF po stronie ERP) pozostają poza zakresem v1.0 zgodnie z rozdz. 1.3.

### Zestawienie

| ID | Tytuł | User Story | Aktor | Priorytet | Proces | Moduł |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| FR-01 | Ekstrakcja paczek danych z REST API CRM/ERP | Jako Administrator Integracji (`ACT-03`) chcę uruchamiać (ręcznie lub według harmonogramu) odczyt danych kontrahentów i dokumentów z REST API systemów źródłowych (`ACT-04`) w trybie tylko do odczytu, aby pobierać aktualne paczki bez ryzyka modyfikacji baz produkcyjnych. | ACT-03 | Must | PROC-01 | MOD-01 |
| FR-02 | Awaryjny import paczki danych z pliku CSV | Jako Administrator Integracji (`ACT-03`) chcę zaimportować paczkę danych z awaryjnego pliku CSV, gdy pobieranie przez REST API zakończy się błędem stałym lub przekroczy limit ponowień, aby utrzymać ciągłość sesji uzgadniania. | ACT-03 | Must | PROC-01 | MOD-01 |
| FR-03 | Walidacja schematu i kwarantanna błędnych paczek | Jako Administrator Integracji (`ACT-03`) chcę, aby system weryfikował strukturę, wymagane pola i typy danych każdej paczki przed analizą, a niepoprawne paczki kierował do kwarantanny z alertem, aby nie zanieczyszczać bazy docelowej. | ACT-03 | Must | PROC-01 | MOD-02 |
| FR-04 | Wykrywanie duplikatów i niezgodności kwot lub statusów | Jako Administrator Integracji (`ACT-03`) chcę, aby silnik uzgadniania wykrywał duplikaty kartotek kontrahentów oraz różnice kwot i statusów między CRM i ERP według reguł mapowania, aby automatycznie tworzyć wyjątki ze statusem `NOWA` i ograniczać duplikaty po zamknięciu miesiąca (`CEL-02`). | ACT-03 | Must | PROC-01 | MOD-02 |
| FR-05 | Przeglądanie i filtrowanie kolejki wyjątków | Jako Specjalista ds. Rozliczeń (`ACT-01`) chcę filtrować kolejkę wyjątków (po statusie, dacie, sesji, kontrahencie i typie niezgodności) oraz porównywać obok siebie wartości z CRM i ERP, aby szybciej diagnozować rozbieżności (`CEL-01`). | ACT-01 | Must | PROC-02 | MOD-03 |
| FR-06 | Zatwierdzanie lub odrzucanie korekty z uzasadnieniem | Jako Specjalista ds. Rozliczeń (`ACT-01`) chcę lokalnie zatwierdzić lub odrzucić wyjątek ze statusem `NOWA` po wpisaniu obowiązkowego komentarza (bez zapisu zwrotnego do źródeł, `OUT-01`), aby zamknąć rozbieżność z jawnym uzasadnieniem decyzji (`CEL-01`, `CEL-03`). | ACT-01 | Must | PROC-02 | MOD-03 |
| FR-07 | Niezmienny rejestr audytu decyzji i sesji | Jako Audytor / Kontroler Finansowy (`ACT-02`) chcę mieć dostęp wyłącznie do odczytu niezmiennego rejestru każdej sesji synchronizacji, zmiany statusu oraz decyzji operatora (kto, kiedy, powód), aby potwierdzić 100% pokrycia śladem audytowym (`CEL-03`). | ACT-02 | Must | PROC-02 | MOD-04 |
| FR-08 | Eksport historii decyzji i raportów uzgodnień | Jako Audytor / Kontroler Finansowy (`ACT-02`) chcę eksportować przefiltrowaną historię decyzji i raporty sesji do pliku CSV lub JSON, aby przekazywać zestawienia do kontroli finansowej i archiwizacji. | ACT-02 | Should | PROC-02 | MOD-04 |
| FR-09 | Konfiguracja konektorów, reguł mapowania i harmonogramu | Jako Administrator Integracji (`ACT-03`) chcę edytować w panelu parametry źródeł danych, reguły dopasowania pól oraz harmonogram zadań wsadowych, aby dostosowywać integrację bez ręcznej modyfikacji plików konfiguracyjnych. | ACT-03 | Should | PROC-01 | MOD-05 |
| FR-10 | Zarządzanie kontami użytkowników i egzekwowanie RBAC | Jako Administrator Integracji (`ACT-03`) chcę zarządzać kontami użytkowników i przypisywać im role (`ACT-01`, `ACT-02`, `ACT-03`) zgodnie z macierzą uprawnień z sekcji 2.1, aby system blokował nieuprawnione operacje kodem `HTTP 403`. | ACT-03 | Must | PROC-01, PROC-02 | MOD-05 |
| FR-11 | Podgląd historii sesji i wskaźników KPI | Jako Audytor / Kontroler Finansowy (`ACT-02`) chcę przeglądać historię sesji wraz z liczbą przetworzonych rekordów, błędów, wyjątków oraz metrykami `CEL-01`, `CEL-02` i `CEL-03`, aby oceniać skuteczność procesu uzgadniania po kolejnych zamknięciach miesiąca. | ACT-02 | Should | PROC-01 | MOD-04 |
| FR-12 | Zewnętrzne powiadomienia o awariach i kwarantannie | Jako Administrator Integracji (`ACT-03`) chcę otrzymywać powiadomienie e-mail lub webhook w momencie przejścia sesji do statusu `ZAKONCZONA_BLEDEM` albo `KWARANTANNA`, aby szybciej reagować bez ręcznego sprawdzania panelu. | ACT-03 | Could | PROC-01 | MOD-04 |
| FR-13 | Dwukierunkowy zapis zwrotny korekt do CRM i ERP | Jako Specjalista ds. Rozliczeń (`ACT-01`) chciałbym wysyłać zatwierdzone korekty bezpośrednio do CRM i ERP, jednak funkcja jest wyłączona w v1.0 (`OUT-01`) z uwagi na ryzyko uszkodzenia danych produkcyjnych i odłożona do v2.0. | ACT-01 | Won't (v1.0) | PROC-02 | OUT-01 |
| FR-14 | Automatyczne rozstrzyganie wyjątków modelami ML | Jako Specjalista ds. Rozliczeń (`ACT-01`) chciałbym, aby model uczenia maszynowego automatycznie rozstrzygał konflikty kwotowe, jednak w v1.0 obowiązuje deterministyczna logika reguł i decyzja człowieka (`OUT-04`). | ACT-01 | Won't (v1.0) | PROC-02 | OUT-04 |

### Kryteria akceptacji

Kryteria dotyczą wszystkich wymagań o priorytecie `Must` (`FR-01` do `FR-07` oraz `FR-10`).

#### FR-01: Ekstrakcja paczek danych z REST API CRM/ERP

- **GWT-01 (ścieżka główna):**
  - **Given** skonfigurowane połączenie z `ACT-04` w trybie read-only oraz ważny token uwierzytelniający API
  - **When** harmonogram (`MOD-05`) lub `ACT-03` uruchamia sesję synchronizacji, a `ACT-04` zwraca `HTTP 200` z poprawnym ładunkiem
  - **Then** system tworzy sesję ze statusem `URUCHOMIONA`, zapisuje pobraną paczkę do walidacji i nie wysyła żądań modyfikujących (`POST`/`PUT`/`PATCH`/`DELETE`) do `ACT-04`
- **GWT-02 (scenariusz błędu tymczasowego):**
  - **Given** aktywna sesja `URUCHOMIONA` z ustalonym limitem ponowień i skonfigurowanym czasem oczekiwania
  - **When** `ACT-04` zwraca błąd `HTTP 5xx` lub przekracza timeout
  - **Then** system ponawia żądanie z wykładniczym odstępem czasu (exponential backoff) wyłącznie do osiągnięcia limitu prób, a każdy nieudany odczyt zapisuje w logu sesji
- **GWT-03 (scenariusz błędu stałego):**
  - **Given** aktywna sesja `URUCHOMIONA` oraz brak dostępnego awaryjnego pliku CSV
  - **When** `ACT-04` zwraca błąd stały (np. `HTTP 401` lub `HTTP 403`)
  - **Then** system nie wykonuje ponowień, ustawia status sesji `ZAKONCZONA_BLEDEM`, zapisuje zdarzenie w rejestrze audytu i generuje alert dla `ACT-03`

#### FR-02: Awaryjny import paczki danych z pliku CSV

- **GWT-04 (ścieżka główna):**
  - **Given** sesja `URUCHOMIONA`, w której odczyt z REST API nie powiódł się błędem stałym lub wyczerpał limit prób, oraz przygotowany plik CSV zgodny z nagłówkami źródła
  - **When** system przełącza źródło na tryb awaryjny i `ACT-03` wskazuje (lub udostępnia) plik CSV
  - **Then** system odczytuje rekordy z pliku CSV, oznacza źródło paczki jako `CSV` w metadanych sesji i przekazuje paczkę do walidacji schematu (`FR-03`)
- **GWT-05 (scenariusz błędu):**
  - **Given** sesja w trybie awaryjnego importu CSV
  - **When** plik CSV jest pusty, ma nieprawidłowe kodowanie (inne niż UTF-8) lub brakuje w nim wymaganych kolumn nagłówka
  - **Then** system odrzuca plik bez częściowego zapisu rekordów, ustawia status sesji `KWARANTANNA` (albo `ZAKONCZONA_BLEDEM` przy braku pliku) i rejestruje przyczynę w audycie

#### FR-03: Walidacja schematu i kwarantanna błędnych paczek

- **GWT-06 (ścieżka główna):**
  - **Given** paczka danych pobrana z REST API lub CSV w sesji `URUCHOMIONA`
  - **When** wszystkie pola wymagane, typy liczbowe, daty oraz identyfikatory kontrahentów spełniają zdefiniowany schemat walidacji
  - **Then** system oznacza walidację jako pozytywną i przekazuje paczkę do silnika uzgadniania (`FR-04`)
- **GWT-07 (scenariusz błędu):**
  - **Given** paczka danych zawierająca błąd strukturalny (np. brak numeru dokumentu, błędny format NIP lub tekst zamiast kwoty)
  - **When** walidator sprawdza schemat paczki
  - **Then** system zatrzymuje przetwarzanie tej paczki, ustawia status sesji `KWARANTANNA`, nie zapisuje rekordów do tabel uzgodnionych danych, rejestruje listę błędów pól i wyświetla alert dla `ACT-03`

#### FR-04: Wykrywanie duplikatów i niezgodności kwot lub statusów

- **GWT-08 (ścieżka główna bez niezgodności):**
  - **Given** zwalidowane paczki z CRM i ERP oraz aktywne reguły mapowania
  - **When** wszystkie rekordy kontrahentów i dokumentów są jednoznaczne, a kwoty i statusy pokrywają się między źródłami
  - **Then** system zapisuje uzgodnione rekordy, zamyka sesję ze statusem `ZAKONCZONA` i zapisuje wpis w rejestrze audytu
- **GWT-09 (ścieżka z wykrytymi niezgodnościami):**
  - **Given** zwalidowane paczki z CRM i ERP zawierające co najmniej jeden zduplikowany NIP lub różnicę kwoty/statusu dokumentu
  - **When** silnik uzgadniania uruchamia reguły porównawcze
  - **Then** system zapisuje poprawne rekordy, tworzy dla każdego konfliktu osobny wyjątek ze statusem `NOWA` (z wartościami z obu źródeł i kodem reguły), zamyka sesję ze statusem `ZAKONCZONA_Z_WYJATKAMI` i rejestruje podsumowanie w audycie

#### FR-05: Przeglądanie i filtrowanie kolejki wyjątków

- **GWT-10 (ścieżka główna):**
  - **Given** użytkownik zalogowany z rolą `ACT-01`, `ACT-02` lub `ACT-03` oraz istniejące wyjątki w bazie
  - **When** użytkownik otwiera kolejkę wyjątków, ustawia filtry (status `NOWA`, zakres dat, identyfikator sesji lub kontrahenta) i otwiera wybrany rekord
  - **Then** system zwraca listę pasujących rekordów oraz wyświetla obok siebie wartości z CRM i ERP wraz ze statusem i regułą, która wygenerowała wyjątek
- **GWT-11 (scenariusz błędu i braku wyników):**
  - **Given** użytkownik z rolą `ACT-01`, `ACT-02` lub `ACT-03` w widoku kolejki wyjątków
  - **When** użytkownik podaje odwrócony zakres dat (`data_od > data_do`) lub kryteria niepasujące do żadnego rekordu
  - **Then** przy błędnym zakresie dat system zwraca komunikat walidacji (`HTTP 400`), a przy braku wyników wyświetla pustą listę z czytelną informacją bez błędu serwera

#### FR-06: Zatwierdzanie lub odrzucanie korekty z uzasadnieniem

- **GWT-12 (ścieżka główna):**
  - **Given** użytkownik zalogowany jako `ACT-01` otwiera wyjątek o statusie `NOWA`
  - **When** użytkownik wybiera decyzję „zatwierdź” albo „odrzuć”, wprowadza niepusty komentarz uzasadniający i potwierdza zapis
  - **Then** system zmienia status wyjątku lokalnie na `ZATWIERDZONA` albo `ODRZUCONA` (bez zapisu w CRM/ERP zgodnie z `OUT-01`) i atomowo dodaje wpis do rejestru audytu (`FR-07`)
- **GWT-13 (scenariusz błędu - brak uzasadnienia):**
  - **Given** użytkownik zalogowany jako `ACT-01` obsługuje wyjątek o statusie `NOWA`
  - **When** użytkownik próbuje zapisać decyzję z pustym komentarzem lub złożonym wyłącznie z białych znaków
  - **Then** system odrzuca zapis (`HTTP 400`), wyświetla komunikat o wymaganym uzasadnieniu, pozostawia status `NOWA` i wraca do formularza decyzji
- **GWT-14 (scenariusz błędu - brak uprawnień):**
  - **Given** użytkownik zalogowany jako `ACT-02` lub `ACT-03` (brak uprawnienia edycji korekt według macierzy w sekcji 2.1)
  - **When** użytkownik wysyła żądanie zatwierdzenia lub odrzucenia wyjątku
  - **Then** system blokuje operację odpowiedzią `HTTP 403` (zgodną z formatem błędów RFC 9457), nie zmienia statusu wyjątku i loguje nieautoryzowaną próbę w rejestrze audytu
- **GWT-15 (scenariusz błędu - konflikt statusu):**
  - **Given** wyjątek, którego status został już zmieniony na `ZATWIERDZONA` lub `ODRZUCONA` (np. przez równoległą sesję innego operatora)
  - **When** `ACT-01` próbuje zapisać kolejną decyzję dla tego samego wyjątku
  - **Then** system blokuje zapis odpowiedzią `HTTP 409`, nie nadpisuje wcześniejszej decyzji i loguje próbę konfliktu

#### FR-07: Niezmienny rejestr audytu decyzji i sesji

- **GWT-16 (ścieżka główna):**
  - **Given** zakończona sesja z `PROC-01` lub zapisana decyzja operatora z `FR-06`
  - **When** `ACT-02` (lub `ACT-03`) odczytuje rejestr audytu, a `ACT-01` otwiera historię własnych działań
  - **Then** system udostępnia niezmienne wpisy zawierające identyfikator zdarzenia, aktora/użytkownika, znacznik czasu (UTC), powiązaną sesję lub wyjątek, zmianę statusu oraz powód; `ACT-02` i `ACT-03` widzą pełny rejestr, a `ACT-01` wyłącznie wpisy własne
- **GWT-17 (scenariusz błędu - próba modyfikacji lub dostępu poza uprawnieniami):**
  - **Given** istniejące wpisy w rejestrze audytu
  - **When** dowolny użytkownik próbuje zmodyfikować albo usunąć wpis audytu lub `ACT-01` próbuje pobrać wpisy audytowe innego użytkownika
  - **Then** system odrzuca żądanie (`HTTP 403` lub `HTTP 405`), pozostawia rekord bez zmian i rejestruje próbę naruszenia integralności lub dostępu

#### FR-10: Zarządzanie kontami użytkowników i egzekwowanie RBAC

- **GWT-18 (ścieżka główna):**
  - **Given** użytkownik zalogowany jako `ACT-03` w module administracji (`MOD-05`)
  - **When** `ACT-03` tworzy konto użytkownika i przypisuje mu jedną z ról `ACT-01`, `ACT-02` lub `ACT-03`
  - **Then** konto uzyskuje dostęp wyłącznie do operacji dozwolonych dla tej roli w macierzy uprawnień (sekcja 2.1), a zmiana uprawnień jest zapisywana w rejestrze audytu
- **GWT-19 (scenariusz błędu):**
  - **Given** użytkownik zalogowany jako `ACT-01` lub `ACT-02`
  - **When** użytkownik próbuje otworzyć endpoint lub widok zarządzania kontami, rolami RBAC lub konfiguracji konektorów
  - **Then** system odmawia dostępu kodem `HTTP 403`, nie zmienia konfiguracji i rejestruje próbę w audycie

## 2.4. Wymagania niefunkcjonalne (ISO/IEC 25010)

Zestawienie obejmuje 8 mierzalnych wymagań z 6 charakterystyk normy ISO/IEC 25010:2023 (wydajność, bezpieczeństwo, niezawodność, użyteczność, utrzymywalność, przenaszalność). Wartości liczbowe stanowią bazę dla przyszłego rozdziału 5 (`docs/05_bezpieczenstwo_eksploatacja.md`: RBAC, RODO, RPO/RTO, gotowość pod CI/CD) oraz testów w cz. 2 projektu.

| ID | Charakterystyka ISO 25010 | Wymaganie (mierzalne: wartość, jednostka, warunki) | Sposób weryfikacji (cz. 2) | Priorytet |
| :--- | :--- | :--- | :--- | :---: |
| NFR-01 | Wydajność (czas odpowiedzi) | 95% (p95) żądań odczytu i filtrowania kolejki wyjątków (`FR-05`) oraz rejestru audytu (`FR-07`) jest obsługiwanych w czasie poniżej 500 ms przy 30 równoczesnych użytkownikach i zbiorze 100 000 rekordów wyjątków. | test obciążeniowy (np. k6 / JMeter) | Must |
| NFR-02 | Wydajność (przetwarzanie wsadowe) | Pojedyncza sesja synchronizacji (`PROC-01`, `FR-01` do `FR-04`) obejmująca paczkę 10 000 rekordów kontrahentów i dokumentów kończy walidację oraz uzgadnianie w czasie nie dłuższym niż 5 min. | test wydajnościowy zadania wsadowego z pomiarem czasu sesji | Must |
| NFR-03 | Bezpieczeństwo (poufność i integralność) | Hasła użytkowników są przechowywane wyłącznie jako skróty Argon2id; cała komunikacja sieciowa (panel webowy oraz konektor `ACT-04`) odbywa się przez TLS 1.2 lub nowszy; sekrety i tokeny API są przekazywane wyłącznie przez zmienne środowiskowe (zero sekretów w repozytorium); wpisy audytu (`FR-07`) mają charakter wyłącznie dopisywany (append-only). | przegląd konfiguracji, SAST / skan sekretów w repozytorium, testy integracyjne HTTP 403/405 | Must |
| NFR-04 | Bezpieczeństwo (RODO i retencja) | System przetwarza wyłącznie minimalny zestaw pól osób kontaktowych B2B z CRM/ERP niezbędny do uzgodnienia rozbieżności (art. 5 i 6 RODO); logi audytowe decyzji (`FR-07`) są przechowywane przez 5 lat, a surowe paczki kwarantanny (`FR-03`) usuwane automatycznie po 30 dniach. | przegląd schematu bazy danych, konfiguracji retencji oraz test zadania czyszczącego | Must |
| NFR-05 | Niezawodność (dostępność i odzyskiwanie) | Dostępność panelu webowego wynosi co najmniej 99,5% w skali miesiąca (poza oknem serwisowym w niedziele 02:00-04:00); parametry odtwarzania awaryjnego wynoszą: RPO <= 15 min oraz RTO <= 2 h (kopia pełna dobowa i przyrostowa/WAL w drugiej lokalizacji na terenie UE). | monitoring uptime/SLA oraz okresowy test odtworzenia bazy z kopii zapasowej | Must |
| NFR-06 | Użyteczność (dostępność cyfrowa i ergonomia) | Interfejs webowy panelu wyjątków (`MOD-03`) spełnia standard WCAG 2.1 na poziomie AA (m.in. kontrast tekstu >= 4,5:1 oraz pełna obsługa klawiaturą kluczowego przepływu `FR-05` i `FR-06`). | audyt automatyczny (np. Lighthouse / axe) oraz test manualny nawigacji klawiaturą | Should |
| NFR-07 | Utrzymywalność (testowalność i jakość kodu) | Logika silnika walidacji i uzgadniania (`MOD-02`) oraz egzekwowania RBAC (`FR-10`) osiąga pokrycie testami jednostkowymi i integracyjnymi >= 70%; błędy REST API są zwracane w ujednoliconym formacie RFC 9457. | raport pokrycia testów z potoku CI oraz testy kontraktowe API | Must |
| NFR-08 | Przenaszalność i kompatybilność | System uruchamia się lokalnie i w środowisku docelowym jako zestaw kontenerów (Docker Compose) bez ręcznej konfiguracji zależności systemowych; interfejs webowy działa poprawnie w 2 ostatnich stabilnych wersjach przeglądarek Chrome, Firefox, Edge i Safari na rozdzielczościach od 1280x720 px (`OUT-02`). | test uruchomienia z czystego klonu repozytorium oraz macierz testów manualnych w przeglądarkach | Should |
