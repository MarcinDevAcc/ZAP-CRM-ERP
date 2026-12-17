# 1. Karta Projektu i Uzasadnienie Biznesowe

## 1.1. Cel wdrożenia i korzyści biznesowe klienta

**Klient / odbiorca:** Dział Finansów i Rozliczeń oraz Dział IT średniego przedsiębiorstwa B2B (np. dystrybutor sprzętu i akcesoriów), osoba decyzyjna: Kierownik Finansowy (Sponsor).

**Problem (stan obecny):** Dane o kontrahentach i dokumentach rozliczeniowych są utrzymywane równolegle w systemie CRM (opieka handlowa, oferty) oraz w systemie ERP (fakturowanie, rozrachunki). Uzgadnianie rekordów odbywa się ręcznie lub za pomocą prostego skryptu wsadowego ETL bez interfejsu użytkownika. W sytuacji różnic w kwotach, duplikatów kontrahentów lub błędów połączenia z API pracownicy muszą analizować logi techniczne i poprawiać rekordy w arkuszach kalkulacyjnych. Skutkuje to opóźnieniami w zamykaniu okresów rozliczeniowych, brakiem śladu audytowego decyzji oraz ryzykiem błędnych sald klientów.

**Cel biznesowy:** Uruchomienie aplikacji webowej automatyzującej pobieranie, walidację oraz uzgadnianie danych między CRM i ERP z wydzieloną kolejką wyjątków i panelem ręcznej weryfikacji rozbieżności. System skróci czas obsługi niezgodności rozliczeniowych oraz wyeliminuje ręczne korekty poza rejestrem audytu.

**Mierniki sukcesu:**

| ID | Miernik | Wartość obecna | Wartość docelowa | Sposób pomiaru |
|---|---|---|---|---|
| CEL-01 | Średni czas obsługi jednej rozbieżności między CRM i ERP | ok. 45 min (założenie) | ≤ 10 min (założenie) | Raport z systemu na podstawie czasu między utworzeniem wyjątku a decyzją operatora, po 3 miesiącach |
| CEL-02 | Odsetek zduplikowanych kartotek kontrahentów wykrytych po zamknięciu miesiąca | ok. 4% (założenie) | ≤ 0,5% (założenie) | Zestawienie z sesji synchronizacji i audytu bazy docelowej, po 3 miesiącach |
| CEL-03 | Udział korekt posiadających pełny ślad audytowy (kto, kiedy, powód) | 0% (założenie) | 100% (założenie) | Weryfikacja tabeli logów audytowych względem liczby zamkniętych rozbieżności |

## 1.2. Identyfikacja interesariuszy

| ID | Interesariusz | Typ (wewn./zewn.) | Rola wobec systemu | Potrzeby / oczekiwania | Wpływ (N/Ś/W) | Zainteresowanie (N/Ś/W) |
|---|---|---|---|---|---|---|
| INT-01 | Kierownik Finansowy (Sponsor) | wewn. | Finansuje projekt, akceptuje odbiór | Wiarygodne dane rozliczeniowe, raporty postępu uzgodnień, zgodność z RODO | W | W |
| INT-02 | Specjalista ds. Rozliczeń | wewn. | Użytkownik końcowy (profil biznesowy) | Czytelna kolejka wyjątków, szybkie zatwierdzanie lub odrzucanie korekt z podaniem powodu | Ś | W |
| INT-03 | Audytor / Kontroler Finansowy | wewn. | Użytkownik końcowy (profil biznesowy, odczyt) | Niezmienny rejestr zmian i historii decyzji do celów kontroli wewnętrznej | Ś | Ś |
| INT-04 | Administrator Integracji | wewn. | Utrzymuje system, konfiguruje połączenia i uprawnienia | Zarządzanie kluczami API, harmonogramami synchronizacji, regułami mapowania i dostępem RBAC | W | Ś |
| INT-05 | Dostawca zewnętrznego systemu CRM / ERP | zewn. | Udostępnia API źródłowe i dokumentację | Stabilne kontrakty wymiany danych, limity zapytań (rate limiting), brak nadmiernego obciążenia API | Ś | N |
| INT-06 | Inspektor Ochrony Danych (IOD) | zewn. | Opiniuje przetwarzanie danych osobowych | Minimalizacja danych kontrahentów (B2B), właściwa retencja i zabezpieczenie logów (RODO) | Ś | Ś |

## 1.3. Zakres systemu

### In-Scope (co wchodzi w skład realizowanego projektu)

| ID | Moduł / obszar | Opis (1-2 zdania) |
|---|---|---|
| MOD-01 | Konektor ekstrakcji CRM i ERP | Pobieranie paczek danych kontrahentów oraz dokumentów rozliczeniowych z REST API systemów źródłowych oraz z plików CSV z obsługą ponowień po błędach sieciowych. |
| MOD-02 | Silnik walidacji i uzgadniania | Sprawdzanie poprawności schematu danych, wykrywanie duplikatów oraz identyfikacja różnic kwot i statusów według konfigurowalnych reguł mapowania. |
| MOD-03 | Kolejka wyjątków i panel decyzji | Interfejs webowy dla Specjalisty ds. Rozliczeń umożliwiający filtrowanie rozbieżności oraz ręczne zatwierdzanie lub odrzucanie korekt z wymaganym komentarzem. |
| MOD-04 | Rejestr audytu i raportowanie sesji | Zapis historii każdej sesji synchronizacji, wykrytych konfliktów oraz decyzji użytkowników w formie możliwej do odczytu przez Audytora. |
| MOD-05 | Administracja integracją i RBAC | Konfiguracja źródeł danych, harmonogramów zadań wsadowych, reguł dopasowania oraz zarządzanie kontami i rolami użytkowników. |

### Out-of-Scope (funkcjonalności świadomie wyłączone z realizacji)

| ID | Wyłączenie | Uzasadnienie |
|---|---|---|
| OUT-01 | Dwukierunkowy zapis zwrotny korekt do CRM i ERP | W wersji v1.0 system pełni rolę warstwy uzgadniania i raportowania (read-only wobec źródeł); zapis zwrotny zwiększa ryzyko uszkodzenia danych produkcyjnych i jest odłożony do v2.0. |
| OUT-02 | Dedykowana aplikacja mobilna | Panel obsługi rozbieżności jest przeznaczony do pracy biurowej na ekranach komputerowych; responsywny interfejs webowy wystarcza w v1.0. |
| OUT-03 | Obsługa Krajowego Systemu e-Faktur (KSeF) | Wysyłka i odbiór e-faktur XML są realizowane bezpośrednio przez system ERP; duplikowanie tej funkcji poza ERP jest nieuzasadnione. |
| OUT-04 | Automatyczne rozstrzyganie konfliktów modelami ML | W v1.0 wymagana jest pełna deterministyczność reguł i decyzja człowieka dla wyjątków kwotowych; modele ML wykraczają poza zakres projektu. |

### Założenia i ograniczenia

| ID | Rodzaj | Treść | Status |
|---|---|---|---|
| ZAL-01 | założenie | Wszystkie dane używane w dokumentacji i przyszłym środowisku testowym są fikcyjne lub zanonimizowane. | potwierdzone |
| ZAL-02 | założenie | Systemy źródłowe CRM i ERP udostępniają REST API z autoryzacją tokenową oraz umożliwiają awaryjny eksport CSV. | do potwierdzenia z Zamawiającym (Issue #2) |
| OGR-01 | ograniczenie | Przetwarzanie i kopie zapasowe danych osobowych odbywają się wyłącznie w regionie Unii Europejskiej (zgodność z RODO). | potwierdzone |
| OGR-02 | ograniczenie | W semestrze zimowym (cz. 1 przedmiotu) powstaje wyłącznie kompletna dokumentacja projektowa w Markdown i diagramy Mermaid, bez implementacji kodu aplikacji. | potwierdzone |

### Ryzyka projektowe

| ID | Ryzyko | Prawdopodobieństwo (N/Ś/W) | Wpływ (N/Ś/W) | Reakcja | Właściciel |
|---|---|---|---|---|---|
| R-01 | Niedostępność lub zmiana schematu API po stronie CRM/ERP | Ś | W | Idempotentne ponowienia z wykładniczym wycofaniem (backoff), walidacja schematu przed zapisem, awaryjny import CSV | Marcin Wójtowicz |
| R-02 | Niezgodność danych wejściowych powodująca lawinowe błędy w kolejce wyjątków | W | Ś | Konfigurowalne progi tolerancji kwotowej, kwarantanna błędnych paczek i limit alertów dla Administratora | Marcin Wójtowicz |
| R-03 | Brak potwierdzenia zakresu indywidualnego i opóźnienia po nieobecności na zjazdach 1-2 | W | W | Jawna dokumentacja odstępstw w repozytorium, priorytetowe zamknięcie bramki v0.5 i terminowe oddanie v0.9 (28.01.2027) | Marcin Wójtowicz |

## 1.4. Skład zespołu projektowego i macierz odpowiedzialności (RACI)

| Imię i nazwisko | Rola wiodąca | Login GitHub | Zastępstwo |
|---|---|---|---|
| Marcin Wójtowicz | Realizacja indywidualna (PM / Analityk Biznesowy / Architekt Systemu / Projektant Danych i Bezpieczeństwa / QA) | @MarcinDevAcc | brak (projekt jednoosobowy) |

**Macierz RACI** - R: wykonuje · A: odpowiada (dokładnie jedno w wierszu) · C: konsultowany · I: informowany

| Zadanie / produkt | Marcin Wójtowicz |
|---|:-:|
| Rozdz. 1 - Karta projektu | A/R |
| Rozdz. 2 - Wymagania (FR) | A/R |
| Rozdz. 2 - Wymagania (NFR) | A/R |
| Rozdz. 2 - Diagramy procesów | A/R |
| Rozdz. 3 - Architektura i ADR | A/R |
| Rozdz. 4 - ERD i słownik danych | A/R |
| Rozdz. 4 - Sekwencje i API | A/R |
| Rozdz. 5 - Bezpieczeństwo i eksploatacja | A/R |
| Rozdz. 6 - Macierz śledzenia | A/R |
| Integracja dokumentu i PDF | A/R |
| Harmonogram, Issues, kontakt z Zamawiającym | A/R |
| Prezentacja i obrona | A/R |

**Zasady współpracy zespołu:** Projekt realizowany jest indywidualnie na bazie repozytorium `ZAP-CRM-ERP` (uwaga: odstępstwo od wymogu 2 recenzji cudzych PR oraz notatek ze spotkań zespołu wynika z jednoosobowego trybu pracy; gałąź `main` pozostaje chroniona z `0 approvals`, ponieważ GitHub blokuje samodzielne zatwierdzanie własnego PR). Zadania śledzone są przez GitHub Issues z etykietami rozdziałów i Milestones (`v0.5 - Zjazd 2`, `v0.9 - Zjazd 3`, `v1.0 - Odbiór`). Wszystkie zmiany trafiają na `main` z gałęzi roboczych (`feature/...`) przez Pull Request z opisem `Closes #n` oraz metodą `Squash and merge`.