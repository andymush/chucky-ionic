# Mobile Build Instructions

## Overview
This application has been updated with modern dependencies and Android configurations to ensure compatibility with current mobile devices.

## Updates Made

### Dependencies Updated
- **Capacitor**: 3.6.0 → 6.1.2
- **Ionic Vue**: 6.x → 8.3.2
- **Vue**: 3.2.21 → 3.5.12
- **Android Gradle Plugin**: 4.2.1 → 8.7.3
- **Gradle Wrapper**: 7.0 → 8.11
- All dev dependencies updated to latest compatible versions

### Android Configuration Updated
- **compileSdkVersion**: 30 → 35 (Android 15)
- **targetSdkVersion**: 30 → 35 (Android 15)
- **minSdkVersion**: 21 → 22
- Replaced deprecated `jcenter()` with `mavenCentral()`
- Added `namespace` declaration for modern AGP compatibility
- Updated all AndroidX library versions to latest

## Prerequisites

1. **Node.js**: v18 or higher (currently using v22.21.0)
2. **Java Development Kit (JDK)**: Version 17 or higher
3. **Android Studio** or **Android SDK Command-line Tools**
4. **Android SDK** with the following components:
   - Android SDK Platform 35 (Android 15)
   - Android SDK Build-Tools 35.0.0 or higher

## Building the Application

### 1. Install Dependencies
```bash
npm install --legacy-peer-deps
```

### 2. Build Web Assets
```bash
npm run build
```

### 3. Sync Capacitor
```bash
npx cap sync android
```

### 4. Build Android APK

#### Option A: Using Gradle (Command Line)
```bash
cd android
./gradlew assembleDebug
```

The APK will be generated at:
`android/app/build/outputs/apk/debug/app-debug.apk`

#### Option B: Using Android Studio
1. Open the `android` folder in Android Studio
2. Wait for Gradle sync to complete
3. Build → Build Bundle(s) / APK(s) → Build APK(s)

### 5. Build Release APK (For Production)
```bash
cd android
./gradlew assembleRelease
```

**Note**: You'll need to configure signing keys for release builds. See [Android documentation](https://developer.android.com/studio/publish/app-signing) for details.

## Installing on Device

### Install Debug APK
```bash
# Using ADB
adb install android/app/build/outputs/apk/debug/app-debug.apk

# Or transfer the APK file to your device and install manually
```

### Troubleshooting

#### Gradle Build Fails
- Ensure you have JDK 17 or higher installed
- Check that `JAVA_HOME` environment variable is set correctly
- Clear Gradle cache: `cd android && ./gradlew clean`

#### App Won't Install on Device
- Enable "Install from Unknown Sources" in device settings
- Ensure minimum Android version is 5.1 (API 22) or higher
- Check device storage space

#### Network Issues During Build
- If you're behind a proxy, configure Gradle proxy settings in `gradle.properties`
- Ensure you have internet connectivity for first build (downloads dependencies)

## Compatibility

- **Minimum Android Version**: Android 5.1 (API 22)
- **Target Android Version**: Android 15 (API 35)
- **Recommended Android Versions**: Android 8.0+ (API 26+)

## Next Steps

1. Test the app on multiple Android versions
2. Configure app signing for production release
3. Update app icons and splash screens in `android/app/src/main/res`
4. Update `applicationId` in `android/app/build.gradle` from `io.ionic.starter` to your unique package name
5. Submit to Google Play Store (requires signed release APK)

## Additional Resources

- [Capacitor Documentation](https://capacitorjs.com/docs)
- [Ionic Vue Documentation](https://ionicframework.com/docs/vue/overview)
- [Android Developer Guide](https://developer.android.com/guide)
