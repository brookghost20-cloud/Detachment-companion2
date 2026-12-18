# Detachment Companion

A small, offline Android companion with a daily boundary checklist, a reminder for emotionally confusing moments, and a private on-device journal.

## Build an APK
1. Open this project in Android Studio.
2. Allow Gradle sync to finish (JDK 17 recommended).
3. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Find the debug APK at `app/build/outputs/apk/debug/app-debug.apk`.

## Build automatically on GitHub
Push this project to a GitHub repository. The workflow in `.github/workflows/build-apk.yml` builds a debug APK and attaches it to the workflow run as an artifact. Open **Actions → Android APK build → latest run → Artifacts** to download it.

The app stores checklist state and journal text locally in the app's WebView storage. It does not include cloud sync.
