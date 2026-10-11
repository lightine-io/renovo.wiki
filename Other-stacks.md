# Other stacks

This page is for developers whose app is built with Kotlin Multiplatform, Compose Multiplatform, Flutter, React Native, or another cross-platform tool; at the end you know what Renovo can do for your app and how to connect it.

## What Renovo is, and what it is not

Renovo is an Android library written in Kotlin. It runs only in the Android part of an app. There is no Renovo code for other platforms, no Flutter plugin, and no React Native module.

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

There is no Flutter plugin for Renovo, and no Dart package. A Flutter app has an Android host project in its `android` folder, and Renovo works there. The Dart side, if you want one, is your own code.

### Set up the Android host

1. Add the dependency to `android/app/build.gradle.kts` (or `build.gradle`): `io.lightine.renovo:renovo-ui` for the update UI, or `io.lightine.renovo:renovo-core` to forward the state.
2. Create an `Application` class that calls `Renovo.init`, as in any Android app, and point `android:name` of `<application>` in `android/app/src/main/AndroidManifest.xml` to it.
3. Check the requirements in the README [Reference](https://github.com/lightine-io/renovo#reference): a Flutter project's default Kotlin version or `compileSdk` can be lower than Renovo needs.

### Option A: the update UI, no Dart code

`Renovo.attachUi` needs a `ComponentActivity`. Flutter's `FlutterActivity` is not one; `FlutterFragmentActivity` is. Let `MainActivity` extend `FlutterFragmentActivity` and attach the update UI:

```kotlin
// Example: android/app/src/main/kotlin/<your package>/MainActivity.kt
import android.os.Bundle
import io.flutter.embedding.android.FlutterFragmentActivity
import io.lightine.renovo.Renovo
import io.lightine.renovo.ui.attachUi

class MainActivity : FlutterFragmentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Renovo.attachUi(this)
    }
}
```

The dialogs and the forced update screen then appear over the Flutter content.

### Option B: forward the state to Dart

Pass the state to Dart through an `EventChannel`, and receive actions through a `MethodChannel`. This works with `FlutterActivity` and `FlutterFragmentActivity`. It is a sketch: the channel names and the map keys are yours to choose.

```kotlin
// Example: android/app/src/main/kotlin/<your package>/MainActivity.kt
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.plugin.common.EventChannel
import io.flutter.plugin.common.MethodChannel
import io.lightine.renovo.Renovo
import io.lightine.renovo.UpdateListener
import io.lightine.renovo.UpdateState
import io.lightine.renovo.UpdateStep

class MainActivity : FlutterActivity() {
    private var listener: UpdateListener? = null

    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)
        val messenger = flutterEngine.dartExecutor.binaryMessenger

        MethodChannel(messenger, "renovo/actions").setMethodCallHandler { call, result ->
            when (call.method) {
                "checkNow" -> Renovo.checkNow()
                "startDownload" -> Renovo.startDownload()
                "installIfReady" -> Renovo.installIfReady()
                "useMobileDataOnce" -> Renovo.useMobileDataOnce()
                else -> {
                    result.notImplemented()
                    return@setMethodCallHandler
                }
            }
            result.success(null)
        }

        // Renovo calls the listener on the main thread, which is where Flutter expects events.
        EventChannel(messenger, "renovo/state").setStreamHandler(object : EventChannel.StreamHandler {
            override fun onListen(arguments: Any?, events: EventChannel.EventSink) {
                listener = UpdateListener { state -> events.success(toMap(state)) }.also { Renovo.addListener(it) }
            }

            override fun onCancel(arguments: Any?) {
                listener?.let { Renovo.removeListener(it) }
                listener = null
            }
        })
    }
}

// Maps, strings, numbers, and booleans pass through the channel as they are.
private fun toMap(state: UpdateState): Map<String, Any?> = when (state) {
    UpdateState.Idle -> mapOf("state" to "idle")
    UpdateState.Checking -> mapOf("state" to "checking")
    UpdateState.UpToDate -> mapOf("state" to "upToDate")
    UpdateState.Unsupported -> mapOf("state" to "unsupported")
    is UpdateState.Available -> mapOf("state" to "available", "version" to state.info.versionName)
    is UpdateState.Downloading -> mapOf(
        "state" to "downloading", "version" to state.info.versionName, "userInitiated" to state.userInitiated,
        "bytes" to state.progress.bytesDownloaded, "total" to state.progress.totalBytes,
    )
    is UpdateState.WaitingForNetwork -> mapOf("state" to "waitingForNetwork", "version" to state.info.versionName)
    is UpdateState.ReadyToInstall -> mapOf("state" to "readyToInstall", "version" to state.info.versionName)
    is UpdateState.PermissionNeeded -> mapOf("state" to "permissionNeeded", "version" to state.info.versionName)
    is UpdateState.Installing -> mapOf("state" to "installing", "version" to state.info.versionName)
    is UpdateState.Failed -> mapOf(
        "state" to "failed", "reason" to state.reason.name, "userInitiated" to state.userInitiated,
        "version" to state.info?.versionName,
    )
    is UpdateState.Required -> mapOf("state" to "required", "version" to state.info.versionName) + stepToMap(state.step)
}

private fun stepToMap(step: UpdateStep): Map<String, Any?> = when (step) {
    UpdateStep.WaitingForUser -> mapOf("step" to "waitingForUser")
    is UpdateStep.Downloading -> mapOf("step" to "downloading", "bytes" to step.progress.bytesDownloaded, "total" to step.progress.totalBytes)
    is UpdateStep.WaitingForNetwork -> mapOf("step" to "waitingForNetwork", "canUseMobileData" to step.canUseMobileData)
    UpdateStep.PermissionNeeded -> mapOf("step" to "permissionNeeded")
    UpdateStep.Installing -> mapOf("step" to "installing")
    is UpdateStep.Failed -> mapOf("step" to "failed", "reason" to step.reason.name)
    UpdateStep.Unsupported -> mapOf("step" to "unsupported")
}
```

On the Dart side, listen to the `renovo/state` event channel and draw a screen for each map, and call the `renovo/actions` method channel with an action name when the user taps a button. [Core without the UI](Core-without-the-UI) says what each state should show and which action fits.

## React Native

There is no React Native module for Renovo. The idea is the same as for Flutter. In the Android project of the app, start Renovo with `Renovo.init` in `MainApplication`. For the update UI, call `Renovo.attachUi(this)` in `MainActivity.onCreate`; this works when `MainActivity` is a `ComponentActivity`, which `ReactActivity` is through `AppCompatActivity`. For your own screens, write a native module in Kotlin that sends each `UpdateState` to JavaScript as an event and exposes Renovo's actions as methods.

## Other cross-platform tools

Any tool that builds an Android app from an Android project, where you can add a Gradle dependency and Kotlin code, works the same way: `Renovo.init` in the `Application` class, then either `Renovo.attachUi` in a `ComponentActivity`, or the tool's own bridge between native code and shared code to forward the state.
