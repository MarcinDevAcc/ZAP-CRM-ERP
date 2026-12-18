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

**Wyzwalacz:** harmonogram zadań wsadowych (`MOD-05`) lub ręczne uruchomienie sesji przez Administratora Integracji (`ACT-03`). · **Aktorzy:** `ACT-03`, `ACT-04` · **Moduły i cele:** `MOD-01`, `MOD-02`, `MOD-04`, `MOD-05`; `CEL-02`, `CEL-03`; wyłączenie `OUT-01` · **Powiązane wymagania (planowane, do weryfikacji w sekcji 2.3):** `FR-01`, `FR-02`, `FR-03`, `FR-04`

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

**Wyzwalacz:** pojawienie się wyjątku ze statusem `NOWA` w kolejce rozbieżności (wynik `PROC-01`) i otwarcie panelu przez Specjalistę ds. Rozliczeń (`ACT-01`). · **Aktorzy:** `ACT-01`, `ACT-02` · **Moduły i cele:** `MOD-03`, `MOD-04`; `CEL-01`, `CEL-03`; wyłączenia `OUT-01`, `OUT-04` · **Powiązane wymagania (planowane, do weryfikacji w sekcji 2.3):** `FR-05`, `FR-06`, `FR-07`, `FR-08`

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

<!-- Priorytet MoSCoW: Must / Should / Could / Won't. Kryteria akceptacji Given/When/Then — obowiązkowo dla każdego Must. -->

### Zestawienie

| ID | Tytuł | User Story | Aktor | Priorytet | Proces | Moduł |
|---|---|---|---|---|---|---|
| FR-01 | [ ] | Jako [aktor] chcę [akcja], aby [wartość]. | ACT-02 | Must | PROC-01 | MOD-01 |
| FR-02 | [ ] | Jako … chcę … aby … | | Must | | |
| FR-03 | [ ] | | | Must | | |
| FR-04 | [ ] | | | Must | | |
| FR-05 | [ ] | | | Must | | |
| FR-06 | [ ] | | | Should | | |
| FR-07 | [ ] | | | Should | | |
| FR-08 | [ ] | | | Should | | |
| FR-09 | [ ] | | | Could | | |
| FR-10 | [ ] | | | Won't (v1.0) | | |

### Kryteria akceptacji

#### FR-01: [Tytuł]

- **Given** [stan początkowy, np. klient jest zalogowany i termin 12.03 10:00 ma wolne miejsca]
- **When** [akcja, np. klient wybiera termin i klika „Rezerwuj”]
- **Then** [oczekiwany wynik, np. system zapisuje rezerwację ze statusem NOWA i wysyła e-mail z numerem rezerwacji]

*Scenariusz błędu:*

- **Given** [ ]
- **When** [ ]
- **Then** [ ]

#### FR-02: [Tytuł]

- **Given** [ ]
- **When** [ ]
- **Then** [ ]

## 2.4. Wymagania niefunkcjonalne (ISO/IEC 25010)

<!--
Charakterystyki ISO/IEC 25010: przydatność funkcjonalna, wydajność, kompatybilność, użyteczność (interaction capability),
niezawodność, bezpieczeństwo, utrzymywalność, przenaszalność (flexibility), [w wersji 2023 także: safety].
Każde NFR: wartość + jednostka + warunki + sposób weryfikacji. ZŁE: "System ma być szybki". DOBRE: poniżej.
-->

| ID | Charakterystyka ISO 25010 | Wymaganie (mierzalne) | Sposób weryfikacji (cz. 2) | Priorytet |
|---|---|---|---|---|
| NFR-01 | Wydajność — czas odpowiedzi | [95% żądań wyszukiwania terminów obsłużonych w < 500 ms przy 100 równoczesnych użytkownikach] | [test obciążeniowy] | Must |
| NFR-02 | Bezpieczeństwo — poufność | [hasła przechowywane wyłącznie jako skrót Argon2id; komunikacja wyłącznie TLS 1.2+] | [przegląd konfiguracji] | Must |
| NFR-03 | Niezawodność — dostępność | [dostępność ≥ 99,5% w miesiącu, poza oknem serwisowym nd. 2:00–4:00] | [monitoring] | Should |
| NFR-04 | Użyteczność — dostępność cyfrowa | [interfejs zgodny z WCAG 2.1 na poziomie AA] | [audyt narzędziem + test manualny] | Must |
| NFR-05 | Utrzymywalność | [ ] | [ ] | |
| NFR-06 | Przenaszalność / kompatybilność | [np. obsługa 2 ostatnich wersji Chrome, Firefox, Edge, Safari] | [ ] | |
