# Arcane Hands 0.6.1 — Target Explosion
Based on working 0.5. Build via the existing GitHub Actions workflow (downloads MediaPipe model, assembles debug APK). Upload contents of ZIP at repository root. Java 17 syntax check only; Android SDK compilation and physical-device testing not performed.

## Controls
- Explosion: extend the index and little fingers while folding the middle and ring fingers (devil horns). Keep the thumb folded for comfort. No wrist orientation requirement. The former downward fist now uses the normal fist spell. Hold to lock a target and charge for 1.8 seconds. Relax or change gesture to detonate; partial casts require about 22% charge. A fixed target position is selected near the aim ray, or at depth 14 if no enemy is nearby. Three nested circles, five rotating elliptical rings, inward sparks and a growing glowing core appear there. On release: immediate area damage and knockback, large flash, expanding ground rings and fading streaks. No projectile from hand.
- Frost Beam: hold index and middle fingers; sustained beam with travelling diamonds, damage and slowing.
- Gravity: pinch and hold to capture an enemy near the aim ray; hand moves enemy horizontally and vertically (and in depth). Release drops it and deals 20 damage.
- Healing: thumbs up with other fingers folded; restores 8 HP per second up to 100.
- Previous Shield, Solar Beam, Fireball, Spear and other combo controls retained. New single-hand gestures are heuristic and require device testing. Two hands with unsupported new gesture combinations do not cast.
- Eight touch practice buttons; Explosion detonates at full power immediately when tapped, Healing gives 10 HP; other touch spells retain one-shot practice behavior.

## Limitations
Effects are projected screen-space Canvas geometry over existing OpenGL terrain, not volumetric or occluded 3D magic. No camera shake, realistic smoke, persistent terrain damage or sound added. Gesture thresholds, target selection, performance, gameplay and APK build are untested on device.
