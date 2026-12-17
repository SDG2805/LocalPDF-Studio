# Building LocalPDF Studio for Offline HTML, Windows (.exe), and Android (.apk)

All PDF processing runs 100% locally on your device—no servers, no login, no usage limits.

## 1. Standalone Offline HTML File (Ready Now)
The file `public/localpdf-offline.html` bundles the entire app plus `pdf-lib`, `PDF.js` (with inline Blob worker), and `JSZip` into one `.html` file.
- You can download it directly from the **Offline HTML, .exe & .apk** button inside the app, or regenerate it anytime with:
  ```bash
  node scripts/build-single-html.mjs
  ```

## 2. Automatic Builds via GitHub Actions (Easiest for .exe & .apk)
1. Push this project to a GitHub repository.
2. Open the **Actions** tab and run **Build Windows (.exe) & Android (.apk)**.
3. Download the compiled `localpdf-windows-exe`, `localpdf-android-apk`, and `localpdf-offline-html` artifacts directly from the workflow run.

## 3. Build Windows `.exe` Locally
Requires Node.js 20+ on Windows:
```bash
mkdir -p packaging/electron/www
cp -r public/* packaging/electron/www/
cd packaging/electron
npm install
npm run build:win
```
Your portable and installer `.exe` files appear in `packaging/electron/dist/`.

## 4. Build Android `.apk` Locally (Smartphones & Tablets)
Requires Node.js 20+, Java 17, and Android Studio / Android SDK:
```bash
mkdir -p packaging/android/www
cp -r public/* packaging/android/www/
cd packaging/android
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```
Your `.apk` appears in `packaging/android/android/app/build/outputs/apk/debug/app-debug.apk`.
(For a Play Store / signed release APK, open `packaging/android/android` in Android Studio and use **Build → Generate Signed Bundle / APK**.)
