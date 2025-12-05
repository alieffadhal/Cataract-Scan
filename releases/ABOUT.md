# About this APK folder — friendly summary

Welcome! This folder is a simple, human-friendly place to keep prebuilt APKs for quick testing.

What you'll find here
- Short docs that explain how to install and verify APKs.
- A template `APK_METADATA.md` to record the build details.

Why this is useful
- Testers can download an APK and install it without building the whole app.
- Reviewers can quickly verify which model or assets were bundled.

Quick highlights
- Target: Android devices (arm/arm64 as built)
- Easy install: `adb install -r` (see `INSTALL.md`)
- Verification: `Get-FileHash` (PowerShell) or `apksigner` for signatures

How to add an APK here
1. Build the APK locally (e.g., `flutter build apk --release`).
2. Copy the produced APK into this folder and name it clearly: `cataract_scan-v1.0.0-release.apk`.
3. Fill out `APK_METADATA.md` (version, build date, SHA256, models included).
4. Run `git add releases/<apk> releases/APK_METADATA.md; git commit -m "chore(release): add v1.0.0 APK"` and push.

If you prefer a more professional release flow, use GitHub Releases and attach the APK there instead of storing large binaries in Git.

Enjoy testing — and please add notes to `APK_METADATA.md` when you upload an APK so others know what's inside.