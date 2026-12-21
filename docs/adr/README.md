### Rejestr decyzji architektonicznych (ADR)

ADR (*Architecture Decision Record*) to krótki zapis jednej istotnej decyzji projektowej: kontekstu, rozważanych wariantów, wyboru i konsekwencji. Minimum w projekcie to **3 ADR**.

**Nowy ADR:** skopiuj [ADR-000-szablon.md](ADR-000-szablon.md) jako `ADR-NNN-krotki-opis.md`, uzupełnij go, dopisz wiersz poniżej i zgłoś PR z etykietą `adr`.

| ID | Tytuł | Status | Data | Powiązane wymagania |
| :--- | :--- | :---: | :---: | :--- |
| [ADR-001](ADR-001-styl-architektury-i-stos.md) | Styl architektury monolitu modularnego i stos aplikacji webowej | przyjęta | 2026-12-21 | MOD-01..MOD-05, FR-01..FR-12, NFR-01, NFR-02, NFR-03, NFR-06, NFR-07, NFR-08, OUT-02, OGR-01, OGR-02, ZAL-01 |
| [ADR-002](ADR-002-relacyjna-baza-danych.md) | Relacyjna baza danych PostgreSQL z archiwizacją WAL | przyjęta | 2026-12-21 | FR-03, FR-04, FR-06, FR-07, NFR-01, NFR-02, NFR-03, NFR-04, NFR-05, OGR-01, CEL-02, CEL-03 |
| [ADR-003](ADR-003-uwierzytelnianie-i-rbac.md) | Uwierzytelnianie sesyjne w bazie danych, Argon2id i model RBAC | przyjęta | 2026-12-21 | ACT-01..ACT-04, FR-06, FR-07, FR-10, GWT-14, GWT-17..GWT-19, NFR-03, NFR-04, NFR-07, OGR-01, ZAL-02 |
| [ADR-004](ADR-004-przetwarzanie-wsadowe-i-ekstrakcja.md) | Przetwarzanie wsadowe w osobnym procesie roboczym, odczyt HTTP read-only i awaryjny import CSV | przyjęta | 2026-12-21 | MOD-01, MOD-02, MOD-04, MOD-05, PROC-01, FR-01..FR-04, FR-09, FR-12, GWT-01..GWT-09, NFR-01..NFR-04, NFR-08, OUT-01, OUT-04, ZAL-02 |