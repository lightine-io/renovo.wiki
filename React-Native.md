# React Native

This page is for developers whose app is built with React Native, with or without Expo, and installed from an APK file outside the Play Store; at the end your app checks for updates by itself, downloads and verifies the APK, and installs it, with ready-made screens or with screens you draw in JavaScript.

## What you get

Renovo is an Android library written in Kotlin. There is no npm package for it. You do not need one. A React Native app has an Android project, and Renovo works there like in any Android app. With Expo, you keep Renovo in a small local module, so a regenerated `android` folder never loses it.

In this guide, the **host app** is your app, the one that uses Renovo. The **version file** is a small JSON document that describes the latest version of the host app. The **update UI** is the set of ready-made screens in `renovo-ui`. A **forced update** is an update the user cannot postpone.

Renovo updates the Android build only. An update replaces the whole app, native code and JavaScript bundle together. If your app also runs on iOS, that build updates in its own way.

Code on this page is a sketch. It follows the React Native, Expo, and Android documentation and the source of the current templates, but it was not compiled or run. Replace names such as `com.example.myapp` with yours.

## Choose your path

| Path | You write | Choose it when |
|---|---|---|
| [A. Bare React Native, the update UI](#path-a-bare-react-native-with-the-update-ui) | About 15 lines of Kotlin in the `android` folder. Nothing in JavaScript. | Your app has an `android` folder that you edit, and Renovo's own dialogs and forced update screen are fine. |
| [B. Expo, the update UI](#path-b-expo-with-the-update-ui) | A small local Expo module with about 40 lines of Kotlin and one config entry. Nothing in JavaScript. | Your app is made with Expo, and the `android` folder is generated (Continuous Native Generation). |
| [C. Your own screens in JavaScript](#path-c-your-own-screens-in-javascript) | Kotlin that forwards the update state to JavaScript, and React components. | The update screens must look like the rest of your app. Works with bare React Native and with Expo. |

Every path ends at [Release a version](#release-a-version), which builds the APK and publishes your first version file. [Let JavaScript decide when an install may start](#let-javascript-decide-when-an-install-may-start) applies to all three.

## Requirements

Renovo 1.0.0 has these requirements (README [Requirements](https://github.com/lightine-io/renovo#requirements)). The two right columns show what the templates use today:

| What | Renovo needs | React Native 0.87 template | React Native 0.86 (Expo SDK 57) |
|---|---|---|---|
| `minSdk` | 24 or higher | 24 | 24 |
| `compileSdk` | 37 or higher | 37 | 36 |
| Kotlin | 2.4.0 or higher | 2.2.0 | 2.1.20 |
| Java | 17 or higher | React Native's Gradle plugin sets Java 17 | the same |
| Android Gradle Plugin (AGP) | not set by Renovo | 9.2.1 | 8.12.0 |

So every React Native app has to raise Kotlin, and an app on React Native 0.86 or older has to raise `compileSdk` too. Both are small changes. Expo SDK 57 uses React Native 0.86.3.

Two limits from the tools, not from Renovo:

- Kotlin's own compatibility table lists the AGP versions each Kotlin Gradle plugin was tested with. Kotlin 2.4.0 to 2.4.10 lists AGP up to 9.1.0. Kotlin 2.4.20 and 2.4.21 list AGP 8.5.2 up to 9.3.1. So use **Kotlin 2.4.21**, the version Renovo is built with. It fits both AGP versions in the table above.
- Android's table says API level 37 needs AGP 9.1.1 or higher. React Native 0.87 has AGP 9.2.1. On React Native 0.86 and older, AGP 8.12 is below that. Upgrading to React Native 0.87 is the clean way. Staying on 0.86 may print a warning about an untested API level. Test the build before you rely on it.

### Raise Kotlin in bare React Native

React Native's Gradle plugin brings its own Kotlin Gradle plugin. A comment in its build file says the plugin defines the Kotlin and AGP version. The `kotlinVersion` value in the template's `ext` block is not read by React Native's own plugin. Some third-party libraries do read it. So set both, in `android/build.gradle`:

```groovy
// Sketch: android/build.gradle
buildscript {
    ext {
        // ... other values stay
        kotlinVersion = "2.4.21" // was "2.2.0"
    }
    repositories {
        google()
        mavenCentral()
    }
    dependencies {
        classpath("com.android.tools.build:gradle")
        classpath("com.facebook.react:react-native-gradle-plugin")
        // Android's AGP 9 notes say to add the version here to use a higher Kotlin plugin.
        classpath("org.jetbrains.kotlin:kotlin-gradle-plugin:2.4.21") // was: no version
    }
}
```

Then check which version Gradle uses: run `./gradlew buildEnvironment` in the `android` folder and look for `kotlin-gradle-plugin` in the output.

### Raise Kotlin in Expo

Expo's `expo-build-properties` plugin has a `kotlinVersion` option, documented as "Overrides the Kotlin version used when building the app". It writes the Gradle property `android.kotlinVersion`. Expo's Gradle plugin reads that property and uses it as the Kotlin version for Expo's own modules. For Kotlin 2.3.0 and higher, Expo's plugin picks a matching KSP version by itself.

Install the plugin, then add it to `app.json`:

```sh
npx expo install expo-build-properties
```

```json
{
  "expo": {
    "plugins": [
      [
        "expo-build-properties",
        {
          "android": {
            "kotlinVersion": "2.4.21",
            "compileSdkVersion": 37,
            "buildToolsVersion": "37.0.0"
          }
        }
      ]
    ]
  }
}
```

`compileSdkVersion` and `buildToolsVersion` are options of the same plugin. `buildToolsVersion` 37.0.0 is the value the React Native 0.87 template uses for `compileSdk` 37.

**Check the result.** Run `npx expo prebuild --clean`, then `./gradlew buildEnvironment` in the `android` folder, and look for the Kotlin Gradle plugin version. Expo's docs say what the option is for, but they do not say that it changes the Kotlin Gradle plugin itself. If the plugin still shows an old version, the explicit `classpath` line from the bare React Native section is needed in the generated `android/build.gradle`. In Expo that means a config plugin with `withProjectBuildGradle`, which edits the file as text. Expo calls such string-based mods fragile (see [Path B](#path-b-expo-with-the-update-ui)), so try the option above first.

### After you raise Kotlin

Every native library in your app is compiled with the Kotlin version of the app. Build the whole app, run it, and test the features that use native libraries. Do this before you add any Renovo code. The Kotlin change is the part most likely to need work.

## Path A: bare React Native with the update UI

Follow this path if your project has an `android` folder that you edit by hand. At the end the update UI appears over your app.

### 1. Add the dependency

In `android/app/build.gradle`, add `renovo-ui`. It brings `renovo-core` with it.

```groovy
// android/app/build.gradle
dependencies {
    // The lines that are already there stay.
    implementation("io.lightine.renovo:renovo-ui:1.0.0")
}
```

React Native's Gradle plugin already adds `google()` and `mavenCentral()` for the app. You add no repository.

### 2. Start Renovo in MainApplication

The template already has a `MainApplication` class, registered in the manifest as `android:name=".MainApplication"`. Add one import and one call to its `onCreate`. The rest of the file stays as it is.

```kotlin
// Sketch: android/app/src/main/java/com/example/myapp/MainApplication.kt
import io.lightine.renovo.Renovo

class MainApplication : Application(), ReactApplication {
    // reactHost stays as it is.

    override fun onCreate() {
        super.onCreate()
        loadReactNative(this) // the template's own call
        // Renovo does not depend on React Native, so the order does not matter.
        Renovo.init(this) {
            // Example. Replace it with the address of your own version file.
            versionUrl = "https://example.com/app/version.json"
        }
    }
}
```

`versionUrl` is the HTTPS address of your version file. You write the file in [Release a version](#release-a-version). You declare no permissions. Renovo adds the ones it needs to your manifest when you build (README [What Renovo adds to your manifest](https://github.com/lightine-io/renovo#what-renovo-adds-to-your-manifest)).

### 3. Show the update UI in MainActivity

`Renovo.attachUi(this)` needs a `ComponentActivity`, and it adds its view with `addContentView`. So it must run after the activity set its content view.

Both conditions hold in React Native. In React Native's source, `ReactActivity` extends `AppCompatActivity`, which is a `ComponentActivity`. `ReactActivity.onCreate` calls `super.onCreate` and then its delegate's `onCreate`, which starts the React surface and calls `setContentView`. So after `super.onCreate(...)` in your `MainActivity`, the content view is set.

```kotlin
// Sketch: android/app/src/main/java/com/example/myapp/MainActivity.kt
import android.os.Bundle
import io.lightine.renovo.Renovo
import io.lightine.renovo.ui.attachUi

class MainActivity : ReactActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Renovo.attachUi(this)
    }

    // getMainComponentName and createReactActivityDelegate stay as they are.
}
```

Notes:

- The template does not override `onCreate`. React Native documentation for `react-native-screens` (through React Navigation) says to call `super.onCreate(savedInstanceState)`. Some older guides and the Expo template use `super.onCreate(null)`. Both work with `attachUi`, because the call comes after. With `null`, Android cannot restore the dialog state of the update UI after Android ended your process, so a dismissed dialog may show again. That is harmless.
- In a **debug** build on Android 17, React Native first asks for the local network permission and only then calls `setContentView`. If the update UI is missing there, also call `Renovo.attachUi(this)` from `onResume`. A second call for the same activity does nothing. Release builds do not ask, so they are not affected.
- The update UI is a Compose view on top of React Native's root view. Where it draws nothing, touches go through to your app. Dialogs open in their own window, as in any app that uses `attachUi`.

The update UI takes its colors from the wallpaper on Android 12 and later. README [Theme and texts of the ready-made screens](https://github.com/lightine-io/renovo#theme-and-texts-of-the-ready-made-screens) shows how to give it your own colors.

Now [release a version](#release-a-version).

## Path B: Expo with the update UI

Expo apps normally have no `android` folder in source control. Expo generates it with **Continuous Native Generation**, also called CNG. The command is `npx expo prebuild`. Expo's documentation says that changes made by hand in `android` are at risk: they are lost when you run prebuild with `--clean`, and a prebuild without `--clean` can give different results. So do not put `Renovo.init` into the generated `MainApplication.kt`.

Expo offers two ways to change native code in a generated project:

| Way | How it works | Fragility |
|---|---|---|
| A config plugin with `withMainApplication` and `withMainActivity` | Edits the text of `MainApplication` and `MainActivity` with string matching during prebuild. | Expo's docs say these string-based mods rely on regular expressions, "may cause the build to break", and should be used sparingly. A new Expo SDK can change the text they look for. Expo's docs say to prefer native code with the Expo Modules API instead. |
| **A local Expo module with lifecycle listeners** | A Kotlin class in your project hooks into `Application` and `Activity`. Expo's autolinking finds it. No generated file is edited. | Uses documented interfaces. Nothing to patch. |

This page uses the module. Expo's template calls `ApplicationLifecycleDispatcher.onApplicationCreate(this)` in `MainApplication` and wraps the activity delegate in `ReactActivityDelegateWrapper`. Those two calls are what run your listeners.

Two things you must know first:

- **Expo Go cannot run this.** Expo Go is a fixed app. It cannot load native code that you add. You need a **development build**, your own debug app with `expo-dev-client`. Build it with `npx expo run:android`, or with EAS Build: `eas build --platform android --profile development`.
- A change to native code, including this module, needs a new build. Reloading JavaScript is not enough.

### 1. Create the local module

In the folder with `package.json`, run:

```sh
npx create-expo-module@latest --local
```

Give the module the name `renovo-update`. The command creates `modules/renovo-update` with `android`, `ios`, `src`, `expo-module.config.json`, and `index.ts`. Keep `android`, `expo-module.config.json`, and `index.ts`. Delete `ios` and `src`. The files below replace the rest. The names in the sketch use the package `expo.modules.renovoupdate`. If the command picked another package, use that one.

Set the platforms to Android only:

```json
{
  "platforms": ["android"],
  "android": {
    "modules": ["expo.modules.renovoupdate.RenovoUpdateModule"]
  }
}
```

### 2. Add the dependency

The module's `android/build.gradle` comes from the template. Add a `dependencies` block at the end. The rest of the file stays.

```groovy
// modules/renovo-update/android/build.gradle
dependencies {
    implementation("io.lightine.renovo:renovo-ui:1.0.0")
}
```

### 3. Write the Kotlin files

The module class has no functions yet. Expo needs it so the module has a name. [Path C](#path-c-your-own-screens-in-javascript) adds functions to it.

```kotlin
// Sketch: modules/renovo-update/android/src/main/java/expo/modules/renovoupdate/RenovoUpdateModule.kt
package expo.modules.renovoupdate

import expo.modules.kotlin.modules.Module
import expo.modules.kotlin.modules.ModuleDefinition

class RenovoUpdateModule : Module() {
    override fun definition() = ModuleDefinition {
        Name("RenovoUpdate")
    }
}
```

The install gate is a flag that your JavaScript can set later. Keep it now, so `canInstallNow` is ready (see [Let JavaScript decide when an install may start](#let-javascript-decide-when-an-install-may-start)).

```kotlin
// Sketch: modules/renovo-update/android/src/main/java/expo/modules/renovoupdate/InstallGate.kt
package expo.modules.renovoupdate

// JavaScript sets this flag. Renovo reads it on the main thread right before every install.
object InstallGate {
    @Volatile
    var open: Boolean = true
}
```

The package class is where Expo's lifecycle listeners are created. Expo's docs say you do not register this class anywhere: autolinking finds files whose names end in `Package.kt` and that implement `Package`.

```kotlin
// Sketch: modules/renovo-update/android/src/main/java/expo/modules/renovoupdate/RenovoUpdatePackage.kt
package expo.modules.renovoupdate

import android.app.Activity
import android.app.Application
import android.content.Context
import androidx.activity.ComponentActivity
import expo.modules.core.interfaces.ApplicationLifecycleListener
import expo.modules.core.interfaces.Package
import expo.modules.core.interfaces.ReactActivityLifecycleListener
import io.lightine.renovo.Renovo
import io.lightine.renovo.ui.attachUi

class RenovoUpdatePackage : Package {

    // Runs in Application.onCreate, through Expo's ApplicationLifecycleDispatcher.
    override fun createApplicationLifecycleListeners(context: Context): List<ApplicationLifecycleListener> =
        listOf(
            object : ApplicationLifecycleListener {
                override fun onCreate(application: Application) {
                    Renovo.init(application) {
                        // Example. Replace it with the address of your own version file.
                        versionUrl = "https://example.com/app/version.json"
                        canInstallNow = { InstallGate.open }
                    }
                }
            },
        )

    override fun createReactActivityLifecycleListeners(activityContext: Context): List<ReactActivityLifecycleListener> =
        listOf(
            object : ReactActivityLifecycleListener {
                // Expo calls this after the activity has set its content view. That is the moment
                // attachUi needs. The call is safe to repeat for the same activity.
                override fun onContentChanged(activity: Activity) {
                    (activity as? ComponentActivity)?.let { Renovo.attachUi(it) }
                }
            },
        )
}
```

Why `onContentChanged` and not `onCreate`: Expo can delay loading the app, for example while a splash screen waits. Then the listener's `onCreate` runs before the content view exists, and a view added by `attachUi` would be removed by the later `setContentView`. In the source of `expo-modules-core` 57, `onContentChanged` is documented in the interface as called when `setContentView` runs, and Expo calls it after the app is loaded. Expo's lifecycle page lists only `onCreate`, `onResume`, `onPause`, `onDestroy`, `onNewIntent`, and `onBackPressed`. If your Expo version has no `onContentChanged`, the build fails at this line. Then use `onResume(activity)` with the same body.

### 4. Raise Kotlin and compileSdk

Do the steps in [Raise Kotlin in Expo](#raise-kotlin-in-expo). Then regenerate the native project and build:

```sh
npx expo install expo-dev-client
npx expo prebuild --clean
npx expo run:android
```

The development build starts and shows the update UI when the version file names a higher `versionCode`. To see that, you need a version file and a second APK: go on to [Release a version](#release-a-version).

## Path C: your own screens in JavaScript

Follow this path if the update screens must look like the rest of your app. Kotlin forwards each `UpdateState` to JavaScript as an event. JavaScript calls Renovo's actions. You use only `renovo-core`.

### Which native module

JavaScript talks to Kotlin through a **native module**. Two routes are documented. Pick one:

| Your app | Route | Why |
|---|---|---|
| Bare React Native, no Expo | [C1. A Turbo Native Module](#c1-bare-react-native-a-turbo-native-module) | It is what React Native's documentation recommends. It needs no extra package. |
| Expo | [C2. An Expo module](#c2-expo-an-expo-module) | One Kotlin class with `Events`, `Function`, and `sendEvent`. No code generation. It works with the local module from Path B. |

Notes on the choice:

- A **Turbo Native Module** has a typed JavaScript spec. React Native's **Codegen** reads the spec at build time and generates the Java base class for the module. The spec is the source of truth.
- React Native 0.82 and later run only on the New Architecture, and a Turbo Native Module is the New Architecture's way to write a native module. The old module API is still in the documentation under "Legacy Architecture", but there is no reason to start with it.
- The Expo Modules API also works in a bare app, after `npx install-expo-modules@latest`. That adds the `expo` package and changes your project. For a bare app that does not use Expo, the Turbo route is smaller.

### Kotlin both routes share

Two small files. Put them in your app package for C1, or in `expo.modules.renovoupdate` for C2. `InstallGate` is the flag from Path B.

```kotlin
// Sketch: InstallGate.kt
// JavaScript sets this flag. Renovo reads it on the main thread right before every install.
object InstallGate {
    @Volatile
    var open: Boolean = true
}
```

`updateEvent` turns a state into plain values, so the bridge needs no Renovo type. It has no `else` branch: the compiler tells you if a future version of Renovo adds a state. [Core without the UI](Core-without-the-UI) says what each state means.

```kotlin
// Sketch: UpdateEvent.kt
import io.lightine.renovo.UpdateState
import io.lightine.renovo.UpdateStep

// Keys with a null value are left out, so the JavaScript type marks them as optional.
fun updateEvent(state: UpdateState): Map<String, Any> =
    rawEvent(state).mapNotNull { (key, value) -> value?.let { key to it } }.toMap()

private fun rawEvent(state: UpdateState): Map<String, Any?> = when (state) {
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
    is UpdateState.Required -> mapOf("state" to "required", "version" to state.info.versionName) + stepEvent(state.step)
}

private fun stepEvent(step: UpdateStep): Map<String, Any?> = when (step) {
    UpdateStep.WaitingForUser -> mapOf("step" to "waitingForUser")
    is UpdateStep.Downloading -> mapOf("step" to "downloading", "bytes" to step.progress.bytesDownloaded, "total" to step.progress.totalBytes)
    is UpdateStep.WaitingForNetwork -> mapOf("step" to "waitingForNetwork", "canUseMobileData" to step.canUseMobileData)
    UpdateStep.PermissionNeeded -> mapOf("step" to "permissionNeeded")
    UpdateStep.Installing -> mapOf("step" to "installing")
    is UpdateStep.Failed -> mapOf("step" to "failed", "reason" to step.reason.name)
    UpdateStep.Unsupported -> mapOf("step" to "unsupported")
}
```

Two rules apply to both routes:

- Renovo calls a listener on the main thread, once with the current state when you add it, and after every change. The sketches add and remove the listener on the main thread, and call Renovo's actions on the main thread too. The README examples call them from button clicks, which are on the main thread. A native module method does not start there, so the sketches post to the main thread.
- The listener sends the current state right when it is added. JavaScript must subscribe to the event first, and only then start the native listener. Otherwise it would miss the first state.

### C1. Bare React Native: a Turbo Native Module

This follows React Native's guide [Native Modules in current React Native](https://reactnative.dev/docs/turbo-native-modules-introduction) and the guide [Emit custom events from your Native Modules](https://reactnative.dev/docs/the-new-architecture/native-modules-custom-events).

**1. Add the dependency and start Renovo.** In `android/app/build.gradle`, add `implementation("io.lightine.renovo:renovo-core:1.0.0")`. In `MainApplication.onCreate`, call `Renovo.init` as in Path A, with the gate. The module is added to the same file in step 5.

```kotlin
// Sketch: MainApplication.kt, inside onCreate
Renovo.init(this) {
    // Example. Replace it with the address of your own version file.
    versionUrl = "https://example.com/app/version.json"
    canInstallNow = { InstallGate.open }
}
```

`MainActivity` stays as the template has it. You do not call `attachUi`.

**2. Write the spec.** The spec is a TypeScript file in a folder that Codegen reads. The event has one payload type. The strings are the ones `updateEvent` sends.

```ts
// Sketch: specs/NativeRenovoUpdate.ts
import type {CodegenTypes, TurboModule} from 'react-native';
import {TurboModuleRegistry} from 'react-native';

export type UpdateEvent = {
  state: string;
  step?: string | null;
  version?: string | null;
  userInitiated?: boolean | null;
  bytes?: number | null;
  total?: number | null;
  reason?: string | null;
  canUseMobileData?: boolean | null;
};

export interface Spec extends TurboModule {
  start(): void;
  stop(): void;
  checkNow(): void;
  startDownload(): void;
  installIfReady(): void;
  useMobileDataOnce(): void;
  setInstallAllowed(allowed: boolean): void;
  readonly onState: CodegenTypes.EventEmitter<UpdateEvent>;
}

// get() returns null when the module is missing, for example on iOS.
export default TurboModuleRegistry.get<Spec>('RenovoUpdate');
```

**3. Tell Codegen where the spec is.** In the app's `package.json`:

```json
"codegenConfig": {
  "name": "RenovoUpdateSpec",
  "type": "modules",
  "jsSrcsDir": "specs",
  "android": {
    "javaPackageName": "com.example.myapp"
  }
}
```

React Native's guide says Codegen runs by itself when you build the Android app. For a property named `onState`, Codegen generates a method `emitOnState` in the Java base class `NativeRenovoUpdateSpec`. Its payload is a map whose keys must match the properties of the spec type.

**4. Write the module.**

```kotlin
// Sketch: android/app/src/main/java/com/example/myapp/RenovoUpdateModule.kt
package com.example.myapp

import android.os.Handler
import android.os.Looper
import com.facebook.react.bridge.Arguments
import com.facebook.react.bridge.ReactApplicationContext
import io.lightine.renovo.Renovo
import io.lightine.renovo.UpdateListener

class RenovoUpdateModule(reactContext: ReactApplicationContext) : NativeRenovoUpdateSpec(reactContext) {
    private val main = Handler(Looper.getMainLooper())
    private var listener: UpdateListener? = null // used on the main thread only

    override fun getName() = NAME

    override fun start() {
        main.post {
            if (listener != null) return@post
            val created = UpdateListener { state -> emitOnState(Arguments.makeNativeMap(updateEvent(state))) }
            listener = created
            Renovo.addListener(created) // calls the listener at once with the current state
        }
    }

    override fun stop() {
        main.post { removeListener() }
    }

    override fun invalidate() {
        main.post { removeListener() }
        super.invalidate()
    }

    private fun removeListener() {
        listener?.let { Renovo.removeListener(it) }
        listener = null
    }

    override fun checkNow() {
        main.post { Renovo.checkNow() }
    }

    override fun startDownload() {
        main.post { Renovo.startDownload() }
    }

    override fun installIfReady() {
        main.post { Renovo.installIfReady() }
    }

    override fun useMobileDataOnce() {
        main.post { Renovo.useMobileDataOnce() }
    }

    override fun setInstallAllowed(allowed: Boolean) {
        InstallGate.open = allowed // set at once, so a later installIfReady sees it
    }

    companion object {
        const val NAME = "RenovoUpdate"
    }
}
```

**5. Write the package and register it.** The package follows the `BaseReactPackage` pattern from React Native's guide.

```kotlin
// Sketch: android/app/src/main/java/com/example/myapp/RenovoUpdatePackage.kt
package com.example.myapp

import com.facebook.react.BaseReactPackage
import com.facebook.react.bridge.NativeModule
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.module.model.ReactModuleInfo
import com.facebook.react.module.model.ReactModuleInfoProvider

class RenovoUpdatePackage : BaseReactPackage() {

    override fun getModule(name: String, reactContext: ReactApplicationContext): NativeModule? =
        if (name == RenovoUpdateModule.NAME) RenovoUpdateModule(reactContext) else null

    override fun getReactModuleInfoProvider() = ReactModuleInfoProvider {
        mapOf(
            RenovoUpdateModule.NAME to ReactModuleInfo(
                name = RenovoUpdateModule.NAME,
                className = RenovoUpdateModule.NAME,
                canOverrideExistingModule = false,
                needsEagerInit = false,
                isCxxModule = false,
                isTurboModule = true,
            ),
        )
    }
}
```

In `MainApplication`, add the package to the list that the template already has:

```kotlin
// Sketch: MainApplication.kt
PackageList(this).packages.apply {
    // Packages that cannot be autolinked yet can be added manually here, for example:
    // add(MyReactNativePackage())
    add(RenovoUpdatePackage())
}
```

**6. Write the JavaScript adapter.** One small file is the only place that knows which route you chose. The components below use only this file.

```ts
// Sketch: src/renovoUpdate.ts
import NativeRenovoUpdate, {type UpdateEvent} from '../specs/NativeRenovoUpdate';

export type {UpdateEvent};

// Subscribes first, then starts the native listener, so the first state is not missed.
export function subscribe(listener: (event: UpdateEvent) => void): () => void {
  if (NativeRenovoUpdate == null) {
    return () => {};
  }
  const subscription = NativeRenovoUpdate.onState(listener);
  NativeRenovoUpdate.start();
  return () => {
    subscription.remove();
    NativeRenovoUpdate.stop();
  };
}

export const checkNow = () => NativeRenovoUpdate?.checkNow();
export const startDownload = () => NativeRenovoUpdate?.startDownload();
export const installIfReady = () => NativeRenovoUpdate?.installIfReady();
export const useMobileDataOnce = () => NativeRenovoUpdate?.useMobileDataOnce();
export const setInstallAllowed = (allowed: boolean) => NativeRenovoUpdate?.setInstallAllowed(allowed);
```

Then build the app. Codegen runs during the build. Go on to [The screens](#the-screens).

### C2. Expo: an Expo module

Start from the module in [Path B](#path-b-expo-with-the-update-ui) (steps 1 to 4), with these changes:

- In `android/build.gradle`, use `implementation("io.lightine.renovo:renovo-core:1.0.0")`. You draw the screens, so you do not need `renovo-ui`.
- In `RenovoUpdatePackage.kt`, keep the application listener with `Renovo.init`. Remove the function `createReactActivityLifecycleListeners` and the imports only it used (`Activity`, `ComponentActivity`, `ReactActivityLifecycleListener`, `attachUi`).
- Add `UpdateEvent.kt` from [Kotlin both routes share](#kotlin-both-routes-share) to the module, in the package `expo.modules.renovoupdate`. `InstallGate.kt` is already there.

Then fill in the module class. This uses the Expo Modules API: `Name`, `Events`, `Function`, `sendEvent`, and `OnStartObserving` with `OnStopObserving`, which run when the first JavaScript listener is added and when the last one is removed.

```kotlin
// Sketch: modules/renovo-update/android/src/main/java/expo/modules/renovoupdate/RenovoUpdateModule.kt
package expo.modules.renovoupdate

import android.os.Handler
import android.os.Looper
import expo.modules.kotlin.modules.Module
import expo.modules.kotlin.modules.ModuleDefinition
import io.lightine.renovo.Renovo
import io.lightine.renovo.UpdateListener

class RenovoUpdateModule : Module() {
    private val main = Handler(Looper.getMainLooper())
    private var listener: UpdateListener? = null // used on the main thread only

    private fun onMain(block: () -> Unit) {
        main.post(block)
    }

    override fun definition() = ModuleDefinition {
        Name("RenovoUpdate")
        Events("onState")

        OnStartObserving("onState") {
            onMain {
                if (listener == null) {
                    val created = UpdateListener { state -> sendEvent("onState", updateEvent(state)) }
                    listener = created
                    Renovo.addListener(created) // calls the listener at once with the current state
                }
            }
        }

        OnStopObserving("onState") {
            onMain {
                listener?.let { Renovo.removeListener(it) }
                listener = null
            }
        }

        Function("checkNow") { onMain { Renovo.checkNow() } }
        Function("startDownload") { onMain { Renovo.startDownload() } }
        Function("installIfReady") { onMain { Renovo.installIfReady() } }
        Function("useMobileDataOnce") { onMain { Renovo.useMobileDataOnce() } }
        Function("setInstallAllowed") { allowed: Boolean -> InstallGate.open = allowed }
    }
}
```

The JavaScript side of the module is its `index.ts`. It exports the same names as the adapter in C1, so the components below work with both routes.

```ts
// Sketch: modules/renovo-update/index.ts
import {NativeModule, requireNativeModule} from 'expo';
import {Platform} from 'react-native';

export type UpdateEvent = {
  state: string;
  step?: string;
  version?: string;
  userInitiated?: boolean;
  bytes?: number;
  total?: number;
  reason?: string;
  canUseMobileData?: boolean;
};

type RenovoUpdateEvents = {onState: (event: UpdateEvent) => void};

declare class RenovoUpdateModule extends NativeModule<RenovoUpdateEvents> {
  checkNow(): void;
  startDownload(): void;
  installIfReady(): void;
  useMobileDataOnce(): void;
  setInstallAllowed(allowed: boolean): void;
}

// The module exists on Android only.
const native =
  Platform.OS === 'android' ? requireNativeModule<RenovoUpdateModule>('RenovoUpdate') : null;

export function subscribe(listener: (event: UpdateEvent) => void): () => void {
  if (native == null) {
    return () => {};
  }
  const subscription = native.addListener('onState', listener);
  return () => subscription.remove();
}

export const checkNow = () => native?.checkNow();
export const startDownload = () => native?.startDownload();
export const installIfReady = () => native?.installIfReady();
export const useMobileDataOnce = () => native?.useMobileDataOnce();
export const setInstallAllowed = (allowed: boolean) => native?.setInstallAllowed(allowed);
```

Rebuild the development build, as Expo's docs require after a native change: `npx expo prebuild --clean`, then `npx expo run:android`. Go on to [The screens](#the-screens). Import from `modules/renovo-update` where the sketch below imports `./renovoUpdate`.

### The screens

[Core without the UI](Core-without-the-UI) lists every state, what the user should see, and which action fits. This sketch handles the states a typical app needs. It keeps a forced update as a full screen and everything else as a banner. Use your own components in place of `View`, `Text`, and `Button`.

```tsx
// Sketch: src/UpdateGate.tsx
import React, {useEffect, useState, type ReactNode} from 'react';
import {Button, Text, View} from 'react-native';
import * as Renovo from './renovoUpdate';
import type {UpdateEvent} from './renovoUpdate';
import {install} from './installGuard'; // see "Let JavaScript decide when an install may start"

function percent(event: UpdateEvent): string {
  return event.total ? `, ${Math.floor(((event.bytes ?? 0) * 100) / event.total)}%` : '';
}

export function UpdateGate({children}: {children: ReactNode}) {
  const [event, setEvent] = useState<UpdateEvent>({state: 'idle'});
  useEffect(() => Renovo.subscribe(setEvent), []);

  // A forced update: nothing but the update screen until it is installed.
  if (event.state === 'required') {
    return <RequiredScreen event={event} />;
  }
  return (
    <View style={{flex: 1}}>
      <Banner event={event} />
      {children}
    </View>
  );
}

function Banner({event}: {event: UpdateEvent}) {
  switch (event.state) {
    case 'available':
      return <Row text={`Version ${event.version} is available.`} label="Download" onPress={Renovo.startDownload} />;
    case 'downloading':
      // A background download stays silent.
      return event.userInitiated ? <Row text={`Downloading version ${event.version}${percent(event)}.`} /> : null;
    case 'readyToInstall':
      return <Row text={`Version ${event.version} is ready to install.`} label="Install" onPress={() => install()} />;
    case 'permissionNeeded':
      return <Row text="Allow this app to install updates in the settings." label="Open settings" onPress={Renovo.installIfReady} />;
    case 'failed':
      // A background failure stays quiet. Renovo retries network failures by itself.
      if (!event.userInitiated) {
        return null;
      }
      return (
        <Row
          text={`The update failed: ${event.reason}.`}
          label={event.version ? 'Try again' : 'Check again'}
          onPress={event.version ? Renovo.startDownload : Renovo.checkNow}
        />
      );
    default:
      return null;
  }
}

function RequiredScreen({event}: {event: UpdateEvent}) {
  const text = `Version ${event.version} is required.`;
  switch (event.step) {
    case 'waitingForUser':
      return <Full text={text} label="Update now" onPress={() => install(Renovo.startDownload)} />;
    case 'downloading':
      return <Full text={`${text} Downloading${percent(event)}.`} />;
    case 'waitingForNetwork':
      return (
        <Full
          text={`${text} Waiting for an allowed network.`}
          label={event.canUseMobileData ? 'Use mobile data' : undefined}
          onPress={Renovo.useMobileDataOnce}
        />
      );
    case 'permissionNeeded':
      return <Full text={`${text} Allow this app to install updates in the settings.`} label="Open settings" onPress={Renovo.installIfReady} />;
    case 'installing':
      return <Full text={`${text} Installing...`} />;
    case 'failed':
      return <Full text={`${text} The update failed: ${event.reason}.`} label="Try again" onPress={Renovo.startDownload} />;
    default: // 'unsupported'
      return <Full text="This device cannot install the update. Ask whoever installed the app." />;
  }
}

function Row({text, label, onPress}: {text: string; label?: string; onPress?: () => void}) {
  return (
    <View style={{padding: 16}}>
      <Text>{text}</Text>
      {label && onPress ? <Button title={label} onPress={onPress} /> : null}
    </View>
  );
}

function Full(props: {text: string; label?: string; onPress?: () => void}) {
  return (
    <View style={{flex: 1, justifyContent: 'center'}}>
      <Row {...props} />
    </View>
  );
}
```

Use it once, around your app, for example `<UpdateGate><App /></UpdateGate>`. What your screens must do (the same list as in [Core without the UI](Core-without-the-UI)):

- **Block the app during a forced update.** `required` means the user cannot postpone this update. The component above shows only the update screen. See [Forced updates](Forced-updates).
- **Offer the install.** Downloads start by themselves, so most users first meet `readyToInstall`.
- **Keep background failures quiet.** A failure with `userInitiated` not set is not for a pop-up.
- **Show a download the user started.**

The hardware Back button is handled by React Native, not by this screen. If you want Back to do nothing during a forced update, use React Native's `BackHandler` for that screen.

Now [release a version](#release-a-version).

## Let JavaScript decide when an install may start

An install closes the app. If your JavaScript holds data that is not saved or sent yet, it must be able to say "not now". Renovo asks `canInstallNow` right before every install (README [Choose when an install may start](https://github.com/lightine-io/renovo#choose-when-an-install-may-start)). The answer lives in native code, so JavaScript sets a flag there:

1. JavaScript calls `setInstallAllowed(false)` when an install would lose work, and `setInstallAllowed(true)` when it is safe. Kotlin keeps the answer in `InstallGate`, and `canInstallNow = { InstallGate.open }` reads it. Renovo calls `canInstallNow` on the main thread, so the flag is `@Volatile`.
2. While the answer is `false`, `Renovo.installIfReady()` does not install. The update stays ready (`ReadyToInstall`, or `Required` waiting for the user). A forced update waits too.
3. When the answer becomes `true`, JavaScript calls `installIfReady()` again, but only if the user already agreed to install.

**With the update UI (paths A and B)** you need only step 1. The update UI shows "Ready to install" only while `canInstallNow` returns `true`. It asks when the dialog is about to show and every time the activity resumes. So the dialog appears at the next resume after the flag turned `true`. Do not call `installIfReady()` yourself: the user has not agreed yet.

In a bare app that uses the update UI, the flag needs a native module too. Add the Turbo module from [C1](#c1-bare-react-native-a-turbo-native-module) and keep only `setInstallAllowed` in the spec and the module. Set `canInstallNow = { InstallGate.open }` in `Renovo.init`. In Expo, the module from Path B already has the flag. Add the `Function("setInstallAllowed")` line from [C2](#c2-expo-an-expo-module) to its module class, and the `index.ts` export.

**With your own screens (path C)** you need all three steps. A sketch of the JavaScript side:

```ts
// Sketch: src/installGuard.ts
import {installIfReady, setInstallAllowed} from './renovoUpdate';

let safe = true;
let wanted: (() => void) | null = null; // what the user asked for while it was not safe

// Call it from your own code, for example setSafe(false) when a sync starts and setSafe(true) when it ends.
export function setSafe(value: boolean): void {
  safe = value;
  // Order matters: the flag reaches Kotlin first, then the install is asked for.
  setInstallAllowed(value);
  if (value && wanted) {
    const action = wanted;
    wanted = null;
    action();
  }
}

// The action of your "Install" and "Update now" buttons. Pass startDownload for "Update now",
// because it also starts the download when the file is not there yet.
export function install(action: () => void = installIfReady): void {
  if (safe) {
    action();
  } else {
    wanted = action; // show a note such as "The update installs when your data is sent."
  }
}
```

Keep that order. `setInstallAllowed` writes the flag at once, and `installIfReady` posts to the main thread afterwards. The sketch assumes that both calls arrive in the order JavaScript made them.

If you need no delay, skip all of this: leave `InstallGate.open` at `true` and call `installIfReady` from the button.

## Release a version

The README explains the two ways to give Renovo the version information, in [Where the version information comes from](https://github.com/lightine-io/renovo#where-the-version-information-comes-from). This section covers what is special for React Native.

Renovo installs **one complete APK**, signed with **the same key every time**, with a **higher `versionCode`** than the installed one. A version file has one `versionCode` and one `apkUrl`. So:

- Build an APK, not an app bundle (AAB). React Native's signing guide builds an AAB for the Play Store, and EAS Build produces an AAB by default. Renovo does not install bundles.
- Do not split the APK by architecture. The React Native template has no `splits` block, and its `reactNativeArchitectures` property lists all four architectures, so the default release build is one APK with all of them. Leave it that way.
- Never publish an APK signed with the debug key. Every computer has its own debug key, so a build from another computer, or from a build server, would be refused as an update. The templates sign release builds with the debug key until you change it.

### Bare React Native

**1. Set the version.** In `android/app/build.gradle`, `defaultConfig` has `versionCode` and `versionName`. Raise `versionCode` for every release. React Native does not read the version from `package.json`.

```groovy
// android/app/build.gradle
android {
    defaultConfig {
        versionCode 2
        versionName "1.1.0"
    }
}
```

**2. Create your own key and sign with it.** React Native's guide [Publishing to Google Play Store](https://reactnative.dev/docs/signed-apk-android) shows the steps: create a keystore with `keytool`, keep its passwords in `~/.gradle/gradle.properties` (never in the project), and add a `release` signing config. The template's `release` build type uses the debug signing config. Change that line to use your config:

```groovy
// android/app/build.gradle
android {
    signingConfigs {
        debug {
            // the template's own debug config stays
        }
        release {
            if (project.hasProperty('MYAPP_RELEASE_STORE_FILE')) {
                storeFile file(MYAPP_RELEASE_STORE_FILE)
                storePassword MYAPP_RELEASE_STORE_PASSWORD
                keyAlias MYAPP_RELEASE_KEY_ALIAS
                keyPassword MYAPP_RELEASE_KEY_PASSWORD
            }
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release // was: signingConfigs.debug
        }
    }
}
```

Keep the keystore and its passwords out of source control and back them up. If you lose the key, no installed app can update again. The key is also what Google's developer verification registers (README [Google developer verification](https://github.com/lightine-io/renovo#google-developer-verification)).

If a device already runs a build signed with the debug key, Android refuses an update signed with your release key. Uninstall that build once. Its data is lost.

**3. Build the APK.** Do not use `npx react-native build-android --mode=release`: React Native's guide says it runs `bundleRelease`, which builds an AAB. Run Gradle's `assembleRelease`:

```sh
cd android
./gradlew assembleRelease
```

The release build bundles your JavaScript into the APK. The file is `android/app/build/outputs/apk/release/app-release.apk`.

### Expo

**1. Set the version.** In `app.json`, `version` is the version name and `android.versionCode` is the version code. Expo's docs say to raise `android.versionCode` by one for every release.

```json
{
  "expo": {
    "version": "1.1.0",
    "android": {
      "package": "com.example.myapp",
      "versionCode": 2
    }
  }
}
```

**2. Ask EAS Build for an APK.** EAS Build produces an AAB by default, which cannot be installed on a device. Expo's docs say to set `android.buildType` to `apk` in a build profile. Set `appVersionSource` to `local`, so EAS builds with the `versionCode` from your app config and does not write to it:

```json
{
  "cli": {
    "appVersionSource": "local"
  },
  "build": {
    "release": {
      "android": {
        "buildType": "apk"
      }
    }
  }
}
```

```sh
eas build --platform android --profile release
```

With `appVersionSource` set to `remote`, EAS keeps the number on its servers and increments it with `autoIncrement`. That also works, but then the app config no longer holds the number, and you must copy the number of each build into the version file. The local source is easier to follow.

**3. Keep one key.** EAS signs the APK with the keystore associated with your app and keeps it. Do not reset or replace it. Download a backup with `eas credentials` (choose Android, then `credentials.json`, then download), and never commit it. Do not hand out APKs from other builds, such as a debug build from your computer: they carry another key.

### Write the version file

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

| Field | Bare React Native | Expo |
|---|---|---|
| `versionCode` | `versionCode` in `android/app/build.gradle` | `android.versionCode` in `app.json` |
| `versionName` | `versionName` in `android/app/build.gradle` | `version` in `app.json` |
| `apkUrl` | The HTTPS address where you upload the APK. | The same, for the APK you downloaded from the EAS build. |
| `sha256`, `size` | Computed from `app-release.apk`. The README shows the commands in [Compute the hash and the size](https://github.com/lightine-io/renovo#compute-the-hash-and-the-size). | Computed from the downloaded APK. |

For forced updates, release notes, and hosting, see the README [Fields](https://github.com/lightine-io/renovo#fields) table and [Hosting](https://github.com/lightine-io/renovo#hosting). Upload the APK first, then `version.json`. The address of `version.json` must be exactly the `versionUrl` in your code.

### Try it

Follow the README steps in [Path 2, Step 5. Try it](https://github.com/lightine-io/renovo#step-5-try-it-1), with these changes:

1. Build and install the first version (`versionCode` 1) as a **release** build signed with your own key. For example, bare React Native: `./gradlew assembleRelease`, then `adb install android/app/build/outputs/apk/release/app-release.apk`. Expo: install the APK from your EAS build.
2. Raise `versionCode` to 2 and set the new version name. Build the second APK with the same key.
3. Compute the hash and the size, write `version.json`, and upload the APK first.
4. Open the installed app.

Paths A and B show "Ready to install". Path C shows what your `UpdateGate` draws for `readyToInstall`.

Build the APKs you publish with Gradle or EAS, not with Android Studio's Run button. Run marks the APK as test-only, and Renovo cannot install such an APK (README [Known limits](https://github.com/lightine-io/renovo#known-limits)).

Nothing happens? Add `logger = RenovoLogger { message, error -> Log.d("Renovo", message, error) }` to the `Renovo.init` block and read Logcat (`adb logcat`). See also [Troubleshooting](Troubleshooting).

## Limits to know

- **Raising Kotlin touches the whole app.** Build and test all native libraries after the change. This is the most likely place for trouble.
- **JavaScript reloads do not restart Renovo.** It starts with the process. After you change Kotlin code, build the app again.
- **Expo Go cannot run Renovo.** Use a development build.
- **Regenerated projects.** In Expo, a module under `modules/` survives `npx expo prebuild --clean`. Edits in the generated `android` folder do not.
- **Other platforms.** Renovo does nothing on iOS or web. The JavaScript adapters above return "no update" there.
- **Permissions.** Renovo adds the permissions in the README [What Renovo adds to your manifest](https://github.com/lightine-io/renovo#what-renovo-adds-to-your-manifest). Check the merged manifest of your app after you add it.

More in the wiki: [Other stacks](Other-stacks), [Core without the UI](Core-without-the-UI), [The update UI](The-update-UI), [Forced updates](Forced-updates), [Signing and verification](Signing-and-verification).

## Documentation this page follows

- React Native: [Native Modules in current React Native](https://reactnative.dev/docs/turbo-native-modules-introduction), [Emit custom events](https://reactnative.dev/docs/the-new-architecture/native-modules-custom-events), [Publishing to Google Play Store](https://reactnative.dev/docs/signed-apk-android), and the [React Native 0.82 release notes](https://reactnative.dev/blog/2025/10/08/react-native-0.82).
- Expo: [Continuous Native Generation](https://docs.expo.dev/workflow/continuous-native-generation/), [Android lifecycle listeners](https://docs.expo.dev/modules/android-lifecycle-listeners/), [Module API](https://docs.expo.dev/modules/module-api/), [Get started with a local module](https://docs.expo.dev/modules/get-started/), [expo-build-properties](https://docs.expo.dev/versions/latest/sdk/build-properties/), [Development builds](https://docs.expo.dev/develop/development-builds/introduction/), [Build an APK](https://docs.expo.dev/build-reference/apk/), [App versions](https://docs.expo.dev/build-reference/app-versions/).
- Android and Kotlin: [AGP 9.0.0 release notes](https://developer.android.com/build/releases/agp-9-0-0-release-notes), [Kotlin Gradle plugin compatibility](https://kotlinlang.org/docs/gradle-configure-project.html).
