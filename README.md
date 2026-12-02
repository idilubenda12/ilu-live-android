# ILNOVA LIVE — Android project

Android WebView app for the public ILNOVA LIVE discussion page.

- App name: ILNOVA LIVE
- Package: `com.idilubenda.ilulive`
- Start page: `https://idilubendauchambuzi.com/idi-lubenda-live/`
- Android minimum: 6.0 (API 23)
- Network access is required.
- This first version displays the existing website. It does not implement live audio/video calling.

## Build an APK automatically (free GitHub Actions)
1. Sign in to GitHub and create a **public** repository named `ilu-live-android`.
2. Upload the contents of this folder to the repository root (not the outer folder).
3. Open the repository's **Actions** tab and enable workflows if prompted.
4. Select **Build ILu LIVE APK** and tap **Run workflow** (or wait for the first push build).
5. When the workflow finishes successfully, open its run, scroll to **Artifacts**, and download `ILu-LIVE-Android-APK`.
6. Extract the downloaded artifact; `app-debug.apk` is the Android installer.

The APK produced by this workflow is a debug/test APK, not a Play Store release. To install it, use an Android phone, allow installation from that download source, and open the APK. Never install APK files on an iPhone; iOS does not support them.

## Local build
Open this folder in Android Studio, install Android SDK Platform 35 if prompted, sync Gradle, then choose Build > Build Bundle(s) / APK(s) > Build APK(s).
