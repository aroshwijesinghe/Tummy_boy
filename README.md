# Tummy Boy

A Flutter fitness logger for daily push-ups and run distance, with weekly progress charts stored on the device.

<p align="center">
  <img src="assets/app_icon.png" alt="Tummy Boy app icon" width="160" />
</p>

<p align="center">
  <a href="https://flutter.dev"><img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white" /></a>
  <a href="https://dart.dev"><img alt="Dart" src="https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white" /></a>
  <a href="https://developer.android.com"><img alt="Android" src="https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white" /></a>
  <a href="https://kotlinlang.org"><img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white" /></a>
  <a href="https://developer.android.com/jetpack/compose"><img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat&logo=jetpackcompose&logoColor=white" /></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-yellow.svg" /></a>
</p>

## What it does

Tummy Boy is a personal fitness tracker aimed at Android. The Flutter app records each day's push-up count and run distance, keeps that history on the device, and charts the current week. A Kotlin and Jetpack Compose module under `app/` lays out the broader Android app: home, workout log, run tracking, reports, profile, and an exercise recommendation hook.

## Key features

### Flutter app

The runnable app lives in `lib/`.

- Shows today's push-up count. **Add Pushup** increments it, **Edit Today Pushups** sets an exact number, and **Reset Today Data** clears today's push-ups and distance.
- Logs today's run distance in kilometres.
- Adds or edits any past day (push-ups and distance) from a date picker.
- Progress tab with the weekly push-up total, weekly distance, a bar chart, and a line chart. Weeks start on Monday. Previous, next, and today move between weeks.
- Light and dark themes, saved between launches.
- On-device storage through `shared_preferences`, one push-up count and one distance value per calendar day.

### Kotlin and Compose module

The `:app` Gradle module (`applicationId` `com.tummyboy`) holds the Android app structure:

- Compose navigation for Home, Workout Log, Run Tracking, Reports, Profile, and Recommendation. Those screens display their titles. The recommendation route shows "Recommendation screen coming soon".
- `UserProfile` (age, height in centimetres, weight in kilograms, optional illness), `WorkoutEntry` (exercise type, count, timestamp), and `RunSession` (distance in metres, duration, start time).
- `ExerciseRecommendationEngine`, an interface whose `recommend` method takes a `UserProfile` and returns a `String`. The repository includes the interface.
- Fine and coarse location permissions on the Compose manifest, for run tracking.
- `SummaryWorker`, a WorkManager `CoroutineWorker` whose `doWork()` returns success.

## Tech stack

| Area | Choice |
| --- | --- |
| Flutter app | Dart SDK `>=3.3.0 <4.0.0`, Material 3 |
| Charts | [`fl_chart`](https://pub.dev/packages/fl_chart) `^0.68.0` |
| Local storage | [`shared_preferences`](https://pub.dev/packages/shared_preferences) `^2.2.2` |
| Android UI module | Kotlin 1.9.24, Jetpack Compose (BOM `2024.06.00`), Navigation Compose `2.7.7` |
| Android build | Android Gradle Plugin 8.5.2, Java 17, compile and target SDK 34, min SDK 24 |
| Android libraries | Play services location `21.3.0`, WorkManager `2.9.0` |

The Flutter project also includes the standard Android, iOS, web, Linux, macOS, and Windows runners.

## Getting started

Install the [Flutter SDK](https://docs.flutter.dev/get-started/install) on the stable channel. `pubspec.yaml` requires Dart `>=3.3.0 <4.0.0`.

```bash
git clone https://github.com/aroshwijesinghe/Tummy_boy.git
cd Tummy_boy
flutter pub get
flutter run
```

List connected devices, then target one:

```bash
flutter devices
flutter run -d <device-id>
```

The widget test taps **Add Pushup** and expects the count to move from 0 to 1:

```bash
flutter test
```

Open the repository root in Android Studio to work on the Compose module. `settings.gradle.kts` includes `:app`, and plugin versions live in the root `build.gradle.kts`.

## Project structure

```
lib/main.dart                          App entry point
lib/app.dart                           Today log, progress charts, and theme
lib/services/pushup_service.dart       Daily push-up and distance storage
test/widget_test.dart                  Push-up increment smoke test
android/                               Flutter Android host (com.example.tummy_boy)
app/                                   Kotlin + Compose module (com.tummyboy)
  src/main/java/com/tummyboy/ml/       ExerciseRecommendationEngine
  src/main/java/com/tummyboy/ui/       Home, workout, run, reports, profile
  src/main/java/com/tummyboy/domain/   UserProfile
  src/main/java/com/tummyboy/data/     WorkoutEntry and RunSession
pubspec.yaml                           Flutter package name, SDK, and dependencies
assets/app_icon.png                    App icon
```

## Author

[Arosh Wijesinghe](https://github.com/aroshwijesinghe) — AI undergraduate at the University of Moratuwa, Sri Lanka.

## License

This project is licensed under the [MIT License](LICENSE). Copyright (c) 2026 Arosh Wijesinghe.
