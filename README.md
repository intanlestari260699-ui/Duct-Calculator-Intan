# Ducting Calculator — APK-ready bundle

This bundle contains a small React web app (Vite) and instructions to produce an Android APK using **Capacitor**. 
I cannot compile the APK here (Android SDK / Gradle not available), but this package is *ready-to-build* on your machine or in CI.

## What I included
- `ducting-web/` — Vite + React web app. Run `npm run build` to produce `/dist`.
- `capacitor.config.json` — Capacitor config to wrap the web build.
- `README` (this file) with step-by-step local build & CI template.

## Local build steps (recommended)
1. Install Node.js (>=16) and npm.
2. In this folder open terminal at `ducting-web`:
   ```bash
   cd ducting-web
   npm install
   npm run build
   ```
   This creates `ducting-web/dist` with the static site.
3. Install Capacitor globally (or use npx):
   ```bash
   npm install --save @capacitor/core @capacitor/cli
   npx cap init ducting-app com.example.ductingapp --web-dir=dist
   ```
   (If `capacitor.config.json` already exists, ensure `webDir` is `dist`)
4. Add Android platform:
   ```bash
   npx cap add android
   ```
5. Copy web build to native project and open Android Studio:
   ```bash
   npx cap copy android
   npx cap open android
   ```
6. In Android Studio: build an APK (Build → Build Bundle(s) / APK(s) → Build APK(s)).
   - Or run on device/emulator.

### Notes
- Android Studio must be installed with required SDKs and build tools (e.g., API 33+).
- If you prefer Cordova or other wrappers, you can adapt the `dist` folder accordingly.

## GitHub Actions CI (example)
You can build the APK in CI using a workflow that installs the Android SDK and Gradle. Below is a simplified template (`.github/workflows/android-build.yml`):

```yaml
name: Build APK
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'
      - name: Install Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
      - name: Install dependencies and build web
        working-directory: ducting-web
        run: |
          npm ci
          npm run build
      - name: Install Android SDK
        uses: reactivecircus/android-emulator-runner@v2
        with:
          api-level: 33
          target: default
          arch: x86_64
      - name: Add Capacitor Android (install @capacitor/cli if needed)
        run: |
          npm install --prefix ducting-web @capacitor/cli @capacitor/core
          cd ducting-web
          npx cap add android || true
          npx cap copy android
      - name: Build Android (Gradle)
        run: |
          cd android
          ./gradlew assembleRelease
        working-directory: ducting-web/android
      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: app-release-apk
          path: ducting-web/android/app/build/outputs/apk/release/app-release.apk
```

Adjust workflow steps as needed; CI environment setup for Android is non-trivial and may require caching and SDK manager steps.

## Support
If you want, I can:
- create a ZIP that includes a `capacitor.config.json` and example files (already included in this bundle),
- provide a customized `build.gradle` tweaks or Play Store manifest template,
- or generate a GitHub repo structure for you.

---
