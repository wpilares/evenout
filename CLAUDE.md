# EvenOut — Project instructions

Native Android app that turns the phone into a spirit level. It has two modes: a bar level for when the phone rests on its edge, and a circular level for when it lies flat on a surface.

## Stack

- **Kotlin** + **Jetpack Compose** (Material 3); there are no XML layouts.
- **MVVM** with `ViewModel` + `StateFlow`
- **Hilt** for dependency injection
- **DataStore** for preferences and the calibration offset
- Layered architecture: `ui` → `domain` → `data`
- The levels are drawn on Compose Canvas; there is no drawing library.

## Main convention: no comments

The code must be **fully readable on its own**. No comments are left in it.

- No inline comments, block comments, KDoc, section headers, `// TODO`, or blocks that narrate what the code does. This applies to Kotlin, Gradle scripts, XML and every configuration file.
- If a piece of code needs a comment to be understood, **refactor it**: extract a function with a descriptive name, rename variables or simplify the logic.
- Readability comes from clear names, small functions and a single responsibility per unit.
- Single exception: directives that tooling depends on, such as `@Suppress` annotations and lint suppressions.

## Components first, never repeated

- Reusable composables live in `ui/components`. Build the component there first, then compose screens out of it.
- Before writing a composable, look in `ui/components` for one that already does the job. If one almost fits, extend it with a parameter or a slot instead of creating a variant.
- The same piece of UI never exists twice. When a second use appears for something private to a screen, move it to `ui/components` and use it from both places.
- Components are stateless: they receive state and emit events, so any screen can reuse them.
- Spacing, sizes and shapes come from the theme or from shared tokens in `ui/theme`, so a component looks the same wherever it is used.

## Light and dark theme

- The app supports both themes and follows the system setting.
- Composables read colours from the app theme and from `MaterialTheme.colorScheme`; colour literals live only in `ui/theme`.
- Canvas drawing takes its colours from the theme as well, so the bubble, the vial and the guide marks stay legible in both themes.
- Every screen and component has a preview in light and in dark.

## Code style

- Descriptive names; names replace comments.
- Short functions with a single responsibility.
- `private` composables when they are only used in their own file.
- State in the `ViewModel`; composables receive state and emit events (`onX: () -> Unit`).
- UI strings in `strings.xml` (es/en), never hardcoded in composables.
- Reactive flows: the UI observes `Flow`/`StateFlow`; the sensor readings reach the UI as a flow, never as point reads.

## Verification

Before considering a change finished, compile:

```bash
./gradlew :app:compileDebugKotlin
```

- Unit tests stay green: `./gradlew :app:testDebugUnitTest`.
- A missing Hilt binding passes Kotlin compilation and only fails in `./gradlew :app:assembleDebug`, so run that after changing what is injected.
- Tests use hand-written fakes; there is no mocking library.

## Constraints that are easy to break

- **Sensor.** Tilt comes from the gravity sensor (`Sensor.TYPE_GRAVITY`), with the accelerometer as fallback on devices that lack it. The gyroscope is not used: it measures angular velocity and drifts, so it cannot give a stable inclination.
- **Sensor lifecycle.** The sensor listener is registered only while the level is on screen and unregistered when it leaves, so the app does not drain the battery in the background.
- **Layers.** Android sensor types stay in `data`. The maths that turns a gravity vector into angles and a bubble position lives in `domain` as pure Kotlin, so it is unit tested without a device.
- **Smoothing.** Raw readings are filtered before they reach the UI; an unfiltered bubble jitters and is unreadable.
- **Calibration.** The calibration offset is stored in DataStore and applied in `domain`, never in a composable.

## Language

- Replies to the user: Spanish.
- Code identifiers: English.
- Documentation, commit messages and pull-request text: English.
