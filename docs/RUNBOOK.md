# RUNBOOK — operacje i awarie

Ten repo nie hostuje niczego — jest dokumentacją. "Awaria" tutaj oznacza awarię PLATFORMY
(system wewnętrzny MAS Group), nie tego repo. To repo samo w sobie nie może "spaść".

## Podstawy
- Produkcja: system wewnętrzny, bez publicznego adresu (od 2026-12)
- Kod aplikacji: osobne repo [`maskalkulator`](https://github.com/kamiljan11/maskalkulator) (patrz README → Source)
- Ten repo: github.com/kamiljan11/mas-group (tylko dokumentacja)
- Sekrety: nie dotyczy tego repo (brak kodu, brak env)

## Deploy
Nie dotyczy tego repo. Deploy platformy opisany (jeśli w ogóle) w `maskalkulator`.

## Healthcheck
Z zewnątrz nie ma czego wywołać. Stan platformy sprawdza jej właściciel od środka.

## Typowe awarie
| Objaw | Pierwszy krok |
|---|---|
| Platforma nie odpowiada | Sprawdz hosting platformy — poza tym repo. Zacznij od `maskalkulator`. |
| Ktoś pyta o kod/logikę cenową/prowizje | Nie tutaj — skieruj do `maskalkulator`, sprawdź czy ma dostęp |

## Kontakty
- Właściciel: Kamil Jan, mountainallservice@gmail.com
