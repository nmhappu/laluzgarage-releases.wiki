# Getting Started

This page covers the tools needed to work on the Flutter port, and a known problem on the main development laptop. Flutter is not needed for the web or Android apps; their commands are listed at the end.

## Tools

| Tool | Why | Status on the dev ThinkPad |
| :--- | :--- | :--- |
| Git | Source control | Installed |
| Flutter SDK (stable) | Dart compiler, `flutter` CLI, framework | Cloned to `C:\Users\appu\dev\flutter`, added to the user `PATH`. **Blocked: see below.** |
| JDK 21 | Android Gradle builds | Installed |
| Android SDK (command-line tools, platform-tools, a platform and build-tools) | Needed for `flutter run` and `flutter build apk` | **Not installed** |
| Node 22 | Web app and functions | Installed |
| An editor | VS Code with the Dart and Flutter extensions, or Android Studio with the Flutter plugin | — |

## Known problem: Device Guard blocks Dart

On the dev ThinkPad, Windows Defender Application Control (Device Guard) refuses to run `flutter\bin\cache\dart-sdk\bin\dart.exe`:

```text
'...\dart-sdk\bin\dart.exe' was blocked by your organization's Device Guard policy.
```

Every `flutter` command needs `dart.exe`, so nothing works until the policy allows it. This is a security setting, so change it yourself (or ask whoever manages the laptop). Options:

1. Ask for the Flutter SDK folder to be allowed by the WDAC policy.
2. Install Flutter somewhere the policy already trusts. Some policies allow `C:\Program Files` but not user folders.
3. Develop on another machine, or in a cloud dev environment.

Check whether it works with:

```powershell
flutter doctor -v
```

## Setting up Android for Flutter

Once Dart runs, the simplest route is Android Studio: it installs the Android SDK, an emulator and the Flutter plugin together. Then:

```powershell
flutter doctor --android-licenses
```

```powershell
flutter doctor
```

The Flutter app needs its own `android/app/google-services.json` from the Firebase console, or run `flutterfire configure`. Never commit it.

## Expected build times on this laptop

The ThinkPad has an Intel i5-10210U (4 cores, 8 threads, 1.6 GHz base), 24 GB RAM and an NVMe SSD. These are estimates, not measurements:

| Task | Estimate |
| :--- | :--- |
| `flutter analyze`, unit tests | Seconds to a minute |
| First debug APK (Gradle downloads everything) | 6–12 min |
| Later debug builds | 1–3 min |
| Hot reload while running | Under 2 s |
| Release APK | 5–8 min |

Builds are noticeably slower on battery. Prefer hot reload on a real phone over repeated full builds.

## Everyday Flutter commands

Run these from `flutter/` once the project exists:

```powershell
flutter pub get
```

```powershell
flutter analyze
```

```powershell
flutter test test/billing_test.dart
```

```powershell
flutter run
```

## Commands for the other apps

| App | Command |
| :--- | :--- |
| Web: one test file | `npx vitest run src/core/jobCard.test.ts` |
| Web: lint and types | `npm run lint` |
| Android: one test class | `.\gradlew.bat :app:testDebugUnitTest --tests "*ReleaseSelectorTest"` (from `compose-app/`) |
| Rules tests | Need the Firestore emulator on `localhost:8080` |

Next: [Flutter Migration Plan](Flutter-Migration-Plan).
