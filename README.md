# Minecraft Companion 0.1.0

Android-ready Capacitor project for Minecraft Bedrock Edition.

## Build APK automatically with GitHub Actions

1. Create a **public or private GitHub repository** named `Minecraft-Companion`.
2. Upload all files from this folder to the repository root.
3. Open the repository's **Actions** tab and allow GitHub Actions if prompted.
4. Run **Build Android APK** using **Run workflow**, or push a commit to `main`.
5. Open the completed workflow run and download the `Minecraft-Companion-debug-apk` artifact.
6. Extract the ZIP artifact; it contains `app-debug.apk`.

## Create a GitHub Release

After the first successful build, create and push a tag such as `v0.1.0`. The workflow will attach the APK to a GitHub Release.

## GitHub Pages

This project is an Android app source project. GitHub Pages hosting can be enabled separately if you want a browser demo; the Android APK is produced by GitHub Actions.

## Notes

- This is a debug APK for testing, not a Play Store-signed release.
- The APK is not prebuilt inside this source archive; GitHub Actions builds it after you upload the project.
- No add-on download links are fabricated. The catalog starts empty until verified Bedrock resources are added.
- This is an unofficial companion app and is not affiliated with Mojang or Microsoft.
