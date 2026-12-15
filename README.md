# Chess Quest

A 50-level story chess game. Climb from the Village Square to the Throne of Kings against opponents that get stronger every level. Three looks to switch between: Minimal, Gothic and Modern.

## What's inside

- `www/` — the complete game (one `index.html`, plus offline support and icons)
- `assets/` — app icon and splash screen used to build the Android app
- `.github/workflows/android-apk.yml` — builds the Android APK for you on GitHub, free
- `.github/workflows/web-app.yml` — publishes the game as an installable web app (desktop and mobile)
- `capacitor.config.json`, `package.json` — Android app settings (app name, id, colours)

## Get the Android APK (no Android Studio needed)

1. Create a free account at github.com, then click **New repository**. Name it `chess-quest`, set it to Public, and create it.
2. On the new repository page click **uploading an existing file**, then drag in **everything inside this folder** (including the hidden `.github` folder — on Windows/Mac, enable "show hidden files" first, or upload the `.github` folder separately). Click **Commit changes**.
3. Open the **Actions** tab. The "Build Android APK" job starts automatically and takes about 5–8 minutes.
4. When it shows a green tick, open **Releases** (right side of the repository home page). Download `ChessQuest.apk`.
5. Open the APK on your phone. Android will ask you to allow installing apps from this source; allow it once, then install.

Every time you change something and commit, a new APK is built and published as a new release.

## Install on desktop and iPhone (web app)

1. In the same repository go to **Settings → Pages**, and under "Source" choose **GitHub Actions**.
2. Go to **Actions**, open "Publish web app", and click **Run workflow** (it also runs on every commit).
3. Your game is now live at `https://YOUR-USERNAME.github.io/chess-quest/`.
4. **Windows / Mac / Linux:** open that link in Chrome or Edge, then click the install icon in the address bar (or the game's own **Install app** button). It opens in its own window like a normal program.
5. **iPhone / iPad:** open the link in Safari → Share → **Add to Home Screen**.
6. **Android without the APK:** open the link in Chrome → menu → **Install app**.

After the first load the game works fully offline.

## Build the APK on your own computer (optional)

Needs Node.js 20+, Java 21 and Android Studio (for the Android SDK).

```
npm install
npx cap add android
npx @capacitor/assets generate --android
npx cap sync android
cd android && ./gradlew assembleDebug
```

The APK appears at `android/app/build/outputs/apk/debug/app-debug.apk`.

## Publishing to the Play Store

The workflow builds a *debug* APK, which is ideal for sharing and testing. For the Play Store you need a signed release build (an `.aab`): open the `android` folder in Android Studio → Build → Generate Signed Bundle, and keep your signing key safe.

## Changing things

- **App name / id:** edit `capacitor.config.json` (`appName`, `appId`).
- **Icon and splash:** replace the images in `assets/` (icon 1024×1024, splash 2732×2732).
- **Game:** everything lives in `www/index.html` — opponents and quotes are in the `CH` list, difficulty curve is in `levelParams`.
