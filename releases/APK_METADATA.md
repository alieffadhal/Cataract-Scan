# APK Metadata (template)

Fill this out when you add an APK to this folder.

- File name: `cataract_scan-vX.Y.Z[-flavor]-[build].apk`
- Version name: 
- Version code: 
- Build type: `release` / `debug` / `profile`
- Build flavor: (if used)
- Build date (UTC): 
- Size: 
- SHA256 checksum: 
- Model(s)/assets included: e.g., `assets/icons/model.tflite` (mention size and version)
- Notable features in this build: e.g., "fixed camera rotation; bundled TFLite model v2"
- Known issues: 
- Signed?: yes/no (who signed it)
- How to verify signature: `apksigner verify --print-certs <apk>`

Example:
- File name: `cataract_scan-v1.2.0-release.apk`
- Version name: `1.2.0`
- Version code: `120`
- Build type: `release`
- Build date (UTC): `2025-12-05T14:20:00Z`
- Size: `12.3 MB`
- SHA256 checksum: `...`
- Model(s): `assets/icons/modelfixmobilenet.tflite (3.4 MB)`
- Notable features: `Initial public release with basic detection.`
- Signed?: `yes` (signed with release key)


Add any additional context that helps a reviewer decide whether to download and test the APK.
