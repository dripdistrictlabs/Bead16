# Bead 16 – Android app (Capacitor 9)

The game lives in `www/index.html` (one file, fonts in `www/fonts`). This project wraps it as an offline Android app.

- Package name: `com.dripdistrict.bead16`. It is permanent once you upload to Play, so change it before your first upload if you want a different one.
- Target SDK 37, min SDK 26 (Android 8.0+). Google Play currently requires API 36+.
- Release signing reads `android/keystore.properties` or environment variables. See `keystore.properties.example`.

## Build in Android Studio (easiest)
1. Install Android Studio.
2. Open the `android` folder, not the top folder, and wait for Gradle sync.
3. Choose Build → Generate Signed App Bundle or APK → Android App Bundle.

## Build in GitHub Actions
Add these four repository secrets:
- BEAD16_KEYSTORE_BASE64
- BEAD16_KEYSTORE_PASSWORD
- BEAD16_KEY_ALIAS
- BEAD16_KEY_PASSWORD

Then go to Actions → "Build Android release" → Run workflow.

## Updating the game
1. Replace `www/index.html`.
2. Run `npm install` and then `npx cap sync android` (needs Node 24 or newer).
3. Raise the version code and rebuild.

Font: Baloo 2 by Ek Type, SIL Open Font License 1.1.
