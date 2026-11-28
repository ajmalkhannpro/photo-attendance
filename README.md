# Photo Attendance (Android app)

Takes worker attendance from a photo. Faces are matched on the phone itself: no internet and no account are needed, and photos never leave the phone.

## What the app does
- **Workers:** register each worker with a name, ID, trade and a face photo (camera or gallery).
- **Take attendance:** take one group photo (or pick several). Recognised workers are marked present. You can name unknown faces to register them, and correct any status by hand.
- **Records:** a monthly grid of present and absent days. **Download Excel** opens the phone's share menu (WhatsApp, email, Drive…).
- **Backup / Restore:** all data is stored on the phone. Make a backup every week and keep it safe. Use Restore to move to a new phone.

## Turn this project into an APK (installable app)

### Option A: GitHub builds it for you (nothing to install)
1. Create a free account at github.com and make a new, empty repository (for example `photo-attendance`).
2. Upload this whole folder to it, or let Claude push it for you once GitHub is connected in Claude's settings.
3. GitHub automatically builds the app (see the **Actions** tab, about 5–8 minutes).
4. On your Android phone, open the repository's **Releases** page and download `PhotoAttendance.apk`.
5. Open the file. Android will ask to allow installing apps from this source; allow it, then tap **Install**.

### Option B: build on your computer with Android Studio
1. Install Android Studio (free) from developer.android.com/studio.
2. In Android Studio choose **Open** and select the `android` folder inside this project.
3. Wait for it to finish setting up (first time takes a while).
4. Menu **Build → Build App Bundle(s) / APK(s) → Build APK(s)**.
5. Click **locate** in the message that appears. Copy `app-debug.apk` to your phone and open it to install.

## Changing the app later
The app's screens are in `www/index.html`. After editing, run `npx cap sync android` (needs Node.js) before building again. When pushed to GitHub, Option A rebuilds automatically.

## Notes
- The APK is a "debug" build, which is fine for installing on your own phones. To publish on the Google Play Store, the app needs a signed release build and a Play developer account.
- Face photos are biometric personal data: get each worker's consent.
