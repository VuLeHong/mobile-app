# Path of the Lotus Mind

> A gamified focus and cultivation app that turns focused work into character progression.

## Overview

**Path of the Lotus Mind** is an Android focus application inspired by cultivation systems in fantasy games.

Instead of treating productivity as a standalone timer, the app transforms each completed focus session into progress within a cultivation journey. Users earn EXP, collect Qi Orbs, track their focus history, and advance through different cultivation realms.

The application combines:

- Focus sessions
- Gamified character progression
- EXP and realm advancement
- Randomized Qi Orb rewards
- Inventory management
- Session history tracking
- Realm breakthrough requirements

## Core Concept

The user follows a simple progression loop:

1. Create a focus session.
2. Stay focused until the timer finishes.
3. Receive EXP and Qi Orb rewards.
4. Accumulate resources and meet realm requirements.
5. Break through to the next cultivation realm.

Stopping a session early triggers a penalty based on the current realm and previous focus activity.

## Features

### 1. Character Creation

- Users create a character by entering a username.
- The character is stored locally.
- The character has EXP, a current realm, and a meditation state.

### 2. Focus Sessions

- Users select a focus duration using hours and minutes.
- The maximum selectable duration is 5 hours.
- The minimum duration is 1 minute.
- During an active session:
  - The character changes to a meditation pose.
  - A countdown timer is displayed.
  - The screen remains active.
  - The user can stop the session early.

### 3. EXP and Rewards

Completed sessions update the character's EXP.

Successful sessions can also generate Qi Orbs through a realm-based random reward system. The obtained orbs are added to the local inventory.

> Note: The current implementation calculates session EXP from elapsed time in the session completion use case. The exact reward and penalty behavior is defined in the source code.

### 4. Cultivation Realms

The app contains five cultivation realms:

| Realm | Required EXP |
|---|---:|
| Qi Condensation | 0 |
| Foundation Building | 3,000 |
| Core Formation | 9,000 |
| Nascent Soul | 16,200 |
| Spirit Transformation | 28,200 |

Each realm defines:

- Realm name and description
- EXP requirement
- Qi Orb requirements for the next realm
- Qi Orb drop pool
- Aura symbol
- Aura effect displayed around the character
- Background and visual progression assets

### 5. Realm Breakthrough

Users can open the Realm screen to view:

- The next available realm
- Required EXP
- Required Qi Orbs
- Current resource progress
- Qi Orb drop rates for the current realm
- Whether the character can break through

A breakthrough is allowed only when all required EXP and Qi Orb conditions are satisfied.

When the breakthrough succeeds:

- Required Qi Orbs are consumed.
- The character's realm is updated.
- The character retains the current EXP.
- The next realm becomes available.

### 6. Inventory

The Inventory screen displays collected Qi Orbs and their quantities.

Supported orb types include:

- Yellow Orb
- Green Orb
- Blue Orb
- Purple Orb
- Red Orb

The inventory is stored locally and is used when checking and completing realm breakthrough requirements.

### 7. Focus History

The application records completed focus sessions, including:

- Start time
- End time
- Target duration
- Actual duration
- EXP change
- Success or failure status
- Realm at the start of the session

The History screen presents recorded sessions in a user-friendly format.

## Cultivation Progression

The current realm configuration is:

| Realm | EXP Requirement | Requirements for Next Realm |
|---|---:|---|
| Qi Condensation | 0 | 3,000 EXP + 5 Yellow Orbs |
| Foundation Building | 3,000 | 9,000 EXP + 7 Yellow Orbs + 5 Green Orbs |
| Core Formation | 9,000 | 16,200 EXP + 3 Blue Orbs + 7 Green Orbs |
| Nascent Soul | 16,200 | 28,200 EXP + 3 Purple Orbs + 6 Blue Orbs + 10 Green Orbs |
| Spirit Transformation | 28,200 | Final configured realm |

## Technology Stack

The project is an Android application built with Kotlin.

| Area | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose |
| Navigation | Navigation Compose |
| Local database | Room |
| Architecture | MVVM-oriented architecture |
| Dependency injection | Hilt |
| State management | Kotlin Coroutines and StateFlow |
| Persistence | Local SQLite database through Room |

## Architecture

The application separates UI, presentation logic, domain rules, and data access.

```text
                    ┌─────────────────────┐
                    │    Jetpack Compose  │
                    │         UI          │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │     ViewModel       │
                    │   MainViewModel     │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │      Use Cases      │
                    │ CompleteSession     │
                    │ Breakthrough        │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │    Repositories     │
                    │ Character           │
                    │ Inventory           │
                    │ Session             │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │       Room          │
                    │   Local Database    │
                    └─────────────────────┘
```

### Main Components

#### UI Layer

The UI is implemented with Jetpack Compose.

Main screens include:

- `WelcomeScreen`
- `MainScreen`
- `TimerScreen`
- `HistoryScreen`
- `InventoryScreen`
- `RealmBreakScreen`

#### Presentation Layer

`MainViewModel` coordinates UI state and user actions.

It exposes state such as:

- Character information
- Session duration
- Session start time
- EXP progress
- Rewards
- Inventory
- History
- Breakthrough information

#### Domain Layer

The domain layer contains game rules and business logic.

Important components include:

- `RealmConfig`
- `OrbType`
- `OrbRequirement`
- `BreakthroughInfo`
- `SessionResult`
- `CompleteSessionUseCase`
- `BreakthroughUseCase`

#### Data Layer

The data layer manages local persistence using Room.

Main entities:

- `CharacterEntity`
- `SessionEntity`
- `InventoryItemEntity`

Main repositories:

- `CharacterRepository`
- `InventoryRepository`
- `SessionRepository`

## Project Structure

The project follows a package structure similar to:

```text
app/
└── src/
    └── main/
        ├── java/com/example/lab1/
        │   ├── data/
        │   │   ├── local/
        │   │   │   ├── dao/
        │   │   │   ├── entity/
        │   │   │   └── AppDatabase.kt
        │   │   └── repository/
        │   │
        │   ├── domain/
        │   │   ├── rules/
        │   │   └── usecase/
        │   │
        │   └── ui/
        │       ├── navigation/
        │       └── screen/
        │           ├── main/
        │           ├── timer/
        │           ├── history/
        │           ├── inventory/
        │           ├── realmbreak/
        │           └── welcome/
        │
        └── res/
            ├── drawable/
            ├── font/
            └── ...
```

## Application Flow

### First Launch

```text
Open application
       │
       ▼
Enter username
       │
       ▼
Create character
       │
       ▼
Main screen
```

### Focus Session

```text
Main screen
       │
       ▼
Select focus duration
       │
       ▼
Start session
       │
       ▼
Character enters meditation state
       │
       ▼
Countdown timer
       │
       ├── Timer completed
       │       ▼
       │   EXP and orb rewards
       │
       └── User stops early
               ▼
           Apply penalty
       │
       ▼
Save session history
       │
       ▼
Return to main screen
```

### Realm Breakthrough

```text
Main screen
       │
       ▼
Open Realm screen
       │
       ▼
Check EXP and Qi Orb requirements
       │
       ├── Requirements incomplete
       │       ▼
       │   Display missing resources
       │
       └── Requirements satisfied
               ▼
           Consume required orbs
               │
               ▼
           Update character realm
```

## Local Data Model

### Character

Stores the current player's progression state.

| Field | Type | Description |
|---|---|---|
| `id` | Int | Character identifier |
| `username` | String | Character name |
| `exp` | Long | Total accumulated EXP |
| `realmOrdinal` | Int | Current realm index |
| `isMeditating` | Boolean | Whether a session is active |

### Session

Stores focus session records.

| Field | Type | Description |
|---|---|---|
| `id` | Long | Auto-generated session ID |
| `startTime` | Long | Session start timestamp |
| `endTime` | Long | Session end timestamp |
| `durationSeconds` | Long | Actual session duration |
| `targetSeconds` | Long | Planned session duration |
| `expChange` | Int | EXP gained or lost |
| `isSuccess` | Boolean | Session completion status |
| `realmAtStart` | Int | Realm when the session started |

### Inventory Item

Stores the quantity of each orb type.

| Field | Type | Description |
|---|---|---|
| `orbTypeName` | String | Orb type identifier |
| `quantity` | Int | Current quantity |

## Getting Started

### Prerequisites

- Android Studio
- Android SDK
- Kotlin-compatible Android development environment
- An Android emulator or physical Android device

### Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Open the project in Android Studio.

3. Allow Gradle to sync and install the required dependencies.

4. Connect an Android device or start an emulator.

5. Run the application using Android Studio.

> The exact package name, minimum SDK version, and Gradle configuration should be taken from the project's Gradle files.

## Current Scope

The current application focuses on the core cultivation loop:

- Character creation
- Focus session setup
- Countdown-based meditation
- Session completion and penalties
- EXP progression
- Qi Orb rewards
- Inventory tracking
- Focus history
- Realm breakthrough

## Potential Future Improvements

The original project proposal also identifies possible future extensions:

- Advanced Gacha mechanics
- Time-limited realm challenges
- Bonus EXP rewards
- Focus streak multipliers
- User-created focus workflow templates
- Shop for spending surplus Qi Orbs
- Cosmetic items and character customization

These features are considered future extensions unless implemented in the current codebase.

## Project Motivation

Path of the Lotus Mind explores how game mechanics can support consistent focus habits.

By connecting focused time with visible character progression, the application gives users a persistent reason to return, complete sessions, and work toward long-term goals.

---

**Path of the Lotus Mind — Focus & Cultivate**
