# Path of the Lotus Mind

## Introduction

**Path of the Lotus Mind** is an Android productivity app that turns focused study or work sessions into a cultivation journey.

Users can start a focus session, earn EXP based on the completed time, collect rewards, and progress through different cultivation realms.

## How It Works

1. Create a character and enter the main screen.
2. Choose the desired focus duration and start a cultivation session.
3. During the session, the character meditates while a countdown timer runs.
4. Completing a session grants EXP and rewards.
5. EXP helps the character level up, while special orbs are used to break through to the next realm.
6. Users can review completed sessions in History and check collected rewards in Inventory.

### Cultivation Realms

The application currently includes five realms:

- Qi Condensation
- Foundation Building
- Core Formation
- Nascent Soul
- Spirit Transformation

Each realm requires a specific amount of EXP and, where applicable, certain orbs to complete a breakthrough.

## Tech Stack

- Kotlin
- Jetpack Compose
- MVVM-based architecture
- Room Database
- Kotlin Coroutines and StateFlow
- Navigation Compose

## How to Run

### Prerequisites

- Android Studio
- Android SDK
- An Android emulator or physical Android device

### Steps

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Open the project in Android Studio.
3. Allow Gradle to sync and download the required dependencies.
4. Select an emulator or connect an Android device.
5. Click **Run** or execute:

   ```bash
   ./gradlew installDebug
   ```

6. Launch the application on the device.

## Project Structure

The project follows a layered architecture:

```text
ui/
 ├── screen/
 └── navigation/

domain/
 ├── usecase/
 └── rules/

data/
 ├── local/
 ├── repository/
 └── entity/
```
