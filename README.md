# Arcane Hands 0.5 — Shape Magic Combat
Native Android, first-person arena. Upgraded from 0.4, with unchanged CameraX/MediaPipe recognition, two-hand combinations, OpenGL environment and GitHub Actions workflow.

## Four upgraded spells
- Zeus's Spear: closed fist, hold to charge, then relax/change gesture. Blue arrow and electrical branches, moving projectile, expanding hit ring. Damage scales with charge.
- Fireball: four extended fingers/open palm, hold to charge, then relax/change gesture. Orange hot core and animated geometric flame tail, moving projectile, impact ring and splash damage.
- Shield: three extended fingers, keep holding. Blue translucent hexagonal barrier, impact flash, blocks enemy contact damage immediately after two stable tracking frames. Ends shortly after the gesture changes (180 ms grace) or tracking becomes stale. Touch Shield button still provides a four-second shield.
- Solar Beam: two open palms, hold for 1.8 seconds, then maintain gesture. Tapered golden beam with travelling rings; deals continuous damage to enemies along the aim path. Stops when either hand changes gesture or tracking is stale. No release shot.

Other 0.4 gesture spells and six touch practice buttons remain. Use good lighting, keep fingers in camera view. Relax to a neutral gesture or briefly remove hand from view to release charged projectiles; camera failure cancels charge. Charging remains 1.8 seconds, with partial casts after roughly 0.4 seconds. Aim follows hand position; corrected horizontal world projection. Effects are screen-space Canvas overlays projected from world positions, not full 3D bloom or occlusion. No sound or new environment assets.

## Build
Extract ZIP and upload contents (including .github/workflows/build.yml) to repository root. Commit, then GitHub Actions > Build Android APK. Download ArcaneHands-APK artifact. Version code 5, version name 0.5. Existing app ID retained. Debug signing on a different runner may require uninstalling an earlier APK first.

## Validation
Java 17 parser checks all three Java files; no Android SDK/Gradle available here, so no Android dependency compilation, APK build or physical device test. GitHub workflow and CameraX/MediaPipe source preserved byte-for-byte. Verify shields block HP loss, beam ends on gesture release, and projectile impacts align with enemies on your device.
