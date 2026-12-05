---
title: Start
hide:
  - navigation
---

# SHARP

**Study Handbook for Aspiring & Rising Programmers**: kompendium wiedzy .NET do przygotowania do rekrutacji.

Każdy temat jest opisany na trzech poziomach. Możesz czytać po kategoriach albo przejść całą ścieżkę jednego poziomu.

| Poziom | Pytanie przewodnie |
|---|---|
| <span class="lvl lvl-junior">Junior</span> | Co to jest i jak tego użyć? |
| <span class="lvl lvl-mid">Mid</span> | Jak to działa i kiedy czego użyć? |
| <span class="lvl lvl-senior">Senior</span> | Jakie są konsekwencje? |

## Kategorie

- [.NET](dotnet/index.md): C#, CLR, GC, async/await, LINQ, ASP.NET Core, EF Core
- [Programowanie](programming/index.md): OOP, SOLID, wzorce, algorytmy, architektura
- [Bazy danych](databases/index.md): SQL, indeksy, transakcje, NoSQL
- [Message brokery](messaging/index.md): RabbitMQ, Kafka, outbox, saga
- [Docker](docker/index.md): obrazy, Dockerfile, Compose, Kubernetes
- [Testowanie](testing/index.md): unit, integration, mocking, TDD
- [Kryptografia](cryptography/index.md): hashowanie, szyfrowanie, TLS, JWT
- [Git i wersjonowanie](git/index.md): branching, merge vs rebase, SemVer, CI/CD

## Jak się uczyć

Każdy artykuł kończy się pytaniami rekrutacyjnymi. Najpierw spróbuj odpowiedzieć sam, a dopiero potem rozwiń odpowiedź:

??? question "Przykład: czym różni się `class` od `struct` w C#?"

    `class` to typ referencyjny, a `struct` to typ wartościowy. Przypisanie struktury kopiuje jej zawartość, a przypisanie klasy kopiuje tylko referencję do tego samego obiektu.
