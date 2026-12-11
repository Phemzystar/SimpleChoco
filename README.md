# SimpleChoco

SimpleChoco is an offline-first quiz app with JSON question-bank import from local files and URLs. It supports single-answer MCQs, multiple-select questions, and true/false questions. Imported banks and attempt scores are stored in browser/WebView local storage.

## Quick use (web/PWA)
Open `web/index.html` in a modern browser or serve the `web` folder from a static web server. On Android Chrome, use **Add to Home screen** to install the PWA. The service worker caches the app shell; imported question banks are stored locally in that browser profile.

## Build the Android APK
The `android` folder is an Android Studio project. Open that folder in Android Studio (recent version), allow Gradle sync, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**. The debug APK will be at `android/app/build/outputs/apk/debug/app-debug.apk`.

Requirements: Android Studio, JDK 17, Android SDK Platform 35, Android Gradle Plugin 8.7.3. The project uses a native Android WebView wrapper around the bundled app. The app needs internet access only for URL imports; local JSON import and stored question banks work offline.

## JSON schema
Top-level fields:
- `title` (string, recommended)
- `subject` (string, optional)
- `questions` (non-empty array)

Each question:
- `id` (string or number, optional)
- `type`: `single`, `multiple`, or `truefalse`
- `question`: question text
- `options`: array of option strings
- `answer`: zero-based option index for `single`/`truefalse`, or array of zero-based indices for `multiple`
- `explanation`: optional explanation shown during review

Example: see `sample-questions.json`.

For URL import, the host must serve valid JSON and permit cross-origin browser requests (CORS). For Android, URLs must use HTTPS.

## Notes
- Importing a bank with the same title prompts before replacing it.
- Question banks and quiz attempt summaries are saved on the device using local storage.
- This initial release has no account sync or cloud backup. Clearing app data can erase locally stored banks and results; keep your original JSON files as backups.

## Build without Android Studio (GitHub Actions)
1. Create a free GitHub account and a new repository.
2. Upload the contents of this project ZIP to the repository (keep the `.github` folder; enable showing hidden files if needed).
3. Open the repository's **Actions** tab. If prompted, enable workflows.
4. Select **Build SimpleChoco APK** and choose **Run workflow**.
5. When the run finishes successfully, open it and download the **SimpleChoco-debug-apk** artifact. Extract it to get `app-debug.apk`, then install it on your Android phone. You may need to allow installation from that browser or file manager.

This workflow compiles the Android project on GitHub's cloud runner; Android Studio is not needed on your phone or computer.
