# Releases

This folder is intended to hold distributable APK(s) and helpful metadata for releases of this Flutter app.

Why this exists
- Keep built APK(s) alongside the source for easy download and testing.
- Provide readable metadata so anyone can quickly understand what an APK contains.

What to put here
- The compiled APK file(s), named like `cataract_scan-v1.0.0-release.apk`.
- A corresponding `APK_METADATA.md` file for each APK (or a single combined metadata file).
- `INSTALL.md` with simple install commands and safety notes.

Notes
- The repository normally ignores build outputs. We intentionally keep releases here so reviewers and testers can download prebuilt apps.
- If you prefer not to store large binaries in Git, consider using GitHub Releases and attach the APKs there instead.
