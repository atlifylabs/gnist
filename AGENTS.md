# AGENTS.md — `atlifylabs/gnist`

Inherits global rules from [`../standards/AGENTS.md`](../standards/AGENTS.md) and visual tokens from [`../standards/DESIGN.md`](../standards/DESIGN.md).

## Build & Test
- Unit tests & release APK: `gradle testReleaseUnitTest assembleRelease` (with `ANDROID_HOME` set).
- Device testing: always launch Demo mode (`adb shell am start -n com.atlify.gnist/.MainActivity --ez demo true --ez dark true|false`).

## Repo Invariants
- **Preserve `applicationId = "com.atlify.gnist"`** and existing `Store` / `Vault` BLE vehicle key storage within this application. This ID starts a separate installation. Never import another application’s key material.
- Never send live commands to a real vehicle or expose real VINs/locations during testing.
- `CarVisual.kt` resolves `Color.White` -> `palette.canvas` and `Color.Black` -> `palette.ink` dynamically at draw time.
- Never trigger `sync-forum.yml` unless explicitly instructed.
