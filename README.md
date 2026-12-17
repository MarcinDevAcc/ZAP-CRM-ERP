# ZAP-CRM-ERP: System Uzgadniania Danych i Rozliczeń CRM i ERP

> Dokumentacja projektowa realizowana w ramach przedmiotu **Zaawansowany projekt zespołowy cz. 1** (semestr zimowy 2026/2027, prowadzący: mgr Wojciech Moniuszko).

## Opis projektu
System webowy automatyzujący pobieranie, walidację oraz uzgadnianie rekordów kontrahentów i dokumentów rozliczeniowych pomiędzy systemem CRM a systemem ERP. Rozwiązanie obejmuje kolejkę wyjątków, panel ręcznej akceptacji rozbieżności przez operatora oraz rejestr audytu zmian.

## Zespół

| Nr | Imię i nazwisko | Login GitHub | Rola w projekcie | Zakres odpowiedzialności |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Marcin Wójtowicz | `MarcinDevAcc` | Realizacja indywidualna (PM / BA / Architekt / Dane / QA) | Rozdziały 1-6 dokumentacji projektowej (zakres dostosowany indywidualnie) |

## Struktura dokumentacji
- `docs/00_zwarty_dokument.md`: plik główny scalający dokumentację do eksportu PDF
- `docs/01_karta_projektu.md`: karta projektu, cele, zakres MVP i rejestr ryzyk
- `docs/02_wymagania.md`: aktorzy, procesy, wymagania funkcjonalne (FR) i niefunkcjonalne (NFR)
- `docs/03_architektura.md`: diagramy C4, stos technologiczny i odwołania do ADR
- `docs/04_dane_i_logika.md`: model ERD, słownik danych, diagramy sekwencji i API
- `docs/05_bezpieczenstwo_eksploatacja.md`: uwierzytelnianie, RBAC, RODO, infrastruktura i RTO/RPO
- `docs/06_macierz_sledzenia.md`: macierz śledzenia wymagań
- `docs/adr/`: rekordy decyzji architektonicznych (ADR)
- `docs/diagramy/`: źródła diagramów (Mermaid / draw.io)
- `docs/zalaczniki/`: dokumenty uzupełniające