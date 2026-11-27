# NEXCRAFT Launcher — Android starter project

Android launcher UI prototype for the NEXCRAFT Minecraft Java launcher concept.

## What this build contains
- NEXCRAFT dark/emerald home screen
- Version selector (UI only)
- Mod-loader selector (UI only)
- Quick-settings panel (UI only)
- Play button with a prototype notice

## Important limitation
This is an installable **UI prototype**, not yet a functioning Minecraft Java launcher. It does not include a Java runtime, Microsoft authentication, Minecraft downloads/assets, mod-loader installation, or renderer integration.

## Build an installable debug APK
1. Create a GitHub repository.
2. Upload this ZIP file to the repository root.
3. Create the workflow file `.github/workflows/build-apk.yml` using the separate workflow file supplied with this project.
4. Open Actions and run **Build NEXCRAFT APK**.
5. Download the `NEXCRAFT-APK` artifact, extract it, and install `app-debug.apk` on Android.
