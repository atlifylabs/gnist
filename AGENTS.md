# Gnist — Repository Agent Rules

Follow [`atlifylabs/standards`](https://github.com/atlifylabs/standards).

- **Name:** Gnist (*spark* in Norwegian; formerly Calm Car; appears as **Car** on the phone)
- **License:** Apache-2.0
- **Android `applicationId`:** Keep `com.kongeskog.car` + existing keystore so live BLE car key pairings upgrade seamlessly.
- **Tesla Public Key Continuity:** Keep `kompakt-car.vercel.app` active (or dual-hosted on `gnist.atlify.com`) for existing paired vehicles.
- **Hardware Safety:** Never send unlock/frunk/start commands to a real vehicle without explicit user approval.
- **Build & Test:** `gradle testReleaseUnitTest`
- **Privacy:** Commit strictly as `kongeskog <330192975+kongeskog@users.noreply.github.com>`. Never commit `command-key.pem`, `com.tesla.3p.public-key.pem`, `keystore.properties`, `release.keystore`, or `local.properties`.
