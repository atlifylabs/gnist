# <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/atlifylabs/standards/main/assets/logos/gnist-dark.svg"><img src="https://raw.githubusercontent.com/atlifylabs/standards/main/assets/logos/gnist-light.svg" width="40" height="40" align="center" alt=""></picture> Gnist (Spark)

> Use your Android phone as an offline Bluetooth key for a compatible car. A minimalist E-Ink remote gives you quick access to locks, climate and charging.

[atlify.com/gnist](https://atlify.com/gnist) · [Releases](https://github.com/atlifylabs/gnist/releases/latest) · `Apache-2.0`

---

## Architecture

Gnist routes vehicle reads and commands behind the `CarLink` interface in `Model.kt`:

| Path | Responsibility |
|---|---|
| `NearData.kt` | Direct offline Bluetooth Low Energy transport (`CarLink`) using Tesla's signed Vehicle Command Protocol |
| `Fleet.kt` | Optional Tesla Fleet API transport via a user-owned developer app, with an internal monthly spending brake ($9/$10) |
| `Protocol.kt` | Session establishment and command signing (`ProtocolTest` verifies Tesla's published test vectors) |
| `Model.kt` | `CarLink` seam and `parseState` state parser shared across BLE and Fleet API |
| `app/src/main/proto/` | Upstream Tesla Vehicle Command Protocol definitions (`UPSTREAM` tracks the pinned commit; refresh with `tools/update-protos.sh`) |
| `passive.proto` | Unlock-on-approach messages kept separate from upstream proto refreshes |
| `tools/tesla.py` | Helper CLI to register a user-owned Fleet API domain across North America and Europe |

## Quickstart

Requires JDK 17+ and Android SDK (platform 35, build-tools `34.0.0`).

```bash
# Protocol test vectors, command encodings, and state parsing tests
gradle testReleaseUnitTest

# Release APK (uses debug signing if keystore.properties is absent)
gradle assembleRelease

# Only upgrade with the same signing key as the installed app
adb install -r app/build/outputs/apk/release/app-release.apk
```

A debug key cannot replace a production signature. If the installer rejects the APK, keep the existing installation and its BLE keys intact. Use a compatible signed release or a separate test device.

Launch with a synthetic demo vehicle.

```bash
adb shell am start -n com.atlify.gnist/.MainActivity --ez demo true
```

## Vehicle compatibility and account setup

Gnist uses the Tesla Vehicle Command Protocol. The Bluetooth key requires a car that supports phone key pairing. The app includes illustrations for Model 3, Model Y, Model S, Model X and Cybertruck.

Bluetooth pairing works without a Tesla account. For remote access, open [the setup helper](tools/tesla.py) on your computer and read the configuration example at the top of the file. It lists the settings for your own developer app and the steps for hosting the public key, registering the domain and linking your phone.

Run `python3 tools/tesla.py doctor` to see which steps are missing. It checks configured services and the connected phone without sending vehicle commands. Keep `local.properties` and private keys out of Git.

## Technical Notes

- **Android ID** `com.atlify.gnist` installs separately from earlier packages. Keep a working vehicle key available and pair the new app before retiring the old one.
- **Independent project:** Gnist is not affiliated with or endorsed by Tesla or Mudita.
- **Screenshots:** [atlify.com/gnist](https://atlify.com/gnist) uses paired light and dark demo captures from [the website repository](https://github.com/atlifylabs/web/tree/main/public/media/gnist).

## License

Apache-2.0. See [LICENSE](./LICENSE). Upstream protocol definitions in `app/src/main/proto/` are Tesla's under Apache-2.0.
