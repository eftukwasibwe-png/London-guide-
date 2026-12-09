# nook for Android

A small Capacitor app that opens the live nook site (https://eftukwasibwe-png.github.io/London-guide-/) full screen, with Android-style bottom navigation (Matches, Map, Postcodes, Shortlist, Answers). Because it loads the live site, every change merged to `main` shows up in the app without a new install.

## How it's built

GitHub Actions (`.github/workflows/android.yml`) builds it whenever `app/` changes on `main`, or when you run the workflow by hand (Actions → Android app → Run workflow). Each run on `main` publishes a GitHub Release with:

- `nook.apk`: install this on a phone.
- `nook.aab`: the bundle to upload to the Google Play Console.

## Signing

If the repository has the secrets `NOOK_KEYSTORE_B64` (a base64 keystore with alias `nook`) and `NOOK_KEYSTORE_PASSWORD`, releases are signed with that key, so new versions install over old ones. Without them each build is signed with a throwaway debug key, and you need to uninstall the old app before installing a new APK. Play Store uploads need a real key.

## Pieces

- `capacitor.config.json`: points the app at the live site and adds `nookApp/1` to the user agent, which the site uses to switch on the bottom navigation (see the `.app` styles in `index.html`).
- `www/offline.html`: shown when the phone has no connection.
- `assets/`: source images for the icon and splash screen (`npx capacitor-assets generate --android`).
- `android/`: the native project.

To build locally: Node 24, JDK 21 and the Android SDK, then `npm ci && npx cap sync android && cd android && ./gradlew assembleDebug`.
