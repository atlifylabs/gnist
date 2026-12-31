# Gnist

Offline-first Bluetooth Low Energy Tesla phone key and E-Ink remote for Android and the Mudita Kompakt.

- **Website & screenshots:** [atlify.com/gnist](https://atlify.com/gnist)
- **Releases:** [github.com/atlifylabs/gnist/releases](https://github.com/atlifylabs/gnist/releases/latest)
- **License:** Apache-2.0

*Gnist* means "spark" in Norwegian. Gnist is an independent project and is not affiliated with or endorsed by Tesla or Mudita. Screenshot assets live under `docs/screenshots/` for the website.

> **Package continuity:** The Android `applicationId` remains `com.kongeskog.car` (and launcher label `Car`) so existing installations upgrade in place without re-pairing Bluetooth phone keys.

## Transport Architecture

Gnist supports two transports behind the `CarLink` seam in `Model.kt`:

1. **Bluetooth Low Energy (`NearData.kt`):** Direct phone-to-car communication using Tesla's signed Vehicle Command Protocol (`app/src/main/proto`, plus `passive.proto` for unlock on approach). No account, internet connection, or API fees required.
2. **Tesla Fleet API (`Fleet.kt`):** Optional remote connectivity through a user-owned Tesla developer app, with an internal monthly spending guard that stops billed reads at $9 and commands at $10.

When both are configured, Bluetooth is preferred while the car is nearby and Fleet API is used remotely.

## Key Source Files

- `app/src/main/proto/`: Tesla's upstream Vehicle Command Protocol definitions (`UPSTREAM` tracks the pinned commit; run `tools/update-protos.sh` to refresh).
- `passive.proto`: Unlock-on-approach messages kept separate from upstream proto refreshes.
- `Protocol.kt`: Session establishment and command signing (`ProtocolTest` verifies Tesla's published test vectors).
- `Fleet.kt`: Fleet API endpoints and token refresh.
- `Model.kt`: `CarLink` interface and `parseState` parser shared by both Fleet API and Bluetooth responses.
- `tools/tesla.py`: Helper CLI to register a user-owned Fleet API domain across North America and Europe.

## Build & Test

Requires JDK 17+ and Android SDK (platform 35, build-tools `34.0.0`).

```bash
# Unit tests (protocol test vectors, command encodings, state parsing)
gradle testReleaseUnitTest

# Release APK (uses debug signing if keystore.properties is absent)
gradle assembleRelease

# Install over an existing build without losing paired keys
adb install -r app/build/outputs/apk/release/app-release.apk
```

### Demo Mode (No Vehicle Required)

Launch with a synthetic vehicle for UI testing or screenshot capture without modifying stored data:

```bash
adb shell am start -n com.kongeskog.car/.MainActivity --ez demo true
```

## License

Apache-2.0. See [LICENSE](LICENSE). Upstream protocol definitions in `app/src/main/proto` are Tesla's under Apache-2.0.
