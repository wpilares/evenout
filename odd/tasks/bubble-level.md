# Feature: bubble-level

## Objective

Build EvenOut, a native Android spirit level written entirely in Jetpack Compose, with a bar level (phone on its edge) and a circular level (phone lying flat).

## Problem and why

The owner wants to level shelves and surfaces with the phone instead of a physical bubble level. Tilt must be stable and precise, so it comes from the gravity sensor rather than the gyroscope, which measures angular velocity and drifts.

## Scope

- In: project skeleton, light and dark theme, tilt maths, gravity sensor with accelerometer fallback, calibration stored in DataStore, reusable components, one level screen that switches mode by phone posture, polish.
- Out: publishing, remote repository, pull requests, any feature not listed in the checklist.

## Constraints

- `CLAUDE.md` governs: no comments anywhere, components built first in `ui/components` and never duplicated, light and dark theme, UI strings in `strings.xml` (es/en).
- Versions follow the reference project at `/Users/willpilares/Documents/Personal/Projects/spendmaster-mobile` (AGP 9.2.1, Kotlin 2.3.21, KSP 2.3.9, Hilt 2.60, Compose BOM 2026.06.00, Gradle 9.6.1, compileSdk 37, targetSdk 36, Java 21). minSdk is 26 (Android 8.0), decided by the owner on 2026-12-26; the reference uses 24.
- Package and application id: `com.evenout`.

## Delivery

- Decided by the owner on 2026-12-26: one commit per stage on `feat/bubble-level`. Base is `main` at `15acba1`.
- There is no remote; push, pull requests and merge are not planned. The 400-line chain question does not apply until a pull request is wanted.
- Receipt-driven development is off (global), so no native review is started. Verification follows the off path: `gentle-ai review assess` after each writer returns.
- Forecast: about 300 authored lines for T1, about 1,500 for the feature.

## Checklist

- [x] **T1 Project skeleton.** Gradle project, version catalog, wrapper, Hilt application, single activity with an empty Compose screen. Route: delegated direct (writer trigger: more than two non-trivial files; preparation trigger: reads the reference build setup). Test-first exception: no behaviour exists yet, so there is no meaningful RED; the check is the build. Checks: `./gradlew :app:assembleDebug`, `./gradlew :app:testDebugUnitTest`, no comments in authored files.
- [ ] **T2 Theme and tokens.** Light and dark colour schemes, typography, spacing and shape tokens in `ui/theme`.
- [ ] **T3 Domain.** Gravity vector to angles, bubble position, smoothing filter, calibration, posture detection. Test first.
- [ ] **T4 Data.** Gravity sensor with accelerometer fallback exposed as a `Flow`; DataStore for the calibration offset.
- [ ] **T5 Components.** Bar vial, circular level, bubble, angle readout, calibrate button, each with light and dark previews.
- [ ] **T6 Screen and ViewModel.** Combine sensor and calibration; switch between bar and circular by posture.
- [ ] **T7 Polish.** Haptic and visual cue when level, keep screen on, es/en strings, test on the owner's phone.

## Acceptance criteria

- The app installs and shows a bubble that follows the phone's tilt in both postures.
- Both themes are legible; no colour literal exists outside `ui/theme`.
- No comments in the code; no duplicated composables.
- `./gradlew :app:assembleDebug` and `./gradlew :app:testDebugUnitTest` pass.

## Progress and evidence

- 2026-12-26: `CLAUDE.md` committed on `main` as `15acba1`. Branch `feat/bubble-level` created.

- 2026-12-26: T1 committed as `9f9170d`. `./gradlew :app:assembleDebug` passed (writer, independent verifier from clean, and parent rerun after two fixes). `./gradlew :app:testDebugUnitTest` passed with NO-SOURCE, so it proves nothing until T3 adds tests. Comment scan clean. Assessed tier: high; receipt-driven development off, so no native review. Independent verifier: pass with notes; redundant manifest attributes and a duplicate ignore rule were fixed.
- Open from T1: `allowBackup` is on with no rules, to decide before T4; `core-ktx`, lifecycle, `ui-graphics` and JUnit are declared ahead of use. The adaptive-only launcher icon was resolved by raising minSdk to 26.

## Next step

T2.
