### ADR-003: Uwierzytelnianie sesyjne w bazie danych, Argon2id i model RBAC

| Pole | Wartość |
| :--- | :--- |
| **Status** | przyjęta |
| **Data** | 2026-12-21 |
| **Autor** | Marcin Wójtowicz (`@MarcinDevAcc`) |
| **Recenzent** | brak (realizacja jednoosobowa) |
| **Powiązane wymagania** | ACT-01, ACT-02, ACT-03, ACT-04, FR-06, FR-07, FR-10, GWT-14, GWT-17, GWT-18, GWT-19, NFR-03, NFR-04, NFR-07, OGR-01, ZAL-02 |

#### Kontekst

System definiuje trzy role użytkowników ludzkich (`ACT-01` Specjalista ds. Rozliczeń, `ACT-02` Audytor / Kontroler Finansowy, `ACT-03` Administrator Integracji) z rozłączną macierzą uprawnień opisaną w sekcji `2.1`, w tym ograniczeniem odczytu audytu dla `ACT-01` wyłącznie do wpisów własnych (`FR-07`). Zapis poza uprawnieniami musi być blokowany kodem `HTTP 403` (`GWT-14`, `GWT-19`) i rejestrowany w audycie. Wymaganie `NFR-03` nakazuje przechowywanie haseł wyłącznie jako skrótów `Argon2id`, przesyłanie ruchu przez `TLS 1.2+` oraz przekazywanie tokenów zewnętrznych (`ACT-04`, `ZAL-02`) wyłącznie zmiennymi środowiskowymi bez sekretów w repozytorium.

Wpis „OpenID Connect + JWT” w szablonowym pliku `docs/adr/README.md` stanowi wyłącznie przykład. W środowisku 30 równoczesnych użytkowników (`NFR-01`) bez wymogu integracji z korporacyjnym SSO utrzymanie osobnego serwera tożsamości albo złożonej rotacji tokenów JWT podniosłoby koszt realizacji w cz. 2 projektu. Oficjalna dokumentacja `FastAPI` rekomenduje pakiet `pwdlib` z dodatkiem `argon2` (`pwdlib[argon2]`, wydanie `0.4.2` z 2026-11-15) do bezpiecznego wyliczania skrótów `Argon2id`.

#### Rozważane warianty

| Kryterium | Wariant A: Sesje serwerowe w PostgreSQL + `Argon2id` (`pwdlib`) + jawny RBAC + CSRF | Wariant B: Tokeny JWT (`access` + `refresh`) w backendzie FastAPI | Wariant C: Zewnętrzny serwer OpenID Connect (np. Keycloak) |
| :--- | :--- | :--- | :--- |
| Zgodność z `NFR-03` i `FR-10` | Wysoka; natychmiastowe unieważnienie sesji przy wylogowaniu lub odebraniu roli przez `ACT-03` | Wymaga czarnej listy unieważnionych tokenów albo krótkiego TTL i logiki `refresh token` | Wysoka; pełne wsparcie OIDC, MFA i federacji tożsamości |
| Zgodność z modelem `Jinja2 + htmx` (`ADR-001`) | Naturalna obsługa ciasteczkiem `HttpOnly`, `Secure`, `SameSite=Lax` bez przechowywania tokenów w `localStorage` | Konieczność ręcznego zarządzania odświeżaniem tokenu w ciasteczkach lub nagłówkach żądań `htmx` | Wymaga przekierowań OAuth2/PKCE, synchronizacji ról z realm i osobnego kontenera |
| Zgodność z `NFR-08` (Docker Compose) | Brak dodatkowych kontenerów (wykorzystuje istniejącą bazę `PostgreSQL`) | Brak dodatkowych kontenerów | Dodatkowy kontener Keycloak i własna baza/schemat konfiguracyjny (duży narzut RAM) |
| Koszt / licencja | Open source (MIT), brak dodatkowych usług | Open source, brak dodatkowych usług | Open source (Apache-2.0), wyższy koszt zasobów serwera i konfiguracji w UE (`OGR-01`) |
| Złożoność utrzymania | Niska; prosta tabela sesji, kontrola ról w zależnościach `Depends` i testy `pytest` (`NFR-07`) | Średnia; obsługa rotacji kluczy, wygasania `refresh` i odwoływania sesji | Wysoka; aktualizacje Keycloak, zarządzanie realmami, backup konfiguracji IdP |

#### Decyzja

Wybieramy **Wariant A: uwierzytelnianie oparte na sesjach serwerowych przechowywanych w PostgreSQL (losowy identyfikator sesji w ciasteczku `HttpOnly`, `Secure`, `SameSite=Lax`), skrótach haseł `Argon2id` obliczanych przez `pwdlib[argon2]`, jawnym mechanizmie RBAC w zależnościach FastAPI (`Depends`) oraz tokenach ochrony CSRF**.

Przy trzech rolach wewnętrznych i braku wymagania logowania SSO sesje serwerowe są prostsze, bezpieczniejsze dla widoków `Jinja2 + htmx` i dają natychmiastowy efekt zmiany uprawnień lub blokady konta przez `ACT-03` (`FR-10`). Tokeny API dla systemów zewnętrznych `ACT-04` (`ZAL-02`) nie służą do logowania użytkowników aplikacji; są przekazywane wyłącznie w zmiennych środowiskowych procesu `worker` (`ADR-004`, `NFR-03`). Jeśli w przyszłej wersji v2.0 pojawi się wymóg integracji z firmowym katalogiem Entra ID lub LDAP, warstwa zależności `Depends` pozwoli podmienić źródło tożsamości na OIDC bez przebudowy logiki domenowej.

#### Konsekwencje

* **Pozytywne:**
  * Natychmiastowa rewokacja dostępu po wylogowaniu, dezaktywacji konta lub zmianie roli (`FR-10`).
  * Brak ekspozycji tokenów JWT w `localStorage` i mniejsze ryzyko błędów związanych z ich odświeżaniem oraz rotacją kluczy podpisujących.
  * Łatwe pokrycie testami integracyjnymi macierzy `ACT-01..ACT-03`, w tym przypadków `HTTP 403` (`GWT-14`, `GWT-19`), `HTTP 405` (`GWT-17`) i filtra własnych wpisów audytu (`NFR-07`).
* **Negatywne / koszty:**
  * Każde uwierzytelnione żądanie wykonuje lekki odczyt tabeli sesji w PostgreSQL (pomijalny koszt przy 30 użytkownikach z `NFR-01`).
  * Konieczność samodzielnego wdrożenia i przetestowania ochrony CSRF (token synchronizatora dla żądań modyfikujących `POST`/`PUT`/`DELETE`), limitu prób logowania oraz rotacji identyfikatora sesji po zalogowaniu.
  * Brak wbudowanego SSO i MFA po stronie serwera tożsamości w v1.0 (wymaganie opcjonalne poza bieżącym zakresem `v0.5`).
* **Ryzyka i działania łagodzące:**
  * *Ryzyko przejęcia sesji lub ataku CSRF:* wymuszenie flag `HttpOnly`, `Secure` (przez HTTPS na Caddy), `SameSite=Lax`, generowanie nowego kryptograficznie bezpiecznego ID sesji po zalogowaniu (ochrona przed *session fixation*) oraz obowiązkowy nagłówek/pole tokenu CSRF dla operacji zmieniających stan.
  * *Ryzyko ataku siłowego (brute force) na formularz logowania:* opóźnienie lub czasowa blokada po serii nieudanych prób z zapisem zdarzenia w rejestrze audytu.
  * *Ryzyko nadmiernego rozrostu tabeli sesji:* krótki czas bezczynności sesji (np. 30 min) oraz cykliczne usuwanie wygasłych wpisów przez proces `worker` (`ADR-004`).