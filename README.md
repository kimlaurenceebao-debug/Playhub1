# PLAYHUB Android app

## What's here
- `www/` — the app (index.html, app.css, app.js, manifest, icon).
- `android/` — the native Android project (Capacitor). Open this folder in Android Studio.
- `capacitor.config.json` — app id `com.playhub.app`, name PLAYHUB.

## Build the APK (on your computer)
1. Install Node.js 18+ and Android Studio (includes the Android SDK).
2. In this folder run: `npm install` then `npx cap sync android`.
3. Open `android/` in Android Studio and let Gradle sync.
4. Build > Build Bundle(s) / APK(s) > Build APK(s). The debug APK is at
   `android/app/build/outputs/apk/debug/app-debug.apk`.
5. For Play Store release: Build > Generate Signed Bundle / APK, and create your own upload key.

## Before public launch (required by the security spec)
- The demo PIN in `www/app.js` (`DEMO_PIN`) must be removed. The PIN must be verified on a server with rate limiting, never stored or checked only on the device.
- Parent accounts, child linking, purchase lock and activity logs need a backend.
- Complete COPPA / Philippines Data Privacy Act review before collecting any child data.

## Demo
- Demo parent PIN: **123456**
- Five wrong PIN attempts lock Adults mode, and the lock doubles each time.
- Leaving the app returns to Kids mode and requires the PIN again.
