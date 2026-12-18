# Finanse Domowe

Aplikacja na Androida do prowadzenia budżetu domowego. Można w niej utworzyć kilka profili
domowników i kont, zapisywać przychody i wydatki, ustawiać cele oszczędnościowe oraz płatności
cykliczne. Na wykresach widać saldo w czasie i strukturę wydatków. Aplikacja pobiera też
aktualne kursy walut z API NBP.

Całość jest napisana w Kotlinie z Jetpack Compose, a dane są przechowywane lokalnie w bazie Room.

## Uruchomienie

Projekt można otworzyć w Android Studio i uruchomić na emulatorze lub telefonie.
Build z terminala:

```bash
./gradlew assembleDebug
```

## Architektura

Aplikacja ma architekturę MVVM. Ekrany w Compose (`ui/`, `MainActivity.kt`) czytają stan z `FinanceViewModel`,
a ten korzysta z `FinanceRepository`. Repozytorium opakowuje DAO z Rooma (`data/dao`, `data/entity`).
Transakcje cykliczne księguje w tle `RecurringTransactionWorker` (WorkManager). Kursy walut
przychodzą przez Retrofit z `api.nbp.pl` (`api/NbpApi.kt`).

Wykresy to MPAndroidChart osadzony w Compose przez `AndroidView`.

## Do poprawy

- Baza używa `fallbackToDestructiveMigration()`, więc zmiana schematu kasuje dane.
  Przed udostępnieniem aplikacji trzeba to zastąpić migracjami.
- `MainActivity.kt` i `Screens.kt` są zbyt duże. Ekrany należy rozdzielić na osobne pliki.
- Brakuje testów, przede wszystkim dla repozytorium i ViewModelu.

## Licencja

MIT
