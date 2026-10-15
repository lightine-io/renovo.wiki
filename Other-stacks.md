# Other stacks

This page is for developers whose app is built with Kotlin Multiplatform, Compose Multiplatform, or another cross-platform tool; at the end you know what Renovo can do for your app and how to connect it.

## What Renovo is, and what it is not

Renovo is an Android library written in Kotlin. It runs only in the Android part of an app. There is no Renovo code for other platforms, no Flutter plugin, and no React Native module.

Flutter and React Native have their own pages with complete steps: [Flutter](Flutter) and [React Native](React-Native).

What does work: every cross-platform app that runs on Android has an Android part, with an `Application` class and an activity. That part can use Renovo exactly as a plain Android app does. You then choose between two ways:

| Way | What you write | Best when |
|---|---|---|
| **The update UI** (ready-made screens) in the Android activity | A few lines of Kotlin in the Android part. Nothing in shared code. | You are fine with Renovo's own dialogs and forced update screen. |
| **Forward the state** to shared code and draw your own screens there | Kotlin in the Android part that passes `Renovo.state` on and receives actions. Your own screens in shared code. | The update screens must look like the rest of your app. |

## Why only Android

Renovo installs an APK through Android's package installer, which only exists on Android. Other platforms update apps in their own way, for example through a store. So the other targets of a cross-platform app need their own update mechanism; Renovo does not cover them.

## Kotlin Multiplatform

### Add the dependency to the Android target

Add Renovo to the Android source set, `androidMain`, never to `commonMain`.

**Example.** Replace the version number with the latest one.

```kotlin
// Example: shared/build.gradle.kts
kotlin {
    sourceSets {
        androidMain.dependencies {
            implementation("io.lightine.renovo:renovo-core:1.0.0") // or renovo-ui for the update UI
        }
    }
}
```

If your Android app lives in its own module, such as `androidApp`, add the dependency there instead, as in any Android app. Then start Renovo in the Android `Application` class with `Renovo.init`, as the README shows in [Choose your path](https://github.com/lightine-io/renovo#choose-your-path).

### Expose the update state to common code

A small `expect`/`actual` pair lets common code read the update state without depending on Renovo. This is a sketch: it maps only the states a simple screen needs. [Core without the UI](Core-without-the-UI) lists all of them. `commonMain` needs `kotlinx-coroutines-core` for `Flow`.

```kotlin
// Example: commonMain/kotlin/AppUpdates.kt
import kotlinx.coroutines.flow.Flow

// A model of its own, so common code never sees a Renovo type.
sealed interface AppUpdate {
    data object None : AppUpdate
    data class Offer(val versionName: String) : AppUpdate
    data class Required(val versionName: String) : AppUpdate
}

expect fun appUpdates(): Flow<AppUpdate>

// Moves the update one step on: download, install, or open the install setting.
expect fun continueAppUpdate()
```

```kotlin
// Example: androidMain/kotlin/AppUpdates.android.kt
import io.lightine.renovo.Renovo
import io.lightine.renovo.UpdateState
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.map

actual fun appUpdates(): Flow<AppUpdate> = Renovo.state.map { state ->
    when (state) {
        is UpdateState.Required -> AppUpdate.Required(state.info.versionName)
        is UpdateState.Available -> AppUpdate.Offer(state.info.versionName)
        is UpdateState.ReadyToInstall -> AppUpdate.Offer(state.info.versionName)
        is UpdateState.PermissionNeeded -> AppUpdate.Offer(state.info.versionName)
        else -> AppUpdate.None
    }
}

// startDownload starts the download, or the install once the file is verified, or opens the
// install setting when the user has not allowed installs yet.
actual fun continueAppUpdate() {
    Renovo.startDownload()
}
```

```kotlin
// Example: jvmMain/kotlin/AppUpdates.jvm.kt, for a desktop target
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.flowOf

actual fun appUpdates(): Flow<AppUpdate> = flowOf(AppUpdate.None)

actual fun continueAppUpdate() = Unit
```

Every other target needs its own `actual`, and its own way to update the app.

A forced update has more steps than this sketch shows, such as waiting for a network or a failure with "Try again". For those, map `UpdateState.Required` with its `step` as in [Core without the UI](Core-without-the-UI).

## Compose Multiplatform

Compose Multiplatform runs on Jetpack Compose on Android, so the update UI fits in directly:

1. Add `io.lightine.renovo:renovo-ui` to the Android source set or the Android app module, as above.
2. Start Renovo with `Renovo.init` in the Android `Application` class.
3. In the Android `MainActivity`, wrap your shared `App()` in `RenovoUpdateHost`:

```kotlin
// Example: the Android MainActivity. Replace App() with your shared root composable.
setContent { RenovoUpdateHost { App() } }
```

Shared code needs no change. Gradle resolves Compose to the higher of your version and Renovo's, so check the Kotlin and Compose versions in the README [Reference](https://github.com/lightine-io/renovo#reference) first. To draw your own screens in shared Compose code instead, use the `expect`/`actual` sketch above.

## Flutter

See [Flutter](Flutter). It covers the Kotlin and `compileSdk` changes, the update UI with `FlutterFragmentActivity`, your own screens in Dart through platform channels, and building the APK you publish.

## React Native and Expo

See [React Native](React-Native). It covers bare React Native and Expo, the Kotlin and `compileSdk` changes, the update UI, your own screens in JavaScript through a native module, and building the APK you publish.

## Other cross-platform tools

Any tool that builds an Android app from an Android project, where you can add a Gradle dependency and Kotlin code, works the same way: `Renovo.init` in the `Application` class, then either `Renovo.attachUi` in a `ComponentActivity`, or the tool's own bridge between native code and shared code to forward the state.
