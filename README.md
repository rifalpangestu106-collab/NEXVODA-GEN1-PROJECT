# Nexvoda Gen1 — Android starter project

Initial functional milestone for the Realme C51 target.

## Included in this build
- Real CameraX live preview (not a placeholder image)
- Capture JPEG to `Pictures/Nexvoda Gen1` through MediaStore
- Rear/front camera switching
- Flash toggle
- Basic zoom controls
- AUTO / PRO / ASTRO mode selector (PRO and ASTRO are currently labeled as early-stage UI, not falsely represented as implemented)
- Dark navy, electric blue visual direction

## Build APK using GitHub Actions (phone-friendly route)
1. Create a GitHub repository and upload the contents of this ZIP.
2. Open the repository's **Actions** tab.
3. Select **Build Nexvoda Gen1 APK**.
4. Tap **Run workflow** (or push to `main` to trigger it).
5. Open the completed workflow run, find **Artifacts**, and download `NexvodaGen1-debug`.
6. Extract the ZIP and install `app-debug.apk` on the Android phone. Allow installation from the browser/file manager if Android asks.

## Build locally
Requires JDK 17, Android SDK platform 35, and Gradle 8.9:
`gradle assembleDebug`

APK output:
`app/build/outputs/apk/debug/app-debug.apk`

## Important limitations of milestone 1
- No manual ISO/shutter/focus or RAW DNG controls yet.
- PRO and ASTRO are explicitly marked as not yet implemented beyond the mode selector and guidance.
- No image stacking, night multi-frame processing, panorama, portrait segmentation, or time-lapse/slow-motion yet.
- Device capabilities must be queried on the Realme C51 before enabling those controls.
- This starter project has not been built or device-tested in this environment. Treat the first APK as a test build, not a release-certified app.

Package: `com.nexvoda.gen1`
Minimum Android: 8.0 (API 26)
Target SDK: 35
