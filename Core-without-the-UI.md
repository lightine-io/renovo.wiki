# Core without the UI

With only `renovo-core`, the host app (your app, the one that uses Renovo) draws every screen itself. Renovo still checks, downloads, verifies, and installs. Your screens read `Renovo.state` and call Renovo's actions. This page lists every state with what to show and which action fits, then gives two complete screens: one in Compose and one in Views. The README covers the [setup](https://github.com/lightine-io/renovo#c-your-own-screens-core-only).

`Renovo.state` is a `StateFlow<UpdateState>`: it always holds one value and tells you when it changes. It belongs to the whole process, so it survives rotation and you need no ViewModel for it.

## Every `UpdateState`

| State | When you get there | What the user should see | Action |
|---|---|---|---|
| `Idle` | No check has succeeded since the process started, and no version information was saved from an earlier run. A background check that fails returns here too. It also stays `Idle` if Renovo could not read the installed version. | Nothing. | None. Renovo checks by itself when the process starts. |
| `Checking` | A check runs and no update is known. | A spinner, only if the user tapped your "check for updates" button. | None. |
| `UpToDate` | The version file names a version that is not newer than the installed one. Also right after an install succeeded. | "You have the latest version", only if the user asked. | `Renovo.checkNow()` for a manual check. |
| `Available` | A newer optional version is known and not downloading. This happens with `autoDownload = false`, or after the user cancelled the download from its notification. | The version, size, and release notes, with an "Update" button. | `Renovo.startDownload()` |
| `Downloading` | The APK is downloading. `userInitiated` is `true` when the user started it. | Progress, only when `userInitiated` is `true`. A background download stays silent. | None. Calling `Renovo.startDownload()` during a background download makes it the user's: it then runs with a progress notification. |
| `WaitingForNetwork` | The download waits for a network that `optionalDownloadNetwork` allows, for example Wi-Fi. | At most a quiet note. | None. |
| `ReadyToInstall` | The file is downloaded and verified. | "Ready to install" with an "Install" button, but only while your `canInstallNow` returns `true`. | `Renovo.installIfReady()` |
| `PermissionNeeded` | An install was asked for, and the user has not allowed installs from the host app yet. | Why the permission is needed, and an "Open settings" button. | `Renovo.installIfReady()` opens the setting. The install continues when the user comes back with the switch on. |
| `Installing` | The file is with Android's installer. | Nothing of your own. Android shows its confirmation, or installs silently. | None. |
| `Failed` | A check, download, verification, or install failed. | The reason, only when `userInitiated` is `true`. | `Renovo.checkNow()` when `info` is `null` (a check failed), else `Renovo.startDownload()`. |
| `Unsupported` | This device does not allow the host app to install updates, and no forced update is known. | Hide your update entry points. | None. Renovo tries again only after a different version of the host app is installed. |
| `Required` | A forced update exists: one the user cannot postpone. | A screen that blocks the app. What it shows depends on `step`. | Depends on `step`, see below. |

## Every `UpdateStep` of a forced update

`UpdateState.Required` stays set for the whole forced update. Its `step` says what is happening.

| Step | When you get there | What the user should see | Action |
|---|---|---|---|
| `WaitingForUser` | The update is not downloading yet (`autoDownload = false`), or the file is downloaded and verified and waits for a tap. Also after `canInstallNow` returned `false`. | Version, release notes, "Update now". | `Renovo.startDownload()` starts the download, or the install when the file is ready. |
| `Downloading` | The APK is downloading. | Progress from `step.progress`. | None. |
| `WaitingForNetwork` | The download waits for a network that `forcedDownloadNetwork` allows. | A note. When `step.canUseMobileData` is `true`, a "Download with mobile data" button. | `Renovo.useMobileDataOnce()` |
| `PermissionNeeded` | The user must allow installs from the host app. | The steps and "Open settings". No "Cancel". | `Renovo.installIfReady()` |
| `Installing` | The file is with Android's installer. | An indeterminate progress bar. | None. |
| `Failed` | The last attempt failed. | `step.reason` and "Try again". | `Renovo.startDownload()` |
| `Unsupported` | The device cannot install updates. | A text that says to ask whoever installed the app. No button. | None. |

More on forced updates: [Forced updates](Forced-updates).

## Every `FailureReason`

| Reason | Usual cause | Message the update UI shows |
|---|---|---|
| `Network` | No connection. The server answered an error status such as `404`. A redirect left HTTPS. A `VersionSource` threw something other than `IllegalArgumentException`. A download still failed after five retries. | "no connection" |
| `Parse` | The version file is not valid JSON, misses a required field, has a value of the wrong type or a value that is not allowed (such as a `sha256` that is not 64 hexadecimal characters), has an `apkUrl` that is not HTTPS, is larger than 1 MiB, or is not UTF-8. A `VersionSource` threw `IllegalArgumentException`. | "the version information could not be read" |
| `HashMismatch` | The SHA-256 hash differs from `sha256`. The APK's version code differs from the announced one. The file is not a valid APK, for example an HTML error page. The APK is signed with JAR signing (v1) only. Android's own package parser cannot read the file. | "file check failed" |
| `SignatureMismatch` | The APK has another package name, or another signing certificate, than the installed app. | "file is from a different publisher" |
| `NotNewer` | The APK's version code is not higher than the installed one. | "the downloaded version is not newer" |
| `Storage` | Not enough free space, or the file could not be written or read. | "not enough free space" |
| `InstallRejected` | Android's installer refused the APK, for example after a failed developer verification or for an incompatible APK. | "the system rejected the install" |
| `Cancelled` | The user cancelled Android's install confirmation. | "the install was cancelled" |

`HashMismatch`, `SignatureMismatch`, and `NotNewer` are publisher problems: the user cannot fix them. Renovo deletes the file and remembers it as rejected, so it is not downloaded again at every check. A user who taps "Try again" (`Renovo.startDownload()`) clears that memory and downloads once more. A new version file with another `versionCode` or `sha256` is a new file and downloads normally. [Troubleshooting](Troubleshooting) has the fixes.

A download the user cancels from its notification is not a failure. The state goes back to `Available` (or `Required` with `WaitingForUser`), and the download does not start again by itself.

A helper for your own messages. The `when` has no `else`, so the compiler tells you when a future version adds a reason:

```kotlin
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
```

## Your own update screen in Compose

The forced update replaces the app's content, so nothing behind it can be touched or reached by a screen reader. Optional updates show a small banner above the content.

```kotlin
import androidx.activity.compose.BackHandler
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import io.lightine.renovo.*

@Composable
fun UpdateGate(content: @Composable () -> Unit) {
    val state by Renovo.state.collectAsStateWithLifecycle()
    val current = state
    if (current is UpdateState.Required) {
        ForcedUpdate(current)
    } else {
        Column {
            bannerFor(current)?.let { Banner(it) }
            content()
        }
    }
}

private class BannerModel(val text: String, val button: String? = null, val onClick: () -> Unit = {})

private fun bannerFor(state: UpdateState): BannerModel? = when (state) {
    is UpdateState.Available -> BannerModel("Version ${state.info.versionName} is available.", "Update") { Renovo.startDownload() }
    is UpdateState.Downloading -> BannerModel("Downloading the update...").takeIf { state.userInitiated }
    is UpdateState.ReadyToInstall -> BannerModel("Version ${state.info.versionName} is ready to install.", "Install") {
        Renovo.installIfReady()
    }.takeIf { Renovo.config.canInstallNow() }
    is UpdateState.PermissionNeeded -> BannerModel("Allow this app to install updates.", "Open settings") { Renovo.installIfReady() }
    is UpdateState.Failed -> BannerModel(messageFor(state.reason), "Try again") {
        if (state.info == null) Renovo.checkNow() else Renovo.startDownload()
    }.takeIf { state.userInitiated }
    UpdateState.Idle, UpdateState.Checking, UpdateState.UpToDate, UpdateState.Unsupported,
    is UpdateState.WaitingForNetwork, is UpdateState.Installing, is UpdateState.Required -> null
}

@Composable
private fun Banner(model: BannerModel) {
    Card(Modifier.fillMaxWidth().padding(8.dp)) {
        Row(Modifier.padding(16.dp), horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Text(model.text, Modifier.weight(1f))
            model.button?.let { TextButton(onClick = model.onClick) { Text(it) } }
        }
    }
}

@Composable
private fun ForcedUpdate(state: UpdateState.Required) {
    BackHandler {} // Back does nothing while the app is blocked.
    Surface(Modifier.fillMaxSize()) {
        Column(Modifier.padding(24.dp), verticalArrangement = Arrangement.spacedBy(16.dp)) {
            Text("Update required", style = MaterialTheme.typography.headlineMedium)
            Text("Version ${state.info.versionName} is needed to keep using the app.")
            when (val step = state.step) {
                UpdateStep.WaitingForUser -> Button(onClick = { Renovo.startDownload() }) { Text("Update now") }
                is UpdateStep.Downloading -> {
                    val total = step.progress.totalBytes
                    if (total == null) {
                        LinearProgressIndicator(Modifier.fillMaxWidth())
                    } else {
                        LinearProgressIndicator(progress = { step.progress.bytesDownloaded.toFloat() / total }, modifier = Modifier.fillMaxWidth())
                    }
                }
                is UpdateStep.WaitingForNetwork -> {
                    Text("Waiting for a network. The update starts when the device is online.")
                    if (step.canUseMobileData) OutlinedButton(onClick = { Renovo.useMobileDataOnce() }) { Text("Download with mobile data") }
                }
                UpdateStep.PermissionNeeded -> Button(onClick = { Renovo.installIfReady() }) { Text("Open settings") }
                UpdateStep.Installing -> LinearProgressIndicator(Modifier.fillMaxWidth())
                is UpdateStep.Failed -> {
                    Text(messageFor(step.reason))
                    Button(onClick = { Renovo.startDownload() }) { Text("Try again") }
                }
                UpdateStep.Unsupported -> Text("This device does not allow the app to update itself. Ask whoever installed the app for the new version.")
            }
        }
    }
}
```

Use it around your content: `setContent { AppTheme { UpdateGate { AppContent() } } }`. Replacing the content drops its Compose state during a forced update. That is usually fine, because the user cannot use the app until the update is installed.

## Your own update screen in Views

The layout has the app's content in `R.id.content`, a banner (`R.id.banner` with `banner_text` and `banner_button`), and a full-screen, clickable overlay (`R.id.blocker` with `blocker_text`, `blocker_progress`, and `blocker_button`) that starts as `gone`.

```kotlin
import android.os.Bundle
import android.view.View
import android.widget.Button
import android.widget.ProgressBar
import android.widget.TextView
import androidx.activity.OnBackPressedCallback
import androidx.appcompat.app.AppCompatActivity
import androidx.core.view.isVisible
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.lifecycleScope
import androidx.lifecycle.repeatOnLifecycle
import io.lightine.renovo.*
import kotlinx.coroutines.launch

class MainActivity : AppCompatActivity() {
    // Enabled only while a forced update blocks the app, so Back cannot leave the blocking screen.
    private val blockBack = object : OnBackPressedCallback(false) {
        override fun handleOnBackPressed() = Unit
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        onBackPressedDispatcher.addCallback(this, blockBack)
        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) { Renovo.state.collect { render(it) } }
        }
    }

    private fun render(state: UpdateState) {
        val required = state as? UpdateState.Required
        blockBack.isEnabled = required != null
        findViewById<View>(R.id.blocker).isVisible = required != null
        // Keeps a screen reader out of the app's content while it is blocked.
        findViewById<View>(R.id.content).importantForAccessibility =
            if (required != null) View.IMPORTANT_FOR_ACCESSIBILITY_NO_HIDE_DESCENDANTS else View.IMPORTANT_FOR_ACCESSIBILITY_AUTO
        if (required != null) renderForced(required) else renderBanner(state)
    }

    private fun renderForced(state: UpdateState.Required) {
        val step = state.step
        val progress = findViewById<ProgressBar>(R.id.blocker_progress)
        val total = (step as? UpdateStep.Downloading)?.progress?.totalBytes
        progress.isVisible = step is UpdateStep.Downloading || step == UpdateStep.Installing
        progress.isIndeterminate = total == null
        if (step is UpdateStep.Downloading && total != null) progress.progress = (step.progress.bytesDownloaded * 100 / total).toInt()
        val (text, label, action) = when (step) {
            UpdateStep.WaitingForUser -> Triple("Version ${state.info.versionName} is needed.", "Update now") { Renovo.startDownload() }
            is UpdateStep.WaitingForNetwork -> Triple("Waiting for a network.", if (step.canUseMobileData) "Download with mobile data" else null) { Renovo.useMobileDataOnce() }
            UpdateStep.PermissionNeeded -> Triple("Allow this app to install updates.", "Open settings") { Renovo.installIfReady() }
            is UpdateStep.Failed -> Triple(messageFor(step.reason), "Try again") { Renovo.startDownload() }
            UpdateStep.Unsupported -> Triple("This device does not allow the app to update itself.", null) {}
            is UpdateStep.Downloading, UpdateStep.Installing -> Triple("Updating...", null) {}
        }
        findViewById<TextView>(R.id.blocker_text).text = text
        findViewById<Button>(R.id.blocker_button).apply {
            isVisible = label != null
            this.text = label
            setOnClickListener { action() }
        }
    }

    private fun renderBanner(state: UpdateState) {
        val (text, label, action) = when {
            state is UpdateState.Available -> Triple("Version ${state.info.versionName} is available.", "Update") { Renovo.startDownload() }
            state is UpdateState.ReadyToInstall && Renovo.config.canInstallNow() -> Triple("Ready to install.", "Install") { Renovo.installIfReady() }
            state is UpdateState.PermissionNeeded -> Triple("Allow this app to install updates.", "Open settings") { Renovo.installIfReady() }
            state is UpdateState.Failed && state.userInitiated -> Triple(messageFor(state.reason), "Try again") {
                if (state.info == null) Renovo.checkNow() else Renovo.startDownload()
            }
            else -> Triple(null, null) {}
        }
        findViewById<View>(R.id.banner).isVisible = text != null
        findViewById<TextView>(R.id.banner_text).text = text
        findViewById<Button>(R.id.banner_button).apply {
            this.text = label
            setOnClickListener { action() }
        }
    }
}
```

Give the overlay `android:clickable="true"`, so touches do not reach the views below it. Without coroutines, use `Renovo.addListener` and `Renovo.removeListener` instead of the `collect` call.

## Process death and restarts

Android can end the host app's process at any time. Renovo saves what it needs on the device and rebuilds the state at the next start:

- **Right after `Renovo.init`, the state is `Idle`** for a moment, while the saved state loads in the background. Do not read that first `Idle` as "no update".
- **A forced update blocks again at once**, before any network request, because the last version information is saved. This also works offline.
- **A download resumes in the background** from its partial file. It comes back as `Downloading` with `userInitiated = false`, because who started it is not saved.
- **A verified file is kept.** `ReadyToInstall`, `PermissionNeeded`, and an unfinished `Installing` all come back as `ReadyToInstall` (or `Required` with `WaitingForUser`). A file that was downloaded but not yet verified is verified again.
- **After a finished install**, Android closes the host app. At the next start, Renovo sees the new installed version, deletes the downloaded file, and removes the "Update ready" notification. The saved version information is now not newer than the installed version, so the state becomes `UpToDate` at once.
- **A rejected file** comes back as `Failed` with `userInitiated = false`. A download the user cancelled from its notification comes back as `Available` (or `Required` with `WaitingForUser`). A failed check, download, or install the user started is not shown again after a restart.
- **`Unsupported`** stays until a different version of the host app is installed.
