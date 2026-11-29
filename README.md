# Kamera Retro – APK builder

1. Create a new (empty) repository on github.com.
2. Upload everything in this folder (keep the `.github` folder).
3. Open the **Actions** tab > **Build APK** > wait ~3-5 minutes.
4. Open the finished run, download the **kamera-retro-apk** artifact (a zip), unzip it,
   and copy `app-debug.apk` to your phone.
5. On the phone, allow "Install unknown apps" for your file manager/browser, then tap the APK.

Notes
- This is a debug-signed APK: fine for personal use, not for Play Store.
- The app loads Tailwind and Google Fonts from the internet, so it needs a connection.
- Saving a photo opens the Android share sheet (choose "Save to device"/Gallery).
