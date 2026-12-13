<div align="center">
  <h1>XennDo</h1>
  <p><strong>Plan your day. Get it done.</strong></p>
  <p>A personal offline task planner for Android, built with Flutter and Material 3.</p>
  <p>
    <a href="https://github.com/Xen-Zeru/XennDo/releases/latest">
      <img alt="Latest release" src="https://img.shields.io/github/v/release/Xen-Zeru/XennDo?include_prereleases&label=latest&color=007F75">
    </a>
    <img alt="Android API 24+" src="https://img.shields.io/badge/Android-API%2024%2B-3DDC84?logo=android&logoColor=white">
    <img alt="Flutter" src="https://img.shields.io/badge/Flutter-3.47.6-02569B?logo=flutter&logoColor=white">
    <img alt="Dart" src="https://img.shields.io/badge/Dart-3.13.5-0175C2?logo=dart&logoColor=white">
    <img alt="Offline support" src="https://img.shields.io/badge/Offline-supported-007F75">
  </p>
</div>

---

## Download XennDo

Get the latest signed production APK for Android.

[![Download Android APK](https://img.shields.io/badge/Download-Android%20APK-007F75?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Xen-Zeru/XennDo/releases/latest/download/XennDo-v1.0.0.apk)

**Latest release:** [v1.0.0](https://github.com/Xen-Zeru/XennDo/releases/tag/v1.0.0) &nbsp;•&nbsp; **All releases:** [Releases page](https://github.com/Xen-Zeru/XennDo/releases)

| Detail | Value |
|---|---|
| Application ID | `com.xennzeru.xenndo` |
| Version | 1.0.0 (build 1) |
| Minimum Android | API 24 (Android 7.0) |
| APK file | `XennDo-v1.0.0.apk` |
| SHA-256 | `674c893cc8d9b898f0335c558b0300c105e9055eaf43644f5351f2ebe6315b0d` |

**How to install**

1. Download [`XennDo-v1.0.0.apk`](https://github.com/Xen-Zeru/XennDo/releases/latest/download/XennDo-v1.0.0.apk).
2. Open the downloaded file on your Android device.
3. If prompted, allow installation from the source (browser or file manager).
4. Tap **Install**, then launch **XennDo** from your app drawer.

> iOS distribution is not yet available. iOS source support is configured but no installable release exists.

---

## About XennDo

XennDo is a personal task planner that helps you organize schoolwork, work projects, and everyday activities in one place. It works entirely offline — no account, no backend, no cloud sync required.

**Core capabilities**

- **Local reminders:** set one-time notifications for tasks and open them directly from the notification.
- **Daily focus:** choose up to three active "My Top 3" tasks per day to keep your priorities front and center.
- **Offline-first:** all data is stored in a private local SQLite database on your device.

---

## Features

### Today & Upcoming

- **Today:** review overdue work, today's deadlines, and completed tasks. Focus tasks appear once with clear overdue labels.
- **Upcoming:** browse future tasks grouped by local date. The date strip and date picker scroll to a group while keeping other dates available.

### Tasks & Lists

- Create custom lists, set priorities, add notes and optional due dates/times, and reorder work.
- Deleting a list moves its tasks to Inbox.

### Subtasks

- Break work into smaller steps, reorder them, and track completion independently of the parent task.

### Search & Filters

- Search titles and notes, combining list, priority, completion status, and due-date-range filters.

### My Top 3

- Choose up to three active focus tasks for each local day. Remove or reorder selections using drag handles or move actions. Completed selections stay visible for the day and free an active slot.

### Progress & History

- Review completions by local day, reopen tasks, and see due-today progress and seven-day completion counts.

### Appearance

- Choose System, Light, or Dark theme, with the preference saved locally.

### Backup & Restore

- Export your data through the system document picker and restore it later. Backups are readable JSON (not encrypted) — store them privately.

---

## Screenshots

Screenshots are not yet included in this repository. To add them:

1. Place PNG screenshots in [`docs/screenshots/`](docs/screenshots/).
2. Use the following filenames:
   - `docs/screenshots/today-screen.png`
   - `docs/screenshots/upcoming-screen.png`
   - `docs/screenshots/task-editor.png`
   - `docs/screenshots/settings-screen.png`
3. They will be displayed here automatically.

---

## Privacy & Offline Functionality

- **Local storage only:** tasks, lists, subtasks, focus selections, and preferences are stored in a private SQLite database on your device.
- **No account system:** no registration, login, or user profile required.
- **No cloud sync:** data never leaves your device unless you explicitly export a backup.
- **No advertising, analytics, or crash-reporting SDK.**
- **No database encryption:** backups are readable JSON. Store exported files privately.
- **Android backup disabled:** automatic cloud backup and device transfer are turned off by the app manifest.
- **iOS backups:** iOS device or iCloud backups may include app data according to your device settings. No iCloud sync is enabled.
- **Notifications:** task titles and notes can appear in Android notifications, subject to your notification and lock-screen settings.

See the [privacy statement](docs/PRIVACY.md) for details.

---

## Installation

### For Android users

1. Go to the [latest release](https://github.com/Xen-Zeru/XennDo/releases/latest).
2. Download `XennDo-v1.0.0.apk`.
3. Open the downloaded file on your device.
4. Allow installation from the source if Android prompts you.
5. Install and launch XennDo.

### For developers

#### Prerequisites

- Flutter with Dart **3.13.5 or a compatible 3.x version** (tested with Flutter 3.47.6 / Dart 3.13.5).
- Android SDK tools and a compatible JDK (Android sources target Java 17).
- An Android emulator or device (minimum API 24, compile/target API 36).
- For iOS: a Mac with Xcode and its iOS SDK/simulator. iOS cannot be compiled on Linux.

#### Setup

```bash
git clone https://github.com/Xen-Zeru/XennDo.git
cd XennDo
flutter doctor -v
flutter pub get
```

#### Run

```bash
flutter devices
flutter run
```

#### Format, analyze, test

```bash
dart format --output=none --set-exit-if-changed .
flutter analyze
flutter test
```

#### Android release build

```bash
flutter build apk --release
```

Release packaging requires owner-controlled production signing. Run `python3 tools/setup_android_signing.py` to create or reuse a keystore outside the repository. Release builds reject the standard debug keystore/alias.

Debug builds remain available without release credentials:

```bash
flutter build apk --debug
adb install -r build/app/outputs/flutter-apk/app-debug.apk
```

---

## Technology

| Area | Implementation |
|---|---|
| UI | Flutter, Dart, Material 3 |
| State | Riverpod |
| Navigation | go_router |
| Persistence | Drift and SQLite |
| Reminders | flutter_local_notifications, timezone, flutter_timezone |
| Backup files | file_picker, Android Storage Access Framework, iOS Files picker |
| Package metadata | package_info_plus |
| Record IDs | uuid |

Dependency versions are recorded in [`pubspec.yaml`](pubspec.yaml) and [`pubspec.lock`](pubspec.lock). Database schema **4** includes migrations from schemas 1–3; the generated Drift source is kept with the app.

---

## Project structure

```
android/          Android host, resources, Gradle wrapper
ios/              iOS host, Xcode workspace, branding
lib/
  app/            Navigation, app shell, lifecycle handling
  core/           Database, migrations, time helpers, shared UI
  features/       Task planning, search, reminders, progress, settings, backup
test/            Repository, migration, and widget tests
docs/            Product, data model, verification, and release guidance
tools/           Optional development and emulator helper
```

---

## Android reminder permissions

- **POST_NOTIFICATIONS:** requested in context on Android versions that require runtime notification permission. Denial leaves task management available.
- **RECEIVE_BOOT_COMPLETED:** lets the notification plugin restore scheduled reminders after a reboot.
- **SCHEDULE_EXACT_ALARM:** permits exact scheduling where Android grants access. Otherwise the app uses inexact delivery.

Android battery restrictions, Doze, and manufacturer behavior can delay delivery. Exact delivery is not guaranteed. The backup picker uses scoped file access and does not request broad storage permission.

---

## Documentation

- [Product specification](docs/PRODUCT_SPEC.md)
- [Data model, migrations and backup format](docs/DATA_MODEL.md)
- [Implementation plan](docs/IMPLEMENTATION_PLAN.md)
- [Progress and verification](docs/PROGRESS.md)
- [Initial-scope implementation audit](docs/PHASE9_AUDIT.md)
- [Privacy statement](docs/PRIVACY.md)
- [Android release checklist](docs/RELEASE_CHECKLIST.md)
- [iOS setup and release checklist](docs/IOS_SETUP.md)
- [Source publication checklist](docs/PUBLICATION_CHECKLIST.md)

---

## Developer

Developed by **Xenn Jan**.