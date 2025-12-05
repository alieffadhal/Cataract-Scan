# Installing the APK (quick guide)

Prerequisites
- An Android device or emulator with USB debugging enabled.
- `adb` installed and available in your PATH. On Windows you can get it from the Android SDK Platform Tools.

Basic install
1. Connect the device and make sure `adb devices` lists it.
2. From a terminal run:

```powershell
adb install -r "releases\cataract_scan-v1.0.0-release.apk"
```

Notes
- `-r` replaces an existing package with the same id while keeping its data.
- If you see an "INSTALL_FAILED_VERSION_DOWNGRADE" error, you need to uninstall the previous app first:

```powershell
adb uninstall com.example.cataract_scan
adb install "releases\cataract_scan-v1.0.0-release.apk"
```

Verifying the APK
- To calculate SHA256 on Windows (PowerShell):

```powershell
Get-FileHash .\releases\cataract_scan-v1.0.0-release.apk -Algorithm SHA256
```

- To see signing information:

```powershell
apksigner verify --print-certs .\releases\cataract_scan-v1.0.0-release.apk
```

Troubleshooting
- If `adb` cannot see the device, ensure USB debugging is enabled and the device trusts the host.
- For large APKs or slow connections, use `adb push` then `adb shell pm install -r /sdcard/<apk>`.

Security note
- Only install APKs you trust. When sharing in Git, consider whether storing signed binaries in the repo fits your workflow; GitHub Releases can be cleaner for large binaries.
