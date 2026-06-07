# Training Tracker — Android app

A native Android wrapper around the weekly training tracker. The full UI is an
offline HTML/CSS/JS page bundled in `app/src/main/assets/index.html` and shown
in a WebView. Every day lists its full session — the run plus each strength/athletic exercise
with sets and reps — and each exercise is individually checkable. You can log a
run's distance (km) and time, and the app rolls runs up into week / month /
quarter / year distance totals (with pace). Progress is saved on the device with
`localStorage`. No internet permission is requested — fully offline.

## Build it (Android Studio — easiest)

1. Open Android Studio (Koala / Ladybug or newer).
2. **File → Open** and select this `TrainingTracker` folder.
3. Let it finish "Gradle sync" (it downloads Gradle + dependencies the first
   time, so you need internet for this step only).
4. Plug in a phone (USB debugging on) or start an emulator, then press **Run ▶**.
   To get a shareable file instead, use **Build → Build App Bundle(s) / APK(s) →
   Build APK(s)**. The debug APK lands in:
   `app/build/outputs/apk/debug/app-debug.apk`
5. Copy that APK to your phone and install it (allow "install from unknown
   sources" for your file manager).

## Build it (command line)

Requires the Android SDK and a JDK 17. From this folder:

```bash
# one-time, generates the wrapper if you have Gradle installed:
gradle wrapper --gradle-version 8.9
./gradlew assembleDebug
```

## Customize

- **Workout plan**: edit the `PLAN` array near the top of the `<script>` in
  `app/src/main/assets/index.html`.
- **App name**: `app/src/main/res/values/strings.xml`.
- **Colors / icon**: `res/values/colors.xml`, `res/drawable/ic_launcher_*`.
- **Package id**: `applicationId` in `app/build.gradle.kts` and the `namespace`
  (also rename the `com/example/trainingtracker` folder + package line in
  `MainActivity.kt`) before publishing anywhere.

## Notes

- `minSdk` is 26 (Android 8.0) so a single adaptive vector icon covers every
  density — no PNG icon assets needed.
- For a Play Store release you'd sign a release build and likely bump
  `compileSdk`/`targetSdk`; Android Studio will prompt you through both.

## Get the APK without installing anything (GitHub Actions)

This repo ships a workflow at `.github/workflows/build-apk.yml` that builds the
APK on GitHub's servers, so you don't need Android Studio or the SDK locally.

1. Create a new GitHub repository and push this project to it:
   ```bash
   git init && git add . && git commit -m "Training Tracker"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
2. On GitHub, open the **Actions** tab. The "Build APK" job runs automatically
   on the push (or click **Run workflow** to start it manually).
3. When it finishes (~2–4 min), open the run and download the
   **training-tracker-debug-apk** artifact. Inside is `app-debug.apk`.
4. Copy that APK to your Android phone and install it (you'll need to allow
   "install from unknown sources" for your browser/file manager).

The result is a debug-signed APK — perfect for installing on your own device.
For a Google Play release you'd add a release signing config; happy to wire that
up if you go that route.
