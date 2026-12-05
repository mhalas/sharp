# SHARP

**Study Handbook for Aspiring & Rising Programmers**: kompendium wiedzy .NET do przygotowania do rekrutacji, z podziałem na poziomy **junior / mid / senior**.

📖 **Strona:** https://mhalas.github.io/sharp/

Zakres: .NET, programowanie, bazy danych, message brokery, Docker, testowanie, kryptografia, Git i wersjonowanie.

## Lokalny podgląd

Wymaga Pythona 3.10+.

```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\zensical serve
```

Strona będzie dostępna pod http://localhost:8000. Po zapisaniu pliku odświeża się sama.

## Publikacja

Każdy push na `master` buduje stronę i publikuje ją na GitHub Pages (`.github/workflows/docs.yml`).
