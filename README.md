# Dativa

Dativa is an offline-first community calendar for organizing dated tasks, milestones, and updates. It helps a group keep shared plans and upcoming activities together on one device.

## App details

- **App name:** Dativa
- **Platform:** Flutter app for Android and web
- **Storage:** Local device storage; no account or network connection is needed for day-to-day use
- **Purpose:** Help community members plan goals, track dated work, and share progress updates

## Core features

- Dashboard of upcoming community activities
- Month calendar with date selection and scheduled activity markers
- Activities for tasks, milestones, and community updates
- Calendar plans with optional start and end dates
- Search, date sorting, and activity type and completion filters
- Activity details, editing, deletion, and completion controls for tasks and milestones
- Light, dark, and system theme choices
- Offline persistence with feedback and retry for storage failures
- Responsive Material 3 interface with accessible labels and controls

## Technical flow

1. Flutter starts the app and creates the `CommunityController` with a local repository backed by `SharedPreferencesAsync`.
2. The controller loads the saved plans, activities, and theme preference from the device.
3. The app shell routes users between Home, Calendar, Activities, Plans, and Settings using bottom navigation.
4. Screens read and update state through the controller. Forms validate input before sending changes to it.
5. The controller serializes storage operations, updates the interface, and saves a JSON snapshot of plans and activities locally.
6. If a storage operation fails, Dativa shows an error and a retry action. Clearing data updates the visible lists only after storage removal succeeds.

Main code areas:

- `lib/app/` — app shell and Material 3 theme
- `lib/data/models/` — plan and activity models
- `lib/data/repositories/` — local snapshot persistence
- `lib/data/controllers/` — app state and serialized storage operations
- `lib/features/` — calendar, dashboard, activities, plans, settings, and forms
- `test/` — existing model serialization tests

## End users

Dativa is for neighborhood groups, clubs, volunteer teams, and other communities that need a simple shared schedule. A member can create a plan, add dated tasks or milestones, post an update, and review progress from the activity list or calendar. Data stays on the device, so this version does not synchronize changes between multiple users or devices.

## Run and build

From this directory:

```powershell
flutter pub get
flutter run -d chrome --web-port=8080
flutter run
flutter analyze
flutter test
flutter build apk --release
```

The Android release APK is generated at `build/app/outputs/flutter-apk/app-release.apk`.
