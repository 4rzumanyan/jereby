# Jereby

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Jereby is an Android application for running knockout football tournaments among a group of players. It draws real clubs into a random bracket, assigns players to each match, and advances the winners round by round until a champion is crowned.

## Features

- Create a tournament with a title, an even number of clubs, and a list of players.
- Load clubs from the UEFA Champions League clubs page on UEFA.com, or from a bundled list of 32 clubs (also used as a fallback if the UEFA fetch fails).
- Randomly draw clubs into first-round matches and assign players to each side.
- Enter match results; winners advance automatically through the Round of 16, Quarterfinals, Semifinals and Final.
- Edit a saved result; any later rounds are cleared and drawn again.
- View the full bracket in horizontally scrollable round columns, with club crests where available.
- See a champion banner once the final is decided.
- Keep tournaments saved on the device, and browse or delete them from the home screen.

## Installation

1. Clone the repository: `git clone https://github.com/4rzumanyan/Jereby.git`
2. Make sure JDK 17 is installed (the build uses a Java 17 toolchain).
3. Open the project in Android Studio.
4. Build and run the app on an Android device or emulator.

## Technologies Used

- Android SDK
- Kotlin language (+Gradle)
- Jetpack Compose (Material 3, Navigation Compose)
- Hilt
- Room
- Retrofit and OkHttp
- Jsoup
- Kotlinx Serialization
- Coil
- Kotlin Coroutines and Flow

## License

This project is licensed under the [MIT License](LICENSE).
