# MAYA AI Hybrid Starter — v0.2

Android starter project for the Redmi 13C (Android 14).

## Included in this prototype
- Bengali-first Compose interface.
- Basic internet connectivity detection (validated internet).
- Online/offline status indicator.
- Local knowledge notebook stored on-device using app-private SharedPreferences.
- A simple keyword-match answer function that can retrieve saved lessons while offline.
- Android speech recognition request configured to prefer offline recognition where supported.
- Bengali text-to-speech using the installed Android TTS engine.

## Important limitations — this is not yet the finished Maya AI
- The current offline answer engine is a simple keyword matcher, NOT a generative AI model.
- The online AI service/backend has not been connected yet. Network status detection alone does not provide online AI.
- No on-device language model has been bundled. A compatible small quantized model must be selected, tested for speed/RAM/storage, and integrated.
- Speech recognition and Bengali TTS offline availability depends on the language packs and engines installed on the phone.
- App control, wake word, background microphone, web/video research, and skill execution are not implemented.
- No APK is included. Build this project in Android Studio to produce an APK.

## Build
1. Install Android Studio and Android SDK Platform 35.
2. Open this folder in Android Studio and sync Gradle.
3. Connect the Redmi 13C with USB debugging enabled.
4. Use Build > Build Bundle(s) / APK(s) > Build APK(s).

Minimum Android version: 8.0 (API 26). Target SDK: 35.

## Privacy
Knowledge entries are stored in app-private local storage. The app currently does not upload those entries. Before adding online AI, implement a secure backend and send only the context needed for a request. Never hardcode a private API key into the Android APK.
