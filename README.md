# Interlock

**Turn the urge to scroll into a reason to think.**

Interlock is an open-source Android app blocker designed to put a deliberate, useful challenge between people and their most distracting apps. Instead of relying only on timers and hard limits, it aims to make access intentional through short challenges in chess, mathematics, programming, physics, and chemistry.

## Project status

Interlock is at the initial project-scaffolding stage. The current codebase establishes the Android application, build configuration, and first dashboard screen. App detection, blocking, usage measurement, challenge engines, adaptive rules, and the automatic social-app catalog are not implemented yet.

## Planned experience

- **Automatic social-app recognition:** Maintain a curated catalogue of popular social and short-form content apps so users do not have to build a blacklist manually.
- **Challenge-based access:** Ask the user to attempt a selected intellectual challenge before continuing.
- **Multiple challenge types:** Chess, mathematics, programming, physics, and chemistry.
- **Adaptive requirements:** Adjust challenge frequency and difficulty using on-device usage patterns and user preferences.
- **Chess progression:** Use puzzle difficulty and move quality to estimate progress; allow users to choose a harder starting level.
- **Privacy-conscious by design:** Prefer on-device processing, collect the minimum data necessary, and do not inspect message contents or private feed content.

## Technology

- Kotlin
- Android SDK
- Jetpack Compose
- Material 3
- Gradle Kotlin DSL

## Requirements

- Android Studio with a compatible Android SDK
- JDK 17
- Android Gradle Plugin and Gradle versions configured in this repository

## Build

Open the repository in Android Studio and allow Gradle sync to complete. You can also build from a terminal after generating the Gradle wrapper locally:

```bash
gradle wrapper
./gradlew assembleDebug
```

On Windows:

```bat
gradle wrapper
gradlew.bat assembleDebug
```

The debug APK is produced under `app/build/outputs/apk/debug/`.

## Privacy and platform limitations

Android does not provide a universal, silent API for blocking every installed application. Reliable app-usage detection and interruption require explicit user-granted permissions and careful handling of Android background-execution rules. The implementation will document each permission and its purpose. Content-level classification is intentionally not part of the initial design.

## License

Interlock is licensed under the [MIT License](LICENSE).
