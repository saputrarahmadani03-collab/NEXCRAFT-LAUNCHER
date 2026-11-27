# Build NEXCRAFT APK

This project includes a GitHub Actions workflow at `.github/workflows/build-apk.yml`.

## Build with Android Studio
1. Open the project folder in Android Studio.
2. Install Android SDK Platform 35 if requested.
3. Sync Gradle.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK appears at `app/build/outputs/apk/debug/app-debug.apk`.

## Build automatically with GitHub Actions
1. Create a new GitHub repository and upload the contents of this folder.
2. Open the repository's **Actions** tab.
3. Run **Build NEXCRAFT APK** (or push to `main`).
4. When the workflow succeeds, open its run and download the `G-Launcher-debug-apk` artifact.

## Important
This is a UI prototype only. The Play button is not connected to Minecraft. A Java runtime, Microsoft sign-in, game/version downloader, assets, renderer, and mod-loader integration are not included. Do not describe this build as a working Minecraft Java launcher yet.
