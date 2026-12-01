# Test Log

Only tests actually executed are recorded here. Desk research is not a device test.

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
| Python / Python 3 | Missing |
| Node.js | Missing |
| npm | Missing |
| Git | Missing |
| uv | Missing |

### SDK contents
- `ANDROID_HOME=/data/data/com.termux/files/home/android-sdk`.
- `ANDROID_SDK_ROOT` unset.
- Android platform API 35 present; `platforms/android-35/android.jar` exists (27,092,450 bytes).
- Build Tools directories 34.0.0 and 35.0.0 present.
- Platform-tools directory present and contains an `adb` executable.
- Command-line tools `latest` directory present.
- `sdkmanager --version` executed successfully and returned 12.0.
- sdkmanager emitted: "This version only understands SDK XML versions up to 3 but an SDK XML file of version 4 was encountered." Investigate compatibility before package management.

### Executable compatibility tests
| Test | Result |
|---|---|
| `$ANDROID_HOME/build-tools/35.0.0/aapt2 version` | **Failed**: cannot execute binary file: Exec format error |
| `$ANDROID_HOME/platform-tools/adb version` | **Failed**: cannot execute binary file: Exec format error |
| `android.jar` presence | Passed (file exists; not yet used in a build) |
| `apksigner` presence | File exists; execution not tested |
| `zipalign` presence | File exists; execution not tested |
| Gradle | `gradle --version` succeeded; Gradle 9.9.3, JVM 17.0.21.1, Linux aarch64 |

**Interpretation:** SDK components are present on disk, but the standard host binaries tested are not executable in this Termux environment. Their ELF formats have not yet been inspected, so do not assume a specific host architecture. No APK build or signing has succeeded yet.

## Project status
OpenJarvis has been deleted by the user and is explicitly not wanted. It is excluded from AI Fusion; do not reinstall or restore it.

No Android runtime, app build, guest APK, provider adapter, or Termux bridge tests have been executed for AI Fusion yet.

## Next test
Inspect the binary formats of `aapt2` and `adb` (for example with an available `file` or `readelf` tool), then identify a Termux-compatible Android build/signing toolchain. Do not install a large collection of packages until a build strategy is selected.
