# CampusPark — Build and Run Instructions

CampusPark is the Pixel People HCI semester project. It uses React and Vite for the web app and Capacitor for the Android app. The same source code supports both versions.

## 1. Prerequisites

- Node.js 22 and npm. This project was built with Node.js 22.23.1 and npm 10.9.8.
- An internet connection for the first dependency installation and Android SDK/Gradle downloads.
- For Android: Android Studio, JDK 21, and the Android SDK packages below.

No backend server, database, account, API key, or `.env` file is required. The app stores settings and schedules on the device. Parking availability and navigation movement are simulated; see `README.md` for scope and data attribution.

Extract the project ZIP first. Open a terminal in the extracted `CampusPark` folder, which contains `package.json`.

## 2. Run in a browser

```sh
npm ci
npm run dev
```

Open the URL printed in the terminal, usually `http://localhost:5173`. Keep the terminal running while using the app. Press Ctrl+C to stop the development server.

To generate the production web build:

```sh
npm run build
```

The output is in `dist/`. Use `npm run dev` for local evaluation rather than opening `dist/index.html` directly.

## 3. Run on an Android emulator

1. Install Android Studio and JDK 21.
2. In Android Studio's SDK Manager, install:
   - Android SDK Platform 35 (Android 15).
   - Android SDK Build-Tools 34.0.0, used by this project's Android Gradle Plugin.
   - Android SDK Platform-Tools.
   - Android Emulator and an Android 15 / API 35 phone system image appropriate for your computer's architecture.
3. From the project root, run:

   ```sh
   npm ci
   npm run android:sync
   ```

4. In Android Studio, choose **Open** and select the project's `android` folder. Trust the project if prompted.
5. In **Settings > Build, Execution, Deployment > Build Tools > Gradle**, set **Gradle JDK** to JDK 21. New Studio versions may bundle a different Java version; select JDK 21 explicitly for this project.
6. Allow Gradle sync and any SDK downloads to finish.
7. Open **Device Manager**, create a phone using the Android 15 / API 35 image, and start it. Enable hardware virtualization on your computer if the emulator reports that acceleration is unavailable.
8. Select the **app** run configuration and the running emulator, then click **Run**.

The Linux development machine was tested with a phone emulator using 4 CPU cores, 4 GB RAM, and a 720 × 1600 display. A standard Android Studio phone profile also works as a starting point; resources depend on the host computer. The first boot may take several minutes.

After changing web code, run `npm run android:sync` from the project root, then run the app again in Android Studio. A running Vite server is not required for the Android app.

## 4. Build an installable debug APK

Complete the Android setup above first. From the project root:

```sh
npm ci
npm run android:sync
cd android
```

On Linux or macOS, with `JAVA_HOME` pointing to JDK 21:

```sh
bash ./gradlew assembleDebug
```

On Windows PowerShell, with `JAVA_HOME` pointing to JDK 21:

```powershell
.\gradlew.bat assembleDebug
```

If the command-line build cannot find the SDK, open the `android` folder in Android Studio to configure it, or set `ANDROID_HOME` to your local SDK installation. Do not copy another computer's `local.properties` file.

The APK is created at:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

This debug APK is suitable for course evaluation. It is not a signed release for Google Play publication.

## 5. Run the automated checks

From the project root after `npm ci`:

```sh
npm test
```

The tests cover parking rules, schedules, availability estimates, and destination recommendations. They do not replace participant usability or accessibility testing.

## 6. Suggested demonstration

1. Launch the app and choose **Zone A** as the parking permit.
2. Add **COSC 3360 Human Computer Interaction**, Tuesday and Thursday, **15:30–16:45**, **Center for Instruction**, room **CI 122**. Alternatively, finish setup and use **Choose a building** to demonstrate parking without depending on the current class schedule.
3. Open Parking, select a destination, and start navigation.
4. Compare the standard and aerial map views, report an occupied spot, and confirm **I've parked**.

## 7. Source package contents

- `src/`: React screens, styling, parking logic, route data, and tests.
- `public/` and `branding/`: bundled imagery and artwork.
- `android/`: native Android project and Gradle wrapper.
- `package.json` and `package-lock.json`: scripts and dependency versions.
- `README.md`: app behavior, limitations, and data sources.
- `BUILD_INSTRUCTIONS.md`: this guide.

The source ZIP excludes generated dependencies, build outputs, IDE settings, SDK installations, and machine-specific paths. The commands above regenerate the required build files. An APK can be submitted separately for convenient installation, but it does not replace the source ZIP.
