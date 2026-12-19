# Sandeep AI — Android MVP starter

A native Android / Kotlin / Jetpack Compose starter for a personal assistant dashboard.

## Included in this prototype
- Home dashboard and typed command entry
- Local task list (in-memory only; it resets when the app process/data is cleared)
- Orthopaedic department work-template shortcuts
- Manual stock holding entry and cost-value calculation
- Approval dialog before proposed external actions

## Not yet implemented
- AI model/API connection
- Actual voice input/output
- Persistent database and scheduled Android notifications
- Gmail / Google Calendar OAuth integrations
- CSV file picker/import
- Broker API integration or live stock prices
- APK signing, device testing, accessibility and production security review

## Build
1. Install Android Studio (latest stable) and Android SDK 35.
2. Open this folder as a project.
3. Allow Gradle sync.
4. Connect an Android device with USB debugging enabled, or use an emulator.
5. Run the `app` configuration.

To create an APK: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
Debug APK output is normally under `app/build/outputs/apk/debug/`.

## Security and financial integrations
Do not store broker passwords, PINs, OTPs, or API secrets in the app. Broker connectivity must use the broker's official OAuth/API flow and read-only scopes first. No order placement is included. Email sending, calendar changes, and other external actions should require explicit user confirmation.

## Suggested next engineering steps
1. Add Room database for tasks and holdings.
2. Add Android SpeechRecognizer and TextToSpeech with runtime permission handling.
3. Add WorkManager/AlarmManager reminders with notification permission handling.
4. Add OAuth-based Gmail and Google Calendar connectors.
5. Add CSV import with user-selected files.
6. Add one broker integration only after selecting the broker and confirming its official API capabilities.
