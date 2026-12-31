# ZenDrive 1.3 — Clean dashboard and startup

Native, lightweight Android 8.1 / ARMv7 launcher with a champagne-silver Zen, static racetrack art, and no dashboard branding. The clock uses large thin numerals, a compact weekday/AM-PM line, and a separate date. The dock and full-screen Apps grid remain available. Phone Link appears only when a compatible app is installed.

## Installation and selecting Home

1. Download the signed APK and install it over the earlier ZenDrive APK while safely parked; uninstalling is unnecessary.
2. Open ZenDrive. If **Set as Home** appears at the top left, tap it. Select ZenDrive under Android's Home app/default launcher setting. If the firmware opens a Home chooser after pressing Home, choose ZenDrive and Always instead.
3. Press Home to confirm the new default, then test a power cycle while parked. If the vendor firmware explicitly starts its own launcher before Android resolves Home, a regular APK cannot guarantee that the factory screen never flashes. Do not disable the factory launcher or modify firmware; factory car functions remain intact.

## Startup timing

- The lightweight, one-shot car entry starts as soon as the dashboard has focus on an initial launch or observed screen wake. It slides in, rotates gently, and settles in 750 ms. No continuous animation.
- The approved, faster offline greeting ("Welcome, Karthik. Have a safe ride.") is bundled as an MP3, about 3.2 seconds long. Its first automatic playback attempt is scheduled five seconds after startup/resume. On rapid reboot or wake, a persisted two-minute cooldown suppresses repeats. A genuine second start within two minutes is deliberately silent.
- A maximum of two five-second retries follow if playback cannot start and the launcher is visible. Volume and audio focus are respected. Android boot/wake is observed; actual vehicle ignition state is not available.
- Tap the top speaker icon > Preview greeting to test. Audio status, media volume, mute/unmute, and user-selected recordings remain available. Restore default greeting if a custom audio file was selected before.

The app has no root, background service, network permission, or firmware modifications. Parked-use reminders for video/browser are retained.

## Build

Open the ZenDrive folder in Android Studio with SDK Platform 35, AGP 8.7.3, Gradle 8.9 and JDK 17. Package com.minidrive.zen, versionCode 4 / versionName 1.3. The APK is built against the Android 8.1 platform and signed with the same upgrade certificate as version 1.0 / 1.1. Keep the same signing certificate for installed upgrades; the public source does not include the signing key.

The launcher needs real head-unit testing for OEM Home selection, display density, wake and audio routing behavior.


## Downloads

- [Latest ZenDrive 1.3 APK](ZenDrive_1.3.apk)
- [ZenDrive 1.3 Android Studio source](ZenDrive_1.3_Android_Studio_Source.zip)
- [Previous version 1.1 APK](ZenDrive_1.1.apk)
