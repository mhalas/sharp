# SHARP — Study Handbook for Aspiring & Rising Programmers

Kompendium wiedzy do przygotowania do rekrutacji na stanowisko .NET developera, z podziałem na poziomy junior / mid / senior.

## Struktura

```
docs/
  dotnet/        C#, CLR, GC, async/await, LINQ, kolekcje, DI, ASP.NET Core, EF Core
  programming/   OOP, SOLID, wzorce projektowe, algorytmy i struktury danych, architektura, system design
  databases/     SQL, indeksy, transakcje i poziomy izolacji, NoSQL, optymalizacja zapytań
  messaging/     RabbitMQ, Kafka, Azure Service Bus, MassTransit, outbox, saga, idempotencja
  docker/        obrazy, Dockerfile, compose, sieci, wolumeny, podstawy Kubernetes
  testing/       unit / integration / e2e, xUnit, mocking, TDD, Testcontainers
  cryptography/  hashowanie, szyfrowanie sym./asym., podpisy, TLS, JWT, przechowywanie haseł
  git/           Git, strategie branchowania, merge vs rebase, SemVer, CI/CD
  levels/        junior.md, mid.md, senior.md: ścieżki nauki według poziomu
  stylesheets/   levels.css: kolory i oznaczenia poziomów
templates/
  topic.md       szablon artykułu (poza docs/, więc nie trafia na stronę)
zensical.toml    konfiguracja strony, w tym nawigacja (nav)
```

- `docs/<kategoria>/index.md`: strona kategorii i plan tematów (checklista).
- `docs/<kategoria>/<slug>.md`: artykuł, slug w kebab-case (np. `async-await.md`).
- `docs/<kategoria>/questions.md`: pytania przekrojowe dla kategorii (opcjonalny).

## Poziomy

| Poziom | Pytanie przewodnie | Zakres |
|---|---|---|
| Junior | „Co to jest i jak tego użyć?” | definicje, podstawowe API, poprawne użycie, typowe przykłady |
| Mid | „Jak to działa i kiedy czego użyć?” | mechanizmy pod spodem, pułapki, porównania alternatyw, debugowanie |
| Senior | „Jakie są konsekwencje?” | internals, wydajność, skalowalność, trade-offy, decyzje architektoniczne, doświadczenie produkcyjne |

Każdy poziom buduje na poprzednim i go nie powtarza. Senior to głębia, a nie „więcej tego samego”.

## Konwencje treści

- **Język**: polski. Terminy techniczne zostają po angielsku, jeśli tak się ich używa w branży (garbage collector, dependency injection, race condition).
- **Kod**: C# dla aktualnej wersji LTS .NET. Funkcje zależne od wersji oznaczaj, np. „(C# 12+)”. Przykłady mają być krótkie (do ok. 30 linii), kompilowalne i idiomatyczne (file-scoped namespaces, nullable enabled). Przy pułapkach pokazuj wersję „❌ źle / ✅ dobrze”.
- **Szablon**: każdy artykuł zgodny z `templates/topic.md`, frontmatter obowiązkowy.
- **Pytania**: zwijane bloki `??? question "Pytanie?"` z odpowiedzią wciętą o 4 spacje, żeby można było się sprawdzać bez podglądania odpowiedzi.
- **Poziomy w treści**: nagłówki sekcji `## Junior { #junior .lvl-junior }` (analogicznie `mid`, `senior`). Plakietka w tekście: `<span class="lvl lvl-mid">Mid</span>`.
- **Linki**: relatywne linki markdown między artykułami (`../databases/indexes.md`).
- **Poprawność ponad kompletność**: nie zmyślaj. Fakt, którego nie da się potwierdzić (wersja, liczba, domyślne zachowanie), oznacz `> ⚠️ Do weryfikacji` albo sprawdź w oficjalnej dokumentacji (learn.microsoft.com, dokumentacja danego narzędzia).
- **Legacy**: przestarzałe podejścia (BinaryFormatter, MD5 do haseł, `Startup.cs`, .NET Framework-only) opisuj wyłącznie jako legacy, z nowoczesnym zamiennikiem.

## Strona (Zensical, GitHub Pages)

- Generator: [Zensical](https://zensical.org), wersja przypięta w `requirements.txt`.
- Podgląd lokalny: `.venv\Scripts\zensical serve` (http://localhost:8000). Przed commitem sprawdź, czy `zensical build --clean` przechodzi bez ostrzeżeń.
- **Nowy artykuł trzeba dopisać do `nav` w `zensical.toml`**, w sekcji swojej kategorii. Inaczej nie pojawi się w menu.
- Publikacja: push na `master` uruchamia `.github/workflows/docs.yml`.
- Wygląd: standardowy motyw Zensical. Własne style tylko w `docs/stylesheets/`.
