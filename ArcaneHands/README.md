# Arcane Hands 0.1 — native Android prototype
Java Android + CameraX + MediaPipe Hand Landmarker. Original lightweight perspective-projected 3D arena (Canvas renderer, not Unity), third-person wizard, enemy waves, six spells, health, shield, particles and touch fallback. No network required at runtime. Camera frames processed locally. 

## Build
Upload the CONTENTS of this directory (including hidden .github) to a GitHub repository. Actions > Build Android APK > Run workflow (or push). Download ArcaneHands-APK artifact and unzip, install app-debug.apk. CI downloads the official MediaPipe model at build time. Android SDK 35, Java 17, Gradle 8.9. No APK is included; build and device testing have not been performed.

## Controls
Allow camera, put phone landscape on stand, show one hand. Hold a pose briefly, relax or change pose to cast again. Fist = Thunder; four extended fingers = Fireball; index only = Cleave; index + middle = Frost; three fingers = Shield; thumb/index pinch = Gravity. Aim left/right with palm position. Bottom buttons are touch fallback; tap arena to shift wizard. Enemy waves approach automatically. Tap after defeat to restart.

## Limits
Static pose heuristics, not motion sequence recognition. Basic projected polygon graphics, no imported assets, no multiplayer, no free-roaming world, no destructible scenery. Frame rate and gesture accuracy unverified. Camera rotation/handedness and Android build need real-device validation. 
