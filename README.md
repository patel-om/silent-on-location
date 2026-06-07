# Silent On Location (Android App)

## Overview
This is a native Android application written in Java that automates a smartphone's ringer volume based on its geographical location. The primary use-case is to automatically switch the phone to "Silent" or "Do Not Disturb" mode when entering specific zones like libraries, classrooms, or offices, and restoring normal volume when leaving.

This was developed during my B.Tech studies and demonstrates proficiency with Android background services, Google Play Services, and hardware-level APIs.

## Architecture & Logic
The core logic relies on the **Google Maps Geofencing API**. 
1.  **Permission Handling:** The app dynamically requests `ACCESS_FINE_LOCATION`, `ACCESS_BACKGROUND_LOCATION`, and `ACCESS_NOTIFICATION_POLICY` (required for modifying ringer modes on modern Android versions).
2.  **GeofencingClient:** The `MainActivity` allows users to define a geographic radius around a specific Lat/Lng point. These coordinates are registered with the OS-level `GeofencingClient`.
3.  **BroadcastReceiver:** When the OS detects the device crossing the geofence boundary, it fires an intent to the `GeofenceBroadcastReceiver` even if the app is killed.
4.  **AudioManager:** The receiver evaluates the transition type (`ENTER` or `EXIT`) and interfaces with the Android `AudioManager` to toggle `RINGER_MODE_SILENT` or `RINGER_MODE_NORMAL`.

## Source Code
The `app/src/main/` directory contains the boilerplate/core skeleton logic:
*   `AndroidManifest.xml` - Manifest definitions and permission declarations.
*   `java/com/ompatel/silentonlocation/MainActivity.java` - UI entry point and geofence registration logic.
*   `java/com/ompatel/silentonlocation/GeofenceBroadcastReceiver.java` - Background execution logic handling the AudioManager toggle.

## Future Updates
*   Push full Android Studio XML layouts.
*   Add Room Database integration for saving multiple persistent locations.
*   Upload signed `.apk` release.
