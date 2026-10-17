[中文](Install) · **English**

# Install

**Purpose**: VPS Tell You 0.5.0 has **no prebuilt binaries**. You build it from source and install it on your own iPhone or Android phone. This page covers the prerequisites, free-Apple-ID signing on iOS (which must be repeated every 7 days), building an APK on Android, and how to update without losing data.

> **Read this first**: never uninstall the app or clear its app data to update, re-sign or "fix" an error. Uninstalling deletes the local ledger and the saved credentials. If something fails, check the troubleshooting table at the end, or export a [JSON backup](Backup-and-Restore-EN) first.

## 1. Prerequisites

| Item | Requirement |
| --- | --- |
| Flutter | **3.47.6** (stable, bundles Dart 3.13.5). Other versions may fail to resolve dependencies or compile |
| iOS | A Mac, Xcode (the project has been built with Xcode 26.2), an iPhone on iOS 15.0 or later, a cable, and an Apple ID (a free one is enough) |
| Android | Android SDK (Android Studio or the command-line tools), JDK 17, a phone on Android 7.0 (API 24) or later |
| Other | `git` |

After installing Flutter, run `flutter doctor` and fix whatever it reports (it tells you when CocoaPods is needed for iOS).

## 2. Get the source

1. Clone the repository (the default branch is `dev`):
   ```sh
   git clone https://github.com/zqcli/vps-tell-you.git
   cd vps-tell-you
   ```
2. Check the Flutter version with `flutter --version`; it should print 3.47.6.
3. Fetch dependencies:
   ```sh
   flutter pub get
   ```
   To use exactly the versions pinned in the repository, run `flutter pub get --enforce-lockfile` instead.

## 3. iOS: sign with a free Apple ID and install

1. On the iPhone, turn on Developer Mode (iOS 16 and later): **Settings › Privacy & Security › Developer Mode**, then restart when asked. Connect the phone to the Mac and tap "Trust This Computer".
2. On the Mac, sign in with your Apple ID: **Xcode › Settings › Accounts**, click `+` and add the Apple ID. A **Personal Team** appears.
3. Open the project in Xcode:
   ```sh
   open ios/Runner.xcworkspace
   ```
4. Select the **Runner** project, then the **Runner** target, and open **Signing & Capabilities**. Tick *Automatically manage signing* and choose your **Personal Team** as the **Team**.
5. Back in the terminal, find the phone's device ID and install a release build:
   ```sh
   flutter devices
   flutter run --release -d <your iPhone ID>
   ```
   Use `--release`: an iOS debug build can't be launched from the Home Screen without the computer.
6. The first launch shows "Untrusted Developer". On the phone go to **Settings › General › VPN & Device Management**, tap your Apple ID and choose Trust. After that you can open the app from the Home Screen.

### The free profile expires after 7 days

An app signed with a free Personal Team is valid for **only 7 days**. After that it won't open (or closes immediately). This is **not** data corruption.

To re-sign, connect the phone to the Mac and **run step 5 again** (`flutter run --release -d <ID>`) from the repository folder; check in Xcode that the Team is still your Personal Team if needed. Because the bundle id stays the same (`com.vpstellyou.vpsTellYou`), the new install **replaces the old app and keeps all data**.

Tip: reinstall weekly, and export a [JSON backup](Backup-and-Restore-EN) before the profile runs out.

### If Xcode says the bundle id is taken

Free accounts need a globally unique bundle id. Only if Xcode reports "Failed to register bundle identifier" should you change the Bundle Identifier in Signing & Capabilities to your own (for example `com.example.vpsTellYou`). Note that **a different bundle id is a brand-new app**: the ledger and credentials of the old app don't carry over. Export a JSON backup from the old app, restore it in the new one, and add your SSH credentials again. Keep using the same id afterwards.

## 4. Android: build and install the APK

1. In the repository folder run:
   ```sh
   flutter build apk --release
   ```
   The APK is written to `build/app/outputs/flutter-apk/app-release.apk`.
   (The `--target-platform android-arm64,android-x64` variant from the README works too; it builds one universal arm64 + x86_64 APK without 32-bit x86.)
2. Install it, either:
   - enable USB debugging on the phone, connect it and run `adb install -r build/app/outputs/flutter-apk/app-release.apk`; or
   - copy the APK to the phone, open it, and allow installing unknown apps from that source when asked.
3. The first launch starts with an empty ledger. Continue with [Quick Start](Quick-Start-EN).

> The release build is currently signed with your computer's **debug key**; it is an installable test candidate, not a store-signed build. **Future updates must therefore be built on the same computer (the same debug key).** On another computer Android reports a signature mismatch and refuses to update in place. In that case **don't uninstall** (the Android build disables system backup, so uninstalling erases all data). Export a JSON backup from the old app first, then decide how to migrate.

## 5. Update to a new version (keeps your data)

1. Back up: **Settings › Ledger Backup & Restore** and export JSON (see [Backup and Restore](Backup-and-Restore-EN)).
2. Update the source and reinstall:
   ```sh
   cd vps-tell-you
   git pull
   flutter pub get
   ```
   Then repeat iOS step 5 (`flutter run --release -d <ID>`) or Android steps 1–2 and **install over the existing app**.
3. Database upgrades run transactionally at launch and roll back completely on failure. A database written by a newer version **can't be opened by an older version**, so don't downgrade.
4. Afterwards, **Settings › About › What’s New** lists what changed in each version (newest first); see [Home](Home-EN).

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| `flutter pub get` complains about the SDK version | Make sure `flutter --version` says 3.47.6 |
| Xcode: "No profiles" / "Signing requires a development team" | Choose the Personal Team on the Runner target; make sure you're signed in under Accounts |
| The phone asks for Developer Mode | Settings › Privacy & Security › Developer Mode, turn it on and restart |
| "Untrusted Developer" when tapping the icon | Settings › General › VPN & Device Management, trust your Apple ID |
| Won't open after a week | The free profile expired. Run `flutter run --release -d <ID>` again; data is kept |
| Android: INSTALL_FAILED_UPDATE_INCOMPATIBLE / signature mismatch | Don't uninstall. Go back to the original build computer, or export a JSON backup first |
| "Couldn't open the local ledger" | Your data is still there. Check storage space and permissions and choose Try Again. If you used a newer version before, open it with that version or later. **Don't clear data or reinstall** |

More answers are in the [FAQ](FAQ-EN).
