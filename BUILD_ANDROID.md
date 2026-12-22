# Android APK build (Eyad branch)

This repository uses Unity **2022.3.33f1**. The workflow at
`.github/workflows/android-build.yml` builds an Android ARM64 APK and uploads it
as the `CardWars-Android-ARM64` workflow artifact.

## Required Unity license

Before running the workflow, add the Unity license as a repository Actions secret:

1. Open **Settings → Secrets and variables → Actions → New repository secret**.
2. Add `UNITY_LICENSE` containing the complete Unity license file contents.
3. If using a Unity account activation flow instead, also add `UNITY_EMAIL` and
   `UNITY_PASSWORD` as Actions secrets.
4. Open **Actions → Build Android APK → Run workflow**.

A successful run publishes the APK under the workflow run's **Artifacts** section.
The workflow does not publish a release automatically.

## Notes

- The build is ARM64-only to reduce unnecessary APK size and target modern Android
  phones. The Unity project must contain compatible native plugins for ARM64.
- The Android fullscreen and aspect-ratio settings are starting adjustments; the
  resulting APK still needs testing on physical devices, especially devices with
  camera cutouts and tall displays.
- This workflow only packages the existing game's online code. It does not create
  a replacement game server or enable internet multiplayer by itself.
