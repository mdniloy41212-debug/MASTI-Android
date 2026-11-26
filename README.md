# MASTI Android (Prototype 0.1.0)

This is an Android Studio project wrapping the existing bilingual MASTI UI prototype in an Android WebView. It works offline using the bundled `app/src/main/assets/index.html`.

## Open and build
1. Install Android Studio on a computer.
2. Open this folder as a project (the folder containing `settings.gradle.kts`).
3. Allow Gradle sync and install Android SDK Platform 35 if prompted.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio will create a debug APK under `app/build/outputs/apk/debug/`.

A GitHub Actions workflow is included at `.github/workflows/android-debug.yml` to build a debug APK after the project is uploaded to a GitHub repository and the workflow is run.

## Included
- Original MASTI branding; no IMO branding/assets.
- Bangla/English prototype UI.
- Public room list, create-room demo, 10 mic seats, locked-seat visuals, inbox/profile and Noble/SVIP demo screens.
- Android launcher activity and offline bundled UI.

## Important limitations
This is a UI prototype packaged as an Android project, not a production social app. OTP, real accounts, server/database, real-time voice, persistent chat, push notifications, payments, multi-device sync, and admin moderation backend are not implemented. Do not enter real passwords or payment information. No paid service is configured.

## Build environment
This workspace does not include the Android SDK/Gradle build environment, so no APK has been compiled here. The source project is ready to open and build in Android Studio or GitHub Actions.
