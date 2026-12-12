# Noir Gold - Build Instructions

## Option 1: GitHub Actions (Recommended - Free & Easy)

1. Push this project to a GitHub repository
2. Go to Actions tab → "Build APK" workflow → Run workflow
3. Download the APK from Artifacts or Releases

The `.github/workflows/build-apk.yml` file is already configured.

## Option 2: Local Build (Desktop/Laptop)

### Prerequisites
- Flutter SDK 3.24+ (https://flutter.dev/docs/get-started/install)
- Android Studio / VS Code with Flutter plugin
- Java 17+ (for Gradle)

### Steps
```bash
# 1. Get dependencies
flutter pub get

# 2. Generate Android project (if not present)
flutter create .

# 3. Build release APK
flutter build apk --release

# 4. Find APK at:
# build/app/outputs/flutter-apk/app-release.apk
```

## Option 3: Build on this Device (Advanced)

The Android SDK is installed. You need Flutter ARM64 SDK which has TLS issues on Android.
Use a Linux ARM64 machine or cross-compile.

## Project Structure
```
noir_gold/
├── android/                 # Android project (generated)
├── lib/
│   ├── main.dart           # App entry point
│   ├── theme/app_theme.dart
│   ├── models/             # Data models
│   ├── services/           # Database, notifications, backup
│   └── screens/            # All UI screens
├── pubspec.yaml            # Dependencies
└── .github/workflows/      # CI/CD
```

## Features
- 📅 Kalender & bokningar
- 👥 Kundhantering
- 📦 Lager & produkter
- 💰 Ekonomi & statistik
- 👨‍💼 Personal & scheman
- 🔄 Återkommande bokningar
- 🔔 Notifieringar
- ☁️ Backup/Restore (CSV, JSON)
- 📊 Rapporter & PDF-export

## Theme
- **Noir** (#121212) - mörk bakgrund
- **Guld** (#D4AF37) - accent/primary
- **Borgundy** (#800020) - secondary
- **Emerald** (#2ECC71) - success

## Permissions
- Internet (backup/cloud)
- Vibration (notifications)
- Boot completed (alarm reschedule)
- Exact alarms (reminders)
- Post notifications (Android 13+)
- Foreground service (background sync)
