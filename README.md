# COSMO GAME STORE

Native Android application (`v1.0.1v`, versionCode `2`) for **Itch.io Store** (`https://itch.io/games/platform-android/tag-adult`) and **Cosmo Game Store** (`https://cosmo-game-store-adult.pages.dev/`, switchable from the top-bar menu), with native downloads for all HTTPS file types, an **Image** (Xvcomic) comic catalog and reader tab, and a Material 3 Settings screen.

Repository: `tata125125tata-tech/cosmo-last-ver`

## Direct Debug APK Download

Once the GitHub Actions workflow runs on `main`/`master`, a `v*` tag, or via **Run workflow**, the latest debug APK is available directly at:

- **Latest Direct APK:** `https://github.com/tata125125tata-tech/cosmo-last-ver/releases/latest/download/cosmo-game-store-debug.apk`
- **SHA-256 Checksum:** `https://github.com/tata125125tata-tech/cosmo-last-ver/releases/latest/download/cosmo-game-store-debug.apk.sha256`
- **All Releases:** `https://github.com/tata125125tata-tech/cosmo-last-ver/releases`

## Automated GitHub Actions Workflow

The workflow at `.github/workflows/build-debug-apk.yml` automatically:

1. Sets up JDK 21, Android SDK (accepting licenses), and Gradle `9.3.1`.
2. Restores `debug.keystore` from `debug.keystore.base64` (preserving consistent debug signing).
3. Runs `ExampleUnitTest` and builds `:app:assembleDebug`.
4. Uploads `cosmo-game-store-debug.apk` and its `.sha256` checksum as a 30-day workflow artifact.
5. Creates or updates a GitHub Release (`latest-debug` on branch pushes, or the pushed `v*` tag) marked as `latest` for direct APK downloads.

## Local Build

```bash
base64 -d debug.keystore.base64 > debug.keystore
gradle :app:assembleDebug
```

Output APK: `app/build/outputs/apk/debug/app-debug.apk`
