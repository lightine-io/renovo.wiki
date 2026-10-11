# Your own screens with Jetpack Compose

This guide is for developers of a Compose app who want to draw their own update screens; at the end you have a working update screen that handles every update state, including forced updates.

## What you will build

- **A banner** at the bottom of the screen for optional updates: "Version 1.8.0 is ready to install" with an "Install" button, the install permission, a download the user started, and a failure the user should see.
- **A blocking screen** for a forced update (an update the user cannot postpone). It replaces the app's content until the update is installed.
- **A "Check for updates" button** for your settings screen.

Renovo does the checking, downloading, verifying, and installing. Your code only reads `Renovo.state` and calls Renovo's actions. Every code block below is an example: copy it, then change texts and design to match your app.

## Why your own screens

The update UI in `renovo-ui` does all of this with ready-made dialogs; see README [Path 1](https://github.com/lightine-io/renovo#path-1-ready-made-screens-in-a-compose-app). Build your own when the screens must follow your design system, or the update offer belongs somewhere else than a dialog. [Core without the UI](Core-without-the-UI) lists every state.

## Step 1: Add the dependencies

**Example.** In the app module's `build.gradle.kts`. Replace the version numbers with the latest stable ones.

```kotlin
dependencies {
    implementation("io.lightine.renovo:renovo-core:1.0.0")
    // collectAsStateWithLifecycle and LifecycleResumeEffect
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.11.0")
}
```

A Compose app already has Material 3 and `androidx.activity:activity-compose`, which the code below also uses.

## Step 2: Start Renovo in your `Application`

**Example.** Replace `https://example.com/app/version.json` with the address of your version file.

```kotlin
// Example: App.kt
import android.app.Application
import io.lightine.renovo.Renovo

class App : Application() {
    override fun onCreate() {
        super.onCreate()
        Renovo.init(this) {
            versionUrl = "https://example.com/app/version.json"
        }
    }
}
```

Register the class in `AndroidManifest.xml` with `<application android:name=".App" ...>`. The version file is the JSON document that describes the latest version; [Hosting the version file](Hosting-the-version-file) shows how to publish it.

## Step 3: Write the texts

**Example.** Replace the texts with yours. In a real app, read them from `strings.xml` so they can be translated.

```kotlin
// Example: UpdateTexts.kt
import io.lightine.renovo.DownloadProgress
import io.lightine.renovo.FailureReason

// No else branch: the compiler tells you when a future Renovo version adds a reason.
fun messageFor(reason: FailureReason): String = when (reason) {
    FailureReason.Network -> "No connection. Try again when you are online."
    FailureReason.Parse -> "The update information could not be read. Try again later."
    FailureReason.HashMismatch -> "The downloaded file did not pass the safety check. Nothing was changed."
    FailureReason.SignatureMismatch -> "The downloaded file is from a different publisher. Nothing was changed."
    FailureReason.NotNewer -> "The downloaded version is not newer than this one."
    FailureReason.Storage -> "Not enough free space. Free some space and try again."
    FailureReason.InstallRejected -> "Android rejected the install."
    FailureReason.Cancelled -> "The install was cancelled."
}

// The progress in percent, or null while the size is unknown.
fun percentOf(progress: DownloadProgress): Int? =
    progress.totalBytes?.takeIf { it > 0 }?.let { total -> (progress.bytesDownloaded * 100 / total).toInt() }

fun downloadText(progress: DownloadProgress): String =
    percentOf(progress)?.let { "Downloading the update: $it%" } ?: "Downloading the update..."
```

## Step 4: Decide what each state shows

These are plain functions without Compose, so a unit test can call them. Each returns one line of text and at most one button.

```kotlin
// Example: UpdateMessages.kt
import io.lightine.renovo.Renovo
import io.lightine.renovo.UpdateState
import io.lightine.renovo.UpdateStep

class UpdateMessage(val text: String, val button: String? = null, val onClick: () -> Unit = {})

// What an optional update shows in the banner. null means: show nothing.
fun bannerFor(state: UpdateState, canInstallNow: Boolean): UpdateMessage? = when (state) {
    is UpdateState.Available ->
        UpdateMessage("Version ${state.info.versionName} is available.", "Update") { Renovo.startDownload() }
    // A background download stays silent. Only a download the user started shows progress.
    is UpdateState.Downloading -> if (state.userInitiated) UpdateMessage(downloadText(state.progress)) else null
    // Offered only while the host app allows an install, because the install closes the app.
    is UpdateState.ReadyToInstall ->
        UpdateMessage("Version ${state.info.versionName} is ready to install.", "Install") { Renovo.installIfReady() }
            .takeIf { canInstallNow }
    is UpdateState.PermissionNeeded ->
        UpdateMessage("Allow this app to install updates.", "Open settings") { Renovo.installIfReady() }
    // A failed background check stays silent. Renovo tries again by itself.
    is UpdateState.Failed -> UpdateMessage(messageFor(state.reason), "Try again") {
        if (state.info == null) Renovo.checkNow() else Renovo.startDownload()
    }.takeIf { state.userInitiated }
    UpdateState.Idle, UpdateState.Checking, UpdateState.UpToDate, UpdateState.Unsupported,
    is UpdateState.WaitingForNetwork, is UpdateState.Installing, is UpdateState.Required -> null
}

// What the blocking screen of a forced update shows, for each step.
fun forcedMessageFor(state: UpdateState.Required): UpdateMessage = when (val step = state.step) {
    UpdateStep.WaitingForUser ->
        UpdateMessage("Version ${state.info.versionName} is needed to keep using the app.", "Update now") { Renovo.startDownload() }
    is UpdateStep.Downloading -> UpdateMessage(downloadText(step.progress))
    is UpdateStep.WaitingForNetwork -> if (step.canUseMobileData) {
        UpdateMessage("Waiting for an allowed network.", "Download with mobile data") { Renovo.useMobileDataOnce() }
    } else {
        UpdateMessage("Waiting for a network. The update starts when the device is online.")
    }
    UpdateStep.PermissionNeeded ->
        UpdateMessage("Allow this app to install updates, then come back.", "Open settings") { Renovo.installIfReady() }
    UpdateStep.Installing -> UpdateMessage("Installing the update...")
    is UpdateStep.Failed -> UpdateMessage(messageFor(step.reason), "Try again") { Renovo.startDownload() }
    UpdateStep.Unsupported ->
        UpdateMessage("This device does not allow the app to update itself. Ask whoever installed the app for the new version.")
}
```

## Step 5: Draw the banner and the blocking screen

```kotlin
// Example: UpdateScreens.kt
import androidx.activity.compose.BackHandler
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.semantics.heading
import androidx.compose.ui.semantics.semantics
import androidx.compose.ui.unit.dp
import io.lightine.renovo.UpdateState
import io.lightine.renovo.UpdateStep

@Composable
fun UpdateBanner(message: UpdateMessage, modifier: Modifier = Modifier) {
    Card(modifier.fillMaxWidth().padding(8.dp)) {
        Row(Modifier.padding(16.dp), verticalAlignment = Alignment.CenterVertically) {
            Text(message.text, Modifier.weight(1f))
            message.button?.let { label -> TextButton(onClick = message.onClick) { Text(label) } }
        }
    }
}

@Composable
fun ForcedUpdateScreen(state: UpdateState.Required) {
    BackHandler {} // Back does nothing while the app is blocked.
    val message = forcedMessageFor(state)
    val step = state.step
    Surface(Modifier.fillMaxSize()) {
        // Scrolls, so the button stays reachable with a large font size.
        Column(
            Modifier.safeDrawingPadding().verticalScroll(rememberScrollState()).padding(24.dp),
            verticalArrangement = Arrangement.spacedBy(16.dp),
        ) {
            Text("Update required", Modifier.semantics { heading() }, style = MaterialTheme.typography.headlineMedium)
            Text(message.text)
            if (step is UpdateStep.Downloading || step == UpdateStep.Installing) {
                val percent = (step as? UpdateStep.Downloading)?.let { percentOf(it.progress) }
                if (percent == null) {
                    LinearProgressIndicator(Modifier.fillMaxWidth())
                } else {
                    LinearProgressIndicator(progress = { percent / 100f }, modifier = Modifier.fillMaxWidth())
                }
            }
            message.button?.let { label -> Button(onClick = message.onClick) { Text(label) } }
        }
    }
}
```

## Step 6: Put the gate around your content

`UpdateGate` reads the state and decides between the blocking screen and your content with the banner on top.

```kotlin
// Example: UpdateGate.kt
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.safeDrawingPadding
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.lifecycle.compose.LifecycleResumeEffect
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import io.lightine.renovo.Renovo
import io.lightine.renovo.UpdateState

@Composable
fun UpdateGate(content: @Composable () -> Unit) {
    val state by Renovo.state.collectAsStateWithLifecycle()
    // Asked again at every resume and every new state, so "Install" appears once the host app allows it.
    var canInstallNow by remember { mutableStateOf(false) }
    LifecycleResumeEffect(state) {
        canInstallNow = Renovo.config.canInstallNow()
        onPauseOrDispose {}
    }
    UpdateGateContent(state, canInstallNow, content)
}

// Takes the state as a parameter, so a @Preview or a UI test can show any state.
@Composable
fun UpdateGateContent(state: UpdateState, canInstallNow: Boolean, content: @Composable () -> Unit) {
    if (state is UpdateState.Required) {
        // Replaces the content, so nothing behind it can be touched or reached by a screen reader.
        ForcedUpdateScreen(state)
    } else {
        Box(Modifier.fillMaxSize()) {
            content()
            bannerFor(state, canInstallNow)?.let { message ->
                UpdateBanner(message, Modifier.align(Alignment.BottomCenter).safeDrawingPadding())
            }
        }
    }
}
```

Use it in your activity. **Example.** Replace `AppTheme` and `AppContent` with your theme and your screen.

```kotlin
// In MainActivity.onCreate
setContent { AppTheme { UpdateGate { AppContent() } } }
```

Replacing the content drops its Compose state during a forced update. That is usually fine, because the user cannot use the app until the update is installed. Put `UpdateGate` in every activity a user can stay in for long.

## Step 7: Add a "Check for updates" button

```kotlin
// Example: a button for your settings screen.
@Composable
fun CheckForUpdatesButton() {
    val state by Renovo.state.collectAsStateWithLifecycle()
    // Survives rotation. The result shows only after the user tapped.
    var asked by rememberSaveable { mutableStateOf(false) }
    Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
        Button(onClick = {
            asked = true
            Renovo.checkNow()
        }) { Text("Check for updates") }
        if (asked && state == UpdateState.Checking) CircularProgressIndicator()
        if (asked && state == UpdateState.UpToDate) Text("You have the latest version.")
    }
}
```

It uses the imports of steps 5 and 6, plus `rememberSaveable` from `androidx.compose.runtime.saveable`. A newer version or a failed check shows in the banner of `UpdateGate`.

## What the user sees

With the default settings, an optional update goes like this:

1. **The download runs in the background.** Nothing shows.
2. **The banner says "Version 1.8.0 is ready to install."** The user taps "Install".
3. **The first time only**, Renovo opens the Android setting that allows installs from the app. If the user comes back without the switch on, the banner says "Allow this app to install updates." with "Open settings".
4. **Android shows its confirmation**, or installs without one where it allows that. Android closes the app, and the new version starts without the banner.
5. **If the user cancels** Android's confirmation, the banner says "The install was cancelled." "Try again" installs the same file without a new download.

A forced update goes like this:

1. **The blocking screen replaces the app**: "Update required" and "Downloading the update: 42%". Back does nothing.
2. **When the file is ready**, the screen says the new version is needed and shows "Update now".
3. **Then the same permission step, confirmation, and restart** as above, all on the blocking screen.

## Variant: with a ViewModel

The code above needs no ViewModel, because `Renovo.state` already lives as long as the process. A ViewModel adds value when your app tests its screens with fake data: this one takes the state flow and the `canInstallNow` check as parameters, so a test can pass its own. Everything else from steps 3 to 6 stays. Add `androidx.lifecycle:lifecycle-viewmodel-compose` for `viewModel()`.

```kotlin
// Example: UpdateViewModel.kt
class UpdateViewModel(
    val state: StateFlow<UpdateState> = Renovo.state,
    private val askCanInstallNow: () -> Boolean = { Renovo.config.canInstallNow() },
) : ViewModel() {
    private val canInstall = MutableStateFlow(false)
    val canInstallNow: StateFlow<Boolean> = canInstall

    // Called at every resume and every new state, because the answer can change at any time.
    fun refreshCanInstallNow() {
        canInstall.value = askCanInstallNow()
    }
}

// Replaces UpdateGate from step 6.
@Composable
fun UpdateGate(viewModel: UpdateViewModel = viewModel(), content: @Composable () -> Unit) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    val canInstallNow by viewModel.canInstallNow.collectAsStateWithLifecycle()
    LifecycleResumeEffect(state) {
        viewModel.refreshCanInstallNow()
        onPauseOrDispose {}
    }
    UpdateGateContent(state, canInstallNow, content)
}
```

`StateFlow` and `MutableStateFlow` come from `kotlinx.coroutines.flow`, `ViewModel` from `androidx.lifecycle`, and `viewModel()` from `androidx.lifecycle.viewmodel.compose`. In a test, pass a `MutableStateFlow<UpdateState>` and `{ true }`, then set the flow's value to any state.

## Going further

- **A "Later" button.** Keep the dismissed `state.info.versionCode` in a `rememberSaveable` and hide the banner for that version. A newer version then shows again.
- **Release notes and size.** `state.info.releaseNotes?.forLanguage(Locale.getDefault().language)` returns the notes for the device language, as typed in the version file. `state.info.size` is the APK size in bytes, or `null`.
- **The "Update ready" notification.** On Android 13 and later, call `Renovo.requestNotificationPermission(activity)` at a good moment. Renovo never asks on its own.
- **When the install may start.** Set `canInstallNow` in `Renovo.init` while an install would lose work. See [Forced updates](Forced-updates) for how a forced update waits for it. When something does not work, see [Troubleshooting](Troubleshooting).
