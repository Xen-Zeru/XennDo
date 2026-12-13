# Changelog

All notable changes to XennDo are documented in this file.

## [1.0.1] — 2026-12-13

### Maintenance release

- Professional GitHub repository presentation: redesigned README with prominent APK download, version/SHA-256 table, and organized feature documentation
- Added GitHub social preview image (`docs/social-preview.png`, 1280×640)
- Added `CHANGELOG.md`, `CONTRIBUTING.md`, and `SECURITY.md` for contributors and security reporters
- Added `docs/screenshots/README.md` documenting required screenshot assets
- Added `docs/social-preview-spec.md` with social preview design specification
- Updated `docs/RELEASE_CHECKLIST.md` to reflect v1.0.0 publication
- Fixed latest-release badge to exclude pre-release builds
- Repository topics and description configured on GitHub

## [1.0.0] — 2026-12-13

### First public release

Offline personal task planner for Android (API 24+), built with Flutter and Material 3.

### What's New
- Task, list, and independent subtask management with completion, reopening, priorities, notes, and due dates/times.
- Today and Upcoming views with local-date grouping.
- My Top 3 daily focus selection (up to three active tasks per day).
- Combined search and filters (list, priority, completion status, due-date range).
- Progress and completion history by local day.
- One-time local reminders with contextual permission requests and notification-to-editor navigation.
- System, Light, and Dark appearance with locally saved preference.
- Encrypted-free JSON backup export and transactional restore (format 2, reads format 1).
- Database schema 4 with migrations from schemas 1–3.

### Compatibility
- Minimum Android: API 24 (Android 7.0)
- Application ID: `com.xennzeru.xenndo`
- Signed production APK: `XennDo-v1.0.0.apk`

### Installation
1. Download `XennDo-v1.0.0.apk` from the [v1.0.0 release](https://github.com/Xen-Zeru/XennDo/releases/tag/v1.0.0).
2. Install on your Android device and launch XennDo.

### Verification
- APK SHA-256: `674c893cc8d9b898f0335c558b0300c105e9055eaf43644f5351f2ebe6315b0d`
