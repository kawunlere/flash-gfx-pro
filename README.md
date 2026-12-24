# FLASH GFX PRO 2 — Android companion
Native Java, Android 10+, targeted to Android 13. Detects com.tencent.igfit only. Independent project with no affiliation to PUBG. This code does not target other games, modify game files or generate gameplay input.

## Run
Use Home to choose Training or Live and start a session. Enable notifications for heat alerts. Overlay permission is optional. Tap the bolt to expand, drag its header, and use Stop to end a session. Reports cover elapsed monitoring time, including time outside FLASH. Battery data reflects the whole phone. Thermal status may be unavailable or reported as normal on unsupported devices. If overlays are blocked use the notification. Avoid overlay use if the game's rules prohibit it.

The Graphics tab offers manual in-game instructions. Optional phone brightness changes require Modify system settings access and manual brightness. Stop normally for restoration. After force stop reopen Home to restore if the level still matches. You can also use Android Display settings. Training and Live use distinct local preferences and reports. Copying to Live also copies the brightness preference. Aim suggestions are heuristics for manual entry. Only the phone's sensors and system status are monitored. No game FPS counter, lock bypass, aim automation or physical cooling. Shizuku is optional and limited to querying device properties. Network test opens three TCP connections to www.google.com on request. Reports are shared through the Android share sheet only on request.

## Build
Use JDK 17, Gradle 8.9, Android SDK platform 35, build tools 35.0.0. Run gradle :app:assembleDebug from this directory. The Android workflow builds a signed debug APK, checks alignment and signature, runs an API 33 install/launch smoke test, and uploads an artifact. Debug certificates can differ between builds. The locally supplied beta was packaged with aapt2, javac, d8, zipalign and apksigner and has its own test certificate. Version 2 has its own application ID so the original install can remain intact. Uninstalling deletes local data. Use a stable privately held release keystore for production. Never commit keys or passwords.

## Tests still required
Physical itel A663LC testing of permissions, landscape rotation, system battery restrictions, phone brightness recovery, thermal reporting, FLASH visibility and overlay compatibility. Compare like-for-like sessions. No measured FPS or performance gains are claimed.
