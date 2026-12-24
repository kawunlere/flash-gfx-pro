# FLASH GFX PRO 4
Native Android companion for com.tencent.igfit. Android 13 is the test target. No game files, input automation or internet permission. This build installs separately. Stop any older monitoring service first.

## Use
Enable Floating panel and allow notifications. Heat shows Auto Cooling and the trigger. Grant Modify system settings and select manual brightness if you want automatic dimming. While monitoring, Android moderate thermal stress or a battery temperature at the threshold can lower screen brightness to the cap. Normal recovery requires a 2 °C margin and stress below moderate. Stop restores brightness unless you overrode it. A force stop may require manual restoration. Android can hide overlays and terminate services.

## Experimental Shizuku integration
In Status, authorize this package separately. Scan after starting Shizuku. With FLASH closed, select Remove OS downscaling and optionally remove an existing Android performance-mode FPS cap. Apply reads Android's game_overlay record, saves the previous value locally, edits matching entries only and checks the new record. The game may ignore interventions. No FPS, resolution or cooling improvements are guaranteed. Restore graphics before uninstalling. This does not switch active game mode or alter game assets.

## Build
Unzip the source bundle. Use Gradle 8.9, Android SDK 35 and JDK 17 to run gradle :app:assembleDebug. CI uses an Android 13 emulator for launch, overlay and simulated temperature tests. Debug signing may vary across runners. Physical device and Shizuku verification require a compatible phone.

## Version 4 diagnostics
Scan files now works while FLASH is closed. The floating Scan tab reads a SurfaceFlinger snapshot while FLASH is visible. The two most recent reports stay on the phone. With file reading enabled it checks selected numeric graphics fields in accessible INI and log files in the game's external Android data directory on the main user profile. It skips private storage and binary packages. The file search is capped at 32 files and 4 MiB total. No screen pixels or raw logs are saved. An output buffer matching display size cannot establish internal 3D render scale. The CI window measurement uses the companion's own window on a clean emulator.
