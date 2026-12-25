SOLVE Android Starter (Kotlin + Jetpack Compose + AdMob test banner)

IMPORTANT
- This is starter source code, not a built APK/AAB and not yet Play Store ready.
- The included AdMob App ID and banner unit ID are Google's TEST IDs.
- Do not click test ads expecting revenue. Never click your own live ads.
- Before release, update SDK/target API to the current Google Play requirement,
  use your own AdMob app/ad unit IDs, complete consent/privacy requirements,
  and test the signed release build.
- Package name currently: com.solve.app. Choose a unique package name before publishing;
  changing it later creates a different Play Store app.
- No Firebase/content backend is connected in this starter. It contains local sample
  categories and a working addition tool. Connect a secure backend before adding
  remotely managed articles/admin features.

Open with Android Studio:
1. Create/open an Android project or open this project folder.
2. Let Gradle sync. Install Android SDK 36 if prompted.
3. Run on an Android device/emulator.
4. Build > Generate Signed Bundle / APK > Android App Bundle.
5. Keep the upload key and passwords private.

Phone-only note:
Android Studio is Google's official recommended IDE and is designed for desktop OSes.
You can edit files on a phone, but reliably building/signing an AAB is usually easier
on a computer or a trusted cloud build environment. Do not upload signing keys to
unknown websites.

Official docs:
https://developer.android.com/develop/ui/compose
https://developers.google.com/admob/android/quick-start
https://developers.google.com/admob/android/test-ads
