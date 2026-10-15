# Flutter

This page is for developers whose app is built with Flutter and installed from an APK file, outside the Play Store; at the end your app checks for updates by itself, downloads and verifies the APK, and installs it, with ready-made screens or with screens you draw in Dart.

## What you get

Renovo is an Android library written in Kotlin. There is no Flutter plugin and no Dart package for it. You do not need one. A Flutter app has an Android project in its `android` folder, and Renovo works there like in any Android app.

In this guide, the **host app** is your app, the one that uses Renovo. The **version file** is a small JSON document that describes the latest version of the host app. The **update UI** is the set of ready-made screens in `renovo-ui`. A **forced update** is an update the user cannot postpone.

Renovo updates the Android build only. If your Flutter app also runs on iOS, web, or desktop, those builds update in their own way.

Code on this page is a sketch. It follows the Flutter and Android documentation, but it was not compiled. Replace names such as `com.example.myapp` with yours.

## Choose your path

| Path | You write | Choose it when |
|---|---|---|
| [A. The update UI, no Dart code](#path-a-the-update-ui-no-dart-code) | About 20 lines of Kotlin in the `android` folder. Nothing in Dart. | Renovo's own dialogs and forced update screen are fine. |
| [B. Your own screens in Dart](#path-b-your-own-screens-in-dart) | Kotlin that forwards the update state through platform channels, and Dart screens. | The update screens must look like the rest of your Flutter app. |

Both paths end with [Release a version](#release-a-version), which publishes your first version file.

## Requirements

Renovo 1.0.0 has these requirements (README [Requirements](https://github.com/lightine-io/renovo#requirements)):

| What | Renovo needs | Flutter template default |
|---|---|---|
| `minSdk` | 24 or higher | `flutter.minSdkVersion` is 24 |
| `compileSdk` | 37 or higher | `flutter.compileSdkVersion` is 36 |
| Kotlin | 2.4.0 or higher | 2.4.0 in the current template. Older projects can be lower. |
| Java | 17 or higher | The template sets Java 17 |

So a Flutter app always has to raise `compileSdk`, and an app made with an older Flutter may have to raise Kotlin. Both are one-line changes.

### Raise compileSdk

Flutter's template reads `compileSdk` from the Flutter Gradle plugin. Flutter's documentation says to replace such a value with a number to change it. In `android/app/build.gradle.kts`:

```kotlin
android {
    namespace = "com.example.myapp"
    compileSdk = 37 // was: flutter.compileSdkVersion
    // ...
}
```

Android Gradle Plugin (AGP) 9.1 supports API 37, which is the AGP version in the current Flutter template. An older AGP may print a warning about an API level it was not tested with.

### Raise Kotlin

Where the Kotlin version lives depends on one Gradle property. Open `android/gradle.properties` and look for `android.builtInKotlin`.

**`android.builtInKotlin=false`** (what the current template writes). The version is in `android/settings.gradle.kts`, or `android/settings.gradle` in an older project:

```kotlin
// android/settings.gradle.kts
plugins {
    id("dev.flutter.flutter-plugin-loader") version "1.0.0"
    id("com.android.application") version "9.1.0" apply false
    id("org.jetbrains.kotlin.android") version "2.4.0" apply false
}
```

Set the last version to 2.4.0 or higher. (The AGP version above is the one the template used when this page was written. Keep your own.)

**`android.builtInKotlin=true`** (possible with Flutter 3.47 and later, after the app and all its plugins moved to built-in Kotlin). AGP 9 then has Kotlin built in, and it depends on Kotlin Gradle plugin 2.2.10. That is too low for Renovo. Android's documentation says to ask for a higher version in the top-level build file, `android/build.gradle.kts`:

```kotlin
// android/build.gradle.kts
buildscript {
    dependencies {
        classpath("org.jetbrains.kotlin:kotlin-gradle-plugin:2.4.0")
    }
}
```

Do not change `android.builtInKotlin` only because of Renovo. Flutter's migration guide says to migrate only if your app already applies the Kotlin Gradle plugin, and to follow its steps.

**After you raise Kotlin,** build and test the whole app, not only the update code. Every Flutter plugin you use is compiled with the Kotlin version of your app. Run `flutter clean`, then `flutter build apk`, and check the features that use plugins.

## Start Renovo in the Android project

Both paths need this part.

### 1. Add the dependency

In `android/app/build.gradle.kts`, add `renovo-ui` for Path A or `renovo-core` for Path B. `renovo-ui` brings `renovo-core` with it.

```kotlin
// android/app/build.gradle.kts
dependencies {
    implementation("io.lightine.renovo:renovo-ui:1.0.0") // Path A
    // implementation("io.lightine.renovo:renovo-core:1.0.0") // Path B instead
}
```

Flutter's generated `android/settings.gradle.kts` already lists `mavenCentral()` for plugins. Check that your repositories (in `android/build.gradle.kts`, under `allprojects`) list `google()` and `mavenCentral()`. The Flutter template does.

### 2. Add an Application class

Renovo starts once, when the process starts, so it belongs in an `Application` class. Create `android/app/src/main/kotlin/com/example/myapp/App.kt` in the package of `MainActivity.kt`:

```kotlin
// android/app/src/main/kotlin/com/example/myapp/App.kt
package com.example.myapp

import android.app.Application
import io.lightine.renovo.Renovo

class App : Application() {
    override fun onCreate() {
        super.onCreate()
        Renovo.init(this) {
            // Example. Replace it with the address of your own version file.
            versionUrl = "https://example.com/app/version.json"
        }
    }
}
```

Flutter's manifest template has `android:name="${applicationName}"` on `<application>`. Flutter fills that placeholder with `android.app.Application`, which is the same as having no custom class. So replace it with your class. In `android/app/src/main/AndroidManifest.xml`, change only that attribute:

```xml
<application
    android:label="myapp"
    android:name=".App"
    android:icon="@mipmap/ic_launcher">
```

You declare no permissions. Renovo adds the ones it needs to your manifest when you build. If your Flutter plugins ship their own `Application` class, keep one class only and call `Renovo.init` in it.

## Path A: the update UI, no Dart code

`Renovo.attachUi` draws the update UI over the activity. It needs a `ComponentActivity`. Flutter's usual `FlutterActivity` extends `android.app.Activity`, so it is not one. `FlutterFragmentActivity` extends `FragmentActivity`, and `FragmentActivity` extends `ComponentActivity`. So switch `MainActivity` to `FlutterFragmentActivity`:

```kotlin
// android/app/src/main/kotlin/com/example/myapp/MainActivity.kt
package com.example.myapp

import android.os.Bundle
import io.flutter.embedding.android.FlutterFragmentActivity
import io.lightine.renovo.Renovo
import io.lightine.renovo.ui.attachUi

class MainActivity : FlutterFragmentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // FlutterFragmentActivity sets its content view inside super.onCreate,
        // and attachUi must run after that.
        Renovo.attachUi(this)
    }
}
```

- Call it every time the activity is created. After a rotation, the call brings the update UI back.
- Flutter's documentation says to use `FlutterActivity` unless an Android API needs a `FragmentActivity`. The two behave the same for Dart code, but test your plugins after the switch.
- The dialogs and the forced update screen appear over the Flutter content. Dart code does nothing.
- The update UI takes its colors from the wallpaper on Android 12 and later. To change colors and texts, see the README [Theme and texts](https://github.com/lightine-io/renovo#theme-and-texts-of-the-ready-made-screens).

Now [release a version](#release-a-version).

## Path B: your own screens in Dart

Renovo's state lives in Kotlin. Your Dart screens need two things:

1. A **stream** of update states from Kotlin to Dart. Use an `EventChannel`.
2. **Actions** from Dart to Kotlin, such as "install". Use a `MethodChannel`.

Flutter's documentation also describes Pigeon, a tool that generates type-safe channel code, so you do not match strings by hand. It is a good fit if you grow past a few messages. The sketches below use plain channels because they need no extra tool.

Flutter's rule for threads: call a channel from Kotlin on the platform main thread. Renovo calls its listener on the main thread (README [Update states](https://github.com/lightine-io/renovo#actions)), so the listener can send events directly.

### Kotlin: keep the install gate

An install closes the host app. If your Dart code has unsaved or unsent data, it must be able to say "not now". Renovo asks `canInstallNow` right before every install (README [Choose when an install may start](https://github.com/lightine-io/renovo#choose-when-an-install-may-start)). Keep the answer in a small object that both `App` and `MainActivity` can reach:

```kotlin
// android/app/src/main/kotlin/com/example/myapp/InstallGate.kt
package com.example.myapp

// Dart sets this flag. Renovo reads it on the main thread right before every install.
object InstallGate {
    @Volatile
    var open: Boolean = true
}
```

Use it in `App.kt`:

```kotlin
Renovo.init(this) {
    versionUrl = "https://example.com/app/version.json"
    canInstallNow = { InstallGate.open }
}
```

While `open` is `false`, the update stays ready (`ReadyToInstall`, or `Required` waiting for the user) and nothing is installed. Without the update UI, Renovo asks again at the next `Renovo.installIfReady()`, so Dart has to call it again when the data is safe. The Dart sketch below does that.

### Kotlin: the channels

`MainActivity` can extend `FlutterActivity` here. It does not need a `ComponentActivity`.

```kotlin
// android/app/src/main/kotlin/com/example/myapp/MainActivity.kt
package com.example.myapp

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

        // Flutter runs this handler on the main thread.
        MethodChannel(messenger, "renovo/actions").setMethodCallHandler { call, result ->
            when (call.method) {
                "checkNow" -> Renovo.checkNow()
                "startDownload" -> Renovo.startDownload()
                "installIfReady" -> Renovo.installIfReady()
                "useMobileDataOnce" -> Renovo.useMobileDataOnce()
                "setInstallAllowed" -> InstallGate.open = call.argument<Boolean>("allowed") ?: false
                else -> {
                    result.notImplemented()
                    return@setMethodCallHandler
                }
            }
            result.success(null)
        }

        EventChannel(messenger, "renovo/state").setStreamHandler(object : EventChannel.StreamHandler {
            // Renovo calls the listener on the main thread, once with the current state when
            // you add it, then after every change. The main thread is where Flutter expects events.
            override fun onListen(arguments: Any?, events: EventChannel.EventSink) {
                val newListener = UpdateListener { state -> events.success(toMap(state)) }
                listener = newListener
                Renovo.addListener(newListener)
            }

            override fun onCancel(arguments: Any?) {
                removeListener()
            }
        })
    }

    override fun cleanUpFlutterEngine(flutterEngine: FlutterEngine) {
        removeListener()
        super.cleanUpFlutterEngine(flutterEngine)
    }

    private fun removeListener() {
        listener?.let { Renovo.removeListener(it) }
        listener = null
    }
}

// Maps, strings, numbers, booleans, and null pass through the channel as they are.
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

Notes:

- The channel names and the map keys are yours to choose. Keep them equal on both sides.
- Dart starts listening, and `onListen` runs. Dart stops, and `onCancel` runs. After a hot restart Flutter calls `onCancel` before it calls `onListen` again, so the sketch never keeps two listeners.
- The `when` blocks have no `else`, so the compiler tells you if a future version of Renovo adds a state.
- A `Long` becomes a Dart `int`. `total` is `null` while the size is not known.
- Do not send `Renovo.state.value` yourself. The listener already sends the current state when you add it.

### Dart: a service that wraps the channels

```dart
// lib/renovo_update.dart
import 'dart:io' show Platform;
import 'package:flutter/services.dart';

/// Talks to Renovo in the Android project. Other platforms see "no update".
class RenovoUpdate {
  static const _events = EventChannel('renovo/state');
  static const _actions = MethodChannel('renovo/actions');

  /// One map per state change. The "state" key says which state.
  static Stream<Map<String, dynamic>> get states {
    if (!Platform.isAndroid) return const Stream.empty();
    return _events
        .receiveBroadcastStream()
        .map((event) => Map<String, dynamic>.from(event as Map));
  }

  static Future<void> _call(String method, [Object? arguments]) async {
    if (!Platform.isAndroid) return;
    await _actions.invokeMethod<void>(method, arguments);
  }

  static Future<void> checkNow() => _call('checkNow');
  static Future<void> startDownload() => _call('startDownload');
  static Future<void> installIfReady() => _call('installIfReady');
  static Future<void> useMobileDataOnce() => _call('useMobileDataOnce');

  /// Tell Renovo whether an install may start now. See "Decide when an install may start".
  static Future<void> setInstallAllowed(bool allowed) =>
      _call('setInstallAllowed', {'allowed': allowed});
}
```

### Dart: a widget that shows the state

[Core without the UI](Core-without-the-UI) lists every state, what it should show, and which action fits. This widget handles the main ones. A forced update (`required`) replaces your app with a blocking screen.

```dart
// lib/update_gate.dart
import 'package:flutter/material.dart';
import 'renovo_update.dart';

/// Wraps your app. Shows a small update bar, or a blocking screen for a forced update.
class UpdateGate extends StatelessWidget {
  const UpdateGate({super.key, required this.child});
  final Widget child;

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<Map<String, dynamic>>(
      stream: RenovoUpdate.states,
      builder: (context, snapshot) {
        final state = snapshot.data;
        if (state == null) return child;
        if (state['state'] == 'required') {
          // A forced update: nothing but this screen until it is installed.
          return Scaffold(body: Center(child: _bar(state, forced: true)));
        }
        return Column(children: [
          _bar(state, forced: false),
          Expanded(child: child),
        ]);
      },
    );
  }

  Widget _bar(Map<String, dynamic> s, {required bool forced}) {
    final version = s['version'];
    final key = forced ? (s['step'] as String? ?? 'waitingForUser') : s['state'] as String;
    String? text;
    String? label;
    VoidCallback? action;
    switch (key) {
      case 'available':
        text = 'Version $version is available.';
        label = 'Download';
        action = RenovoUpdate.startDownload;
      case 'downloading':
        // A background download stays silent. Show it only when the user started it.
        if (forced || s['userInitiated'] == true) {
          final total = s['total'] as int?;
          final done = s['bytes'] as int? ?? 0;
          text = total == null ? 'Downloading...' : 'Downloading, ${done * 100 ~/ total}%';
        }
      case 'readyToInstall':
        text = 'Version $version is ready to install.';
        label = 'Install';
        action = RenovoUpdate.installIfReady; // or InstallGuard.install, see below
      case 'permissionNeeded':
        text = 'Allow this app to install updates in the settings.';
        label = 'Open settings';
        action = RenovoUpdate.installIfReady;
      case 'installing':
        text = 'Installing...';
      case 'waitingForUser': // forced update only
        text = 'Version $version is required.';
        label = 'Update now';
        action = RenovoUpdate.startDownload;
      case 'waitingForNetwork':
        text = 'Waiting for an allowed network.';
        if (forced && s['canUseMobileData'] == true) {
          label = 'Use mobile data';
          action = RenovoUpdate.useMobileDataOnce;
        }
      case 'failed':
        // Show a failure only when the user started the action, or in a forced update.
        if (forced || s['userInitiated'] == true) {
          text = 'The update failed: ${s['reason']}.';
          label = 'Try again';
          action = s['version'] == null && !forced
              ? RenovoUpdate.checkNow
              : RenovoUpdate.startDownload;
        }
      case 'unsupported':
        if (forced) text = 'This device cannot install it. Ask whoever installed the app.';
    }
    if (text == null) return const SizedBox.shrink();
    return Material(
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Row(children: [
          Expanded(child: Text(text)),
          if (label != null) FilledButton(onPressed: action, child: Text(label)),
        ]),
      ),
    );
  }
}
```

Use it above your app content, for example `home: UpdateGate(child: HomePage())` in your `MaterialApp`, or in its `builder`. Add a "Check for updates" button that calls `RenovoUpdate.checkNow()` if you want one.

What your screens must do (the same list as in [Core without the UI](Core-without-the-UI)):

- **Block the app during a forced update.** `required` means the user cannot postpone this update. The widget above shows only the update screen. See [Forced updates](Forced-updates).
- **Offer the install.** Downloads start by themselves, so most users first meet `readyToInstall`.
- **Keep background failures quiet.** A failure with `userInitiated` set to `false` is not for a pop-up.
- **Show a download the user started.**

### Decide when an install may start

An install closes the app. Do not let it start while data is unsent or unsaved. The rule has three parts, and they match the README exactly:

1. Dart tells Kotlin the answer with `RenovoUpdate.setInstallAllowed(...)`. Kotlin keeps it in `InstallGate`, and `canInstallNow` reads it.
2. While the answer is `false`, `Renovo.installIfReady()` does not install. The update stays ready.
3. When the answer becomes `true`, Dart calls `RenovoUpdate.installIfReady()` again if the user has already agreed to install.

A sketch of a Dart class that does this:

```dart
// lib/install_guard.dart
import 'renovo_update.dart';

/// Holds an install request until it is safe. Call setSafe from your own code.
class InstallGuard {
  bool _safe = true;
  bool _wanted = false; // the user tapped "Install" while it was not safe

  Future<void> setSafe(bool safe) async {
    _safe = safe;
    await RenovoUpdate.setInstallAllowed(safe);
    // Order matters: the flag reaches Kotlin first, then the install is asked for.
    if (safe && _wanted) {
      _wanted = false;
      await RenovoUpdate.installIfReady();
    }
  }

  /// Use this as the action of your "Install" button.
  Future<void> install() async {
    if (_safe) {
      await RenovoUpdate.installIfReady();
    } else {
      _wanted = true; // show "The update installs when your data is sent."
    }
  }
}
```

For example, call `guard.setSafe(false)` when your sync starts and `guard.setSafe(true)` when it ends. The same rule applies to a forced update: while `canInstallNow` returns `false`, a forced update waits too (README [Forced updates](https://github.com/lightine-io/renovo#forced-updates)). So set the answer back to `true` as soon as your data is safe.

If you need no delay, skip all of this: leave `InstallGate.open` at `true` and call `installIfReady` from the button.

Now [release a version](#release-a-version).

## Release a version

The README explains the two ways to give Renovo the version information, in [Where the version information comes from](https://github.com/lightine-io/renovo#where-the-version-information-comes-from). This section covers what is special for Flutter.

### 1. Set the version in pubspec.yaml

Flutter takes the version from `pubspec.yaml`:

```yaml
version: 1.1.0+2
```

The part before `+` is the version name (`versionName`). The number after `+` is the build number, which becomes the Android `versionCode`. Raise it for every release. Renovo installs only a version code higher than the installed one. The template's `android/app/build.gradle.kts` already has `versionCode = flutter.versionCode` and `versionName = flutter.versionName`, so you edit `pubspec.yaml` only.

### 2. Build one universal APK

```sh
flutter build apk
```

Without `--split-per-abi`, Flutter builds one APK with the native code for every architecture. It is larger, but it is one complete APK, and Renovo installs exactly one complete APK per version file. The file is `build/app/outputs/flutter-apk/app-release.apk`.

Do not use `--split-per-abi` for the file you publish. It makes one APK per architecture, and Flutter adds a number based on the architecture, times 1000, to each version code. A version file has one `versionCode` and one `apkUrl`, so it cannot describe them. Do not use `flutter build appbundle` either: Renovo does not install app bundles.

### 3. Sign with the same key every time

Android refuses an update signed with another key, and Renovo checks the signing certificate before it installs (`FailureReason.SignatureMismatch`). Flutter's template signs release builds with the debug key, so `flutter run --release` works. A debug key is made per computer, so a build from another computer or a CI server would not be accepted as an update.

Create your own keystore once and use it for every release. Flutter's guide [Build and release an Android app](https://docs.flutter.dev/deployment/android) shows how: `keytool` to create the keystore, `android/key.properties` for the passwords, and a `release` signing config in `android/app/build.gradle.kts`. Keep the keystore and `key.properties` out of source control and back them up. If you lose the key, no installed app can update again.

The key is also what Google's developer verification registers (README [Google developer verification](https://github.com/lightine-io/renovo#google-developer-verification)).

### 4. Write the version file

The values come from the build you just made:

```json
{
  "versionCode": 2,
  "versionName": "1.1.0",
  "apkUrl": "https://example.com/app/app-1.1.0.apk",
  "sha256": "3b4c8f0e2a9d7c61e5f04b2a8d9c3e7f1a6b5c4d3e2f1a0b9c8d7e6f5a4b3c2d",
  "size": 25165824
}
```

| Field | Flutter value |
|---|---|
| `versionCode` | The number after `+` in `pubspec.yaml`. |
| `versionName` | The part before `+`. |
| `apkUrl` | The HTTPS address where you upload `app-release.apk`. |
| `sha256`, `size` | Computed from `build/app/outputs/flutter-apk/app-release.apk`. The README shows the commands in [Compute the hash and the size](https://github.com/lightine-io/renovo#compute-the-hash-and-the-size). |

For forced updates, release notes, and hosting, see the README [Fields](https://github.com/lightine-io/renovo#fields) table and [Hosting](https://github.com/lightine-io/renovo#hosting). Upload the APK first, then `version.json`.

### 5. Try it

Follow the README steps in [Path 2, Step 5. Try it](https://github.com/lightine-io/renovo#step-5-try-it-1), with these Flutter changes:

1. Build and install the first version (`+1`) with the same signing config you will use for version `+2`. For example, run `flutter build apk` and install the APK with `adb install`.
2. Change `pubspec.yaml` to `version: 1.1.0+2` and run `flutter build apk` again.
3. Compute the hash and the size, write `version.json`, and upload the APK first.
4. Open the installed app.

Path A shows "Ready to install". Path B shows what your widget draws for `readyToInstall`.

Nothing happens? Add `logger = RenovoLogger { message, error -> Log.d("Renovo", message, error) }` to the `Renovo.init` block and read Logcat (`adb logcat`). See also [Troubleshooting](Troubleshooting).

## Limits to know

- **Hot reload and hot restart** do not restart Renovo. It starts with the process. After you change Kotlin code, stop the app and run it again.
- **A debug build started with `flutter run`** is for testing the screens. Build the APK you publish with `flutter build apk`, as in the README [Known limits](https://github.com/lightine-io/renovo#known-limits).
- **Plugins.** Renovo adds the permissions listed in the README [What Renovo adds to your manifest](https://github.com/lightine-io/renovo#what-renovo-adds-to-your-manifest). Check the merged manifest of your app after you add it.
- **Other platforms.** Renovo does nothing on iOS, web, or desktop. The Dart service above returns "no update" there.

More in the wiki: [Other stacks](Other-stacks), [Core without the UI](Core-without-the-UI), [Forced updates](Forced-updates), [Signing and verification](Signing-and-verification).
