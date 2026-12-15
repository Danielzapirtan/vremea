# Vremea

Vremea is available as the original static web app (`index.html`) and as a native Android app in `android/`.

## Build the Android APK

The Android app uses native Java views, Android location permissions, and the Open-Meteo API without an API key.

```bash
cd android
./gradlew assembleDebug
```

The debug APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`.
Install it on a connected device with:

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```
