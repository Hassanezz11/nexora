# 📱 NEXORA — Your Day in One Place

> A native, **offline-first** Android app that brings your day, tasks, habits and money together. Everything stays on your device.

![Android](https://img.shields.io/badge/Android-API%2026+-3DDC84?logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Room](https://img.shields.io/badge/Room-SQLite-4285F4)
![Material 3](https://img.shields.io/badge/Material-3-757575?logo=materialdesign&logoColor=white)
![Status](https://img.shields.io/badge/status-Phase%201%20complete-orange)

> **Status:** Phase 1 (foundation) is complete. The core architecture, database and shared building blocks are in place and tested. The four feature modules are being built next. See the [roadmap](#-roadmap).

<!-- Add mockups or screenshots once the UI exists.
![NEXORA](docs/preview.png) -->

## ✨ Features (MVP)

| Module | What it does |
|---|---|
| **Dashboard** | Today's overview: task and habit progress, finance summary, upcoming tasks, productivity indicator and quick actions. Updates automatically when data changes. |
| **Tasks & Daily Planner** | Create, edit, complete and reopen tasks with priority, category, status, due date, start time and reminders. Today, upcoming and overdue views, filters, sorting and weekly statistics. |
| **Habits Tracker** | Daily, weekday-based or every-N-days habits with optional daily targets. One-tap completion with undo, weekly calendar, monthly progress, current and best streaks. |
| **Finance Tracker** | Manual income and expense tracking in **MAD**, monthly and per-category budgets with alerts, balance, savings and reports. Amounts use exact integer arithmetic, never floating point. |

Planned after the MVP: Learning Tracker, AI assistant, cloud sync and multi-device support.

## 🧱 Tech stack

| | |
|---|---|
| Language | Java 17 |
| UI | XML Views + Material Design 3 |
| Architecture | MVVM + Repository pattern, single-activity navigation |
| Persistence | Room (SQLite), exported schemas and versioned migrations |
| Background work | WorkManager + AlarmManager (exact reminders with fallback) |
| Testing | JUnit 4, AndroidX Test, Espresso |
| Build | Android Gradle Plugin 9.5, Gradle 9.6, compileSdk / targetSdk 37, minSdk 26 |

## 🏗 Architecture

```mermaid
flowchart TD
    UI[UI: Fragment + XML] -- observes --> VM[ViewModel<br/>LiveData UiState]
    VM --> DOM[Domain rules<br/>pure Java, unit-tested]
    DOM --> REPO[Repository]
    REPO --> DAO[Room DAO]
    DAO --> DB[(SQLite)]
```

- **Feature packages** (`tasks`, `habits`, `finance`, `dashboard`, `settings`) are each split into `ui`, `domain` and `data`.
- **`core/`** holds shared infrastructure: the database, an injectable `Clock`, a `TodayLiveData` that rolls over at midnight, exact `Money` handling and executors.
- The **Dashboard reuses** the other modules' repositories and rules, so business logic is never duplicated.
- **Manual dependency injection** through `AppContainer`, with no DI framework.

The full design (use cases, package, class, database, sequence, state and activity diagrams) is in [`docs/NEXORA-UML-Diagrams.pdf`](docs/NEXORA-UML-Diagrams.pdf).

## 📁 Project structure

```
app/src/main/java/com/nexora/app/
├── NexoraApp.java        Application, creates the AppContainer
├── MainActivity.java
├── di/                   AppContainer (manual DI)
├── core/                 common, concurrency, database, money, time
└── feature/              tasks, habits, finance, dashboard, settings
app/schemas/              Exported Room schemas (used by migration tests)
docs/                     UML diagrams
```

## 🚀 Getting started

### Requirements

- JDK 21 with `JAVA_HOME` set
- Android SDK with platform API 37 and build-tools 37
- Android Studio (latest)

### Setup

```bash
git clone https://github.com/Hassanezz11/nexora.git
```

1. Open the project in Android Studio. It creates `local.properties` for you. Otherwise add `sdk.dir=<path to your Android SDK>`.
2. Let Gradle sync.

### Build and test

```bash
./gradlew :app:assembleDebug              # debug APK
./gradlew :app:testDebugUnitTest          # unit tests
./gradlew :app:connectedDebugAndroidTest  # instrumented tests (needs an emulator or device)
```

On Windows, use `gradlew.bat`.

**Current tests:** 25 unit tests (money arithmetic, parsing and formatting, clock and date rollover, result handling) and 2 instrumented tests (Room `UserProfileDao`).

## 🗺 Roadmap

| Phase | Scope | Status |
|---|---|---|
| 0 | Environment, repository, build verification | ✅ Done |
| 1 | Foundation: core classes, Room database v1, tests | ✅ Done |
| 2 | Design system and navigation shell | ⏳ Next |
| 3 | Tasks & Daily Planner, reminders | Planned |
| 4 | Habits Tracker, streaks | Planned |
| 5 | Finance Tracker, budgets, reports | Planned |
| 6 | Dashboard integration | Planned |
| 7 | Testing and quality assurance | Planned |
| 8 | Performance and security review | Planned |
| 9 | Release preparation | Planned |

## 📐 Conventions

- Java and XML layouts only, with no business logic in Activities or Fragments
- Money is stored as `long` minor units, and dates as epoch days
- "Today" always comes from the injected `Clock`
- Every Room schema change after a release needs a version bump, a migration and a migration test

## 🔒 Privacy

NEXORA works fully offline. The MVP requests no internet permission and keeps all personal, habit and financial data on the device.

## 👥 Authors

**Hassan Ezzouhir** — [GitHub](https://github.com/Hassanezz11)
<!-- Add your teammates here if this is a group project. -->
