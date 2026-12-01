# Test Log

Only tests actually executed are recorded here. Desk research is listed separately.

## User-reported environment
- Device: Motorola Edge 60 Pro
- Android: 17
- Architecture: ARM64 / aarch64
- RAM: approximately 12 GB (reported)
- PC: unavailable for initial development
- Storage: 221 GB total, 168 GB used, approximately 52 GB available
- Termux: installed

## Termux and SDK audit — 2026-12-02

### Confirmed host tools
| Tool | Result |
|---|---|
| Java | Installed: OpenJDK 17.0.21.1 |
| javac | Installed |
| Gradle | Installed: 9.9.3 |
| Python / Python 3 | Missing in earlier audit |
| Node.js | Missing in earlier audit |
| npm | Missing in earlier audit |
| Git | Missing in earlier audit |
| uv | Missing in earlier audit |

### SDK contents
- `ANDROID_HOME=/data/data/com.termux/files/home/android-sdk`.
- `ANDROID_SDK_ROOT` unset.
- Android platform API 35 present; `platforms/android-35/android.jar` exists (27,092,450 bytes).
- Build Tools directories 34.0.0 and 35.0.0 present.
- Platform-tools directory present and contains an `adb` executable.
- Command-line tools `latest` directory present.
- `sdkmanager --version` executed successfully and returned 12.0.
- sdkmanager emitted: "This version only understands SDK XML versions up to 3 but an SDK XML file of version 4 was encountered." Investigate compatibility before package management.

### Executable architecture tests
Both commands failed at runtime:
- `$ANDROID_HOME/build-tools/35.0.0/aapt2 version` → `cannot execute binary file: Exec format error`.
- `$ANDROID_HOME/platform-tools/adb version` → `cannot execute binary file: Exec format error`.

The user then ran `od -An -t x1 -N 20` on both files. Both outputs began:
`7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00 03 00 3e 00`.
Interpretation: ELF64 little-endian; `e_machine=0x003e` means x86-64. Device is ARM64/aarch64. This confirms CPU architecture mismatch.

### Native Termux command discovery and AAPT2 version test
The user ran a loop checking `aapt2 aapt aidl apksigner zipalign adb`.
- `aapt2` resolves to `/data/data/com.termux/files/usr/bin/aapt2`.
- `aapt`, `aidl`, `apksigner`, `zipalign`, and `adb` were not found on PATH.
- The user executed native `aapt2`, which returned usage/help and listed subcommands including `compile`, `link`, `dump`, `diff`, `optimize`, `convert`, `version`, `apkinfo`, and `daemon`.
- **Version check executed successfully:** `aapt2 version` returned `Android Asset Packaging Tool (aapt) 2.20-android-16.0.0_r4`.
- This confirms a native Termux AAPT2 binary launches on the ARM64 phone. It does not yet prove compatibility with the installed API 35 SDK or the project's eventual Android Gradle Plugin.
- Termux command-not-found suggestions identified package names: `aapt`, `aidl`, `apksigner`, and `android-tools`. The helper also associated `zipalign` with package `aapt`. These are package suggestions only; no package installation was performed or verified.
- SDK `apksigner` and `zipalign` exist but have not been tested.
- `JAVA_HOME=/data/data/com.termux/files/usr/lib/jvm/java-17-openjdk`.

No APK build or signing has succeeded yet.

## Desk research — ARM64 Termux build tooling (2026-12-02)

Candidate sources discovered; none installed or device-tested by AI Fusion:
1. `arriRgb31/aapt2-termux` — MIT licensed native ARM64 AAPT2 for Termux, based on AOSP, reports validation on Android 15/ARM64/Termux. Source: https://github.com/arriRgb31/aapt2-termux
2. `amirghm/android-sdk-tools-arm64` — Apache-2.0 project with AOSP ARM64 tools and separate Android/Termux (Bionic) and Linux/PRoot (glibc) builds. Source: https://github.com/amirghm/android-sdk-tools-arm64
3. `Xtratter/termux-android-build` — GPL-3.0 setup project documents Termux-native aapt/aapt2/apksigner and a phone-based Gradle flow. Its setup script can modify packages, SDK, Gradle configuration, and signing keys; do not execute it wholesale without inspection. Source: https://github.com/Xtratter/termux-android-build

Android's official AAPT2 documentation confirms AAPT2 is part of Android Gradle Plugin resource compilation/packaging: https://developer.android.com/tools/aapt2

## Project status
OpenJarvis has been deleted by the user and is explicitly not wanted. It is excluded from AI Fusion; do not reinstall or restore it.

No Android runtime, app build, guest APK, provider adapter, or Termux bridge tests have been executed for AI Fusion yet.

## Next test
Inspect the SDK `apksigner` wrapper safely (read its first few lines; do not execute it yet), then inspect the `zipalign` file type/ELF architecture before choosing compatible Termux packages.