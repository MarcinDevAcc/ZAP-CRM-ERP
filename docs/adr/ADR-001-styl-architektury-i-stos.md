### ADR-001: Styl architektury monolitu modularnego i stos aplikacji webowej

| Pole | Wartość |
| :--- | :--- |
| **Status** | przyjęta |
| **Data** | 2026-12-21 |
| **Autor** | Marcin Wójtowicz (`@MarcinDevAcc`) |
| **Recenzent** | brak (realizacja jednoosobowa) |
| **Powiązane wymagania** | MOD-01..MOD-05, FR-01..FR-12, NFR-01, NFR-02, NFR-03, NFR-06, NFR-07, NFR-08, OUT-02, OGR-01, OGR-02, ZAL-01 |

#### Kontekst

System `ZAP-CRM-ERP` realizuje pięć spójnych modułów (`MOD-01..MOD-05`): ekstrakcję danych z CRM/ERP, silnik walidacji i uzgadniania, kolejkę wyjątków z panelem decyzji, niezmienny rejestr audytu oraz panel administracji i RBAC. Oczekiwana skala w wersji v1.0 wynosi 30 równoczesnych użytkowników (`NFR-01`, `p95 < 500 ms` dla 100 000 rekordów) oraz przetwarzanie partii 10 000 rekordów w czasie do 5 min (`NFR-02`). Aplikacja nie wymaga dedykowanej aplikacji mobilnej (`OUT-02`), musi zapewniać dostępność WCAG 2.1 AA (`NFR-06`), komunikację przez TLS 1.2+ (`NFR-03`), ujednolicone błędy REST API zgodne z `RFC 9457` (`NFR-07`) oraz uruchamianie przez Docker Compose bez ręcznej konfiguracji zależności systemowych (`NFR-08`). W cz. 1 przedmiotu powstaje wyłącznie dokumentacja (`OGR-02`), a implementacja w cz. 2 będzie prowadzona w języku Python (na bazie założeń dotychczasowego prototypu ETL) przy ograniczonym czasie pojedynczego wykonawcy.

Na dzień 2026-12-21 gałąź `Python 3.13` (wydanie poprawkowe `3.13.18`, wsparcie bezpieczeństwa do października 2029 zgodnie z PEP 719) zapewnia szeroką zgodność pakietów przy dostępnych już nowszych liniach `3.14` i `3.15`. `FastAPI` udostępnia wydanie `0.168.3`, `Jinja2` wersję `3.1.6`, a `Caddy` gałąź `2.11` (`2.11.9`). W przypadku `htmx` linia `2.x` pozostaje domyślnym stabilnym tagiem `latest` w npm, podczas gdy `htmx 4.0.0` (z 2026-08-28) jest utrzymywany pod tagiem `next` i wprowadza zmiany niekompatybilne (jawne dziedziczenie atrybutów i przepisanie na `fetch()`).

#### Rozważane warianty

| Kryterium | Wariant A: Monolit modularny (Python 3.13 + FastAPI + Jinja2 + htmx 2.x + Caddy) | Wariant B: Monolit modularny (Django + Django REST Framework) | Wariant C: Mikroserwisy + osobny frontend SPA (React/TypeScript) |
| :--- | :--- | :--- | :--- |
| Zgodność z `NFR-01` i `NFR-02` | Wysoka; bezpośrednie wywołania wewnątrz procesu bez narzutu sieciowego między modułami | Wysoka; podobne osiągi, nieco większy narzut warstwy serializatorów DRF | Wysoka przy skali poziomej, lecz zbędny narzut HTTP/gRPC dla 30 użytkowników |
| Zgodność z `NFR-06` i `NFR-07` | Prosty semantyczny HTML (WCAG 2.1 AA), natywne OpenAPI 3 i Pydantic v2 dla błędów `RFC 9457` | Wymaga osobnej konfiguracji DRF (lub rozszerzeń) pod OpenAPI 3 i spójne błędy `RFC 9457` | Wysoka kontrola nad UI, ale duplikacja walidacji i schematów między backendem i SPA |
| Zgodność z `NFR-08` i `NFR-03` | Niski ślad w Docker Compose (Caddy z automatycznym TLS 1.2+, web, worker, db) | Zbliżona złożoność kontenerów, więcej wbudowanych komponentów do konfiguracji | Wiele kontenerów, osobny build Node/Vite, konfiguracja CORS i routingu API |
| Koszt / licencja | Open source (MIT / BSD / Apache-2.0), brak opłat licencyjnych | Open source (BSD), brak opłat licencyjnych | Open source, ale istotnie wyższy koszt infrastruktury i CI/CD |
| Kompetencje zespołu | Jeden język (Python) dla API, widoków HTML, logiki ETL i testów pytest | Jeden język (Python), ale konieczność opanowania konwencji Django ORM i DRF | Wymaga utrzymania dwóch ekosystemów (Python oraz TypeScript/React/Node) |
| Złożoność utrzymania | Niska; brak osobnego procesu budowania frontendu i brokerów zdarzeń | Średnia; gotowy panel admina i auth przyspieszają CRUD, ale utrudniają rozdzielenie z REST API | Wysoka; rozproszone śledzenie błędów, wersjonowanie kontraktów i wdrożeń między usługami |

#### Decyzja

Wybieramy **Wariant A: monolit modularny w Pythonie 3.13 oparty na FastAPI, szablonach serwerowych Jinja2, bibliotece htmx 2.x oraz serwerze reverse proxy Caddy w Docker Compose**.

Rozwiązanie łączy jeden kod źródłowy i spójny język programowania z pełnym wsparciem dla kontraktów REST API (`OpenAPI 3`, Pydantic v2, globalny handler wyjątków zwracający `RFC 9457` zgodnie z `NFR-07`). Rezygnacja z mikroserwisów oraz osobnego frontendu SPA eliminuje drugi proces budowania, CORS i złożoność sieciową przy zachowaniu pełnej obsługi dynamicznego filtrowania kolejki (`FR-05`) za pomocą fragmentów HTML przez `htmx 2.x`. `Caddy 2.11` zamyka warstwę wejściową z automatyczną obsługą TLS 1.2+ (`NFR-03`) i nagłówków bezpieczeństwa. Wybór stabilnej linii `htmx 2.x` ogranicza ryzyko problemów z kompatybilnością podczas implementacji w cz. 2 projektu; ewentualną migrację do `htmx 4.x` odkłada się poza wersję v1.0.

#### Konsekwencje

* **Pozytywne:**
  * Minimalny stos do uruchomienia w Docker Compose (`NFR-08`) i testowania w jednym potoku CI (`>= 70%` pokrycia `MOD-02` i `FR-10`, `NFR-07`).
  * Jedna warstwa walidacji (Pydantic v2) oraz jeden język dla modułów webowych, logiki uzgadniania i procesu wsadowego.
  * Łatwiejsze zachowanie semantycznego kodu HTML i nawigacji klawiaturą wymaganych przez WCAG 2.1 AA (`NFR-06`).
* **Negatywne / koszty:**
  * W przeciwieństwie do Django FastAPI nie dostarcza gotowego panelu administratora, sesji ani ochrony CSRF; te mechanizmy trzeba zaimplementować i przetestować jawnie (szczegóły w `ADR-003`).
  * Przy rozbudowie aplikacji o złożony interfejs graficzny (np. interaktywne wykresy czasu rzeczywistego lub tryb offline) `Jinja2 + htmx` może okazać się mniej wygodne niż dedykowany frontend SPA.
  * Wybór `Python 3.13` zamiast `3.14`/`3.15` oznacza konieczność zaplanowania aktualizacji środowiska wykonawczego przed końcem wsparcia bezpieczeństwa w październiku 2029.
* **Ryzyka i działania łagodzące:**
  * *Ryzyko zatarcia granic między modułami `MOD-01..MOD-05` (powstanie „kuli błota”):* wymuszenie osobnych pakietów Python (`connectors`, `reconciliation`, `exceptions_ui`, `audit`, `admin_auth`) z jasno wydzieloną warstwą serwisową i testem importów w CI.
  * *Ryzyko przestoju przy pojedynczej awarii procesu aplikacji:* bezstanowa warstwa webowa (stan sesji w bazie zgodnie z `ADR-003`), endpoint `/healthz` i automatyczny restart kontenera w Docker Compose.