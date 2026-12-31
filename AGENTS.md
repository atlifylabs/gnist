# AGENTS.md — `atlifylabs/gnist`

Inherits global rules from [`../standards/AGENTS.md`](../standards/AGENTS.md) and visual tokens from [`../standards/DESIGN.md`](../standards/DESIGN.md).

## Build & Test
- Unit tests & release APK: `gradle testReleaseUnitTest assembleRelease` (with `ANDROID_HOME` set).
- Device testing: always launch Demo mode (`adb shell am start -n com.kongeskog.car/.MainActivity --ez demo true --ez dark true|false`).

## Repo Invariants
- **Preserve `applicationId = "com.kongeskog.car"`** and existing `Store` / `Vault` BLE vehicle key storage so existing Mudita Kompakt installs upgrade in-place without losing Tesla phone-key pairing.
- Never send live commands to a real vehicle or expose real VINs/locations during testing.
- `CarVisual.kt` resolves `Color.White` -> `palette.canvas` and `Color.Black` -> `palette.ink` dynamically at draw time.
- Never trigger `sync-forum.yml` unless explicitly instructed.
