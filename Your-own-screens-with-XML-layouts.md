# Your own screens with XML layouts

This guide is for developers of an app built with XML layouts and an `AppCompatActivity` who want to draw their own update screens; at the end you have a working update screen that handles every update state, including forced updates, without any Compose code.

## What you will build

- **A bar at the bottom** of the activity for optional updates, with one button: "Install", "Open settings", or "Try again".
- **A blocking screen** for a forced update (an update the user cannot postpone). It covers the activity until the update is installed, and Back does nothing.
- **A "Check for updates" button** with a one-line result.

Renovo does the checking, downloading, verifying, and installing. Your activity only collects `Renovo.state` and wires buttons to Renovo's actions. Every code block below is an example: copy it, then change texts and design to match your app.

## Why your own screens

The update UI in `renovo-ui` does all of this with ready-made dialogs, also in an XML app; see README [Path 2](https://github.com/lightine-io/renovo#path-2-ready-made-screens-in-an-xml-app). That module is built with Compose and brings Compose with it. Build your own screens when your app must stay free of Compose, or the screens must follow your own design. [Core without the UI](Core-without-the-UI) lists every state.

## Step 1: Add the dependencies

**Example.** In the app module's `build.gradle.kts`. Replace the version numbers with the latest stable ones.

```kotlin
dependencies {
    implementation("io.lightine.renovo:renovo-core:1.0.0")
    // lifecycleScope and repeatOnLifecycle
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.11.0")
}
```

Your app already has AppCompat, which brings `androidx.core` and `androidx.activity` with it.

## Step 2: Start Renovo in your `Application`

**Example.** Replace `https://example.com/app/version.json` with the address of your version file.

```kotlin
// Example: App.kt
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        Renovo.init(this) { versionUrl = "https://example.com/app/version.json" }
    }
}
```

The imports are `android.app.Application` and `io.lightine.renovo.Renovo`. Register the class in `AndroidManifest.xml` with `<application android:name=".App" ...>`. The version file is the JSON document that describes the latest version; [Hosting the version file](Hosting-the-version-file) shows how to publish it.

## Step 3: Decide what each state shows

Plain Kotlin, so a unit test can call it. Each function returns one line of text and at most one button. **Example.** Replace the texts with yours; in a real app, read them from `strings.xml`.

```kotlin
// Example: UpdateMessages.kt
import io.lightine.renovo.*

class UpdateMessage(val text: String, val button: String? = null, val onClick: () -> Unit = {})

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

// What an optional update shows in the bar. null means: show nothing.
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

## Step 4: Write the layout

Three layers in one `FrameLayout`: your content, the bar at the bottom, and the blocking screen on top. **Example.** Replace the `content` layout with your own screen, and add the two strings to `res/values/strings.xml`: `update_check` ("Check for updates") and `update_required` ("Update required").

```xml
<!-- Example: res/layout/activity_main.xml -->
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true">

    <!-- Your own screen. -->
    <LinearLayout
        android:id="@+id/content"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical"
        android:padding="16dp">

        <Button
            android:id="@+id/check_button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/update_check" />

        <TextView
            android:id="@+id/check_result"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content" />
    </LinearLayout>

    <!-- Optional updates. Hidden until there is something to say. -->
    <LinearLayout
        android:id="@+id/banner"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_gravity="bottom"
        android:background="?android:attr/colorBackground"
        android:elevation="8dp"
        android:gravity="center_vertical"
        android:padding="16dp"
        android:visibility="gone">

        <TextView
            android:id="@+id/banner_text"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1" />

        <Button
            android:id="@+id/banner_button"
            style="?android:attr/borderlessButtonStyle"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content" />
    </LinearLayout>

    <!-- Forced updates. clickable and focusable keep touches and focus away from the views below. -->
    <ScrollView
        android:id="@+id/blocker"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="?android:attr/colorBackground"
        android:clickable="true"
        android:focusable="true"
        android:visibility="gone">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical"
            android:padding="24dp">

            <TextView
                android:id="@+id/blocker_title"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="@string/update_required"
                android:textAppearance="?android:attr/textAppearanceLarge" />

            <TextView
                android:id="@+id/blocker_text"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="16dp" />

            <ProgressBar
                android:id="@+id/blocker_progress"
                style="?android:attr/progressBarStyleHorizontal"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="16dp"
                android:max="100" />

            <Button
                android:id="@+id/blocker_button"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginTop="16dp" />
        </LinearLayout>
    </ScrollView>
</FrameLayout>
```

`android:fitsSystemWindows` keeps all three layers clear of the status bar and the navigation bar.

## Step 5: Write the activity

The activity collects `Renovo.state` while it is visible and draws each state into the layout.

```kotlin
// Example: MainActivity.kt
import android.os.Bundle
import android.view.View
import android.widget.Button
import android.widget.ProgressBar
import android.widget.TextView
import androidx.activity.OnBackPressedCallback
import androidx.appcompat.app.AppCompatActivity
import androidx.core.view.ViewCompat
import androidx.core.view.isVisible
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.lifecycleScope
import androidx.lifecycle.repeatOnLifecycle
import io.lightine.renovo.Renovo
import io.lightine.renovo.UpdateState
import io.lightine.renovo.UpdateStep
import kotlinx.coroutines.launch

class MainActivity : AppCompatActivity() {
    // Enabled only while a forced update blocks the app, so Back cannot leave the blocking screen.
    private val blockBack = object : OnBackPressedCallback(false) {
        override fun handleOnBackPressed() = Unit
    }

    // Set by a tap on "Check for updates", so the result shows only after the user asked.
    private var checkRequested = false

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        ViewCompat.setAccessibilityHeading(findViewById(R.id.blocker_title), true)
        onBackPressedDispatcher.addCallback(this, blockBack)
        findViewById<Button>(R.id.check_button).setOnClickListener {
            checkRequested = true
            Renovo.checkNow()
        }
        lifecycleScope.launch {
            // Starts again at every return to the screen and draws the current state, which also
            // asks canInstallNow again.
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                Renovo.state.collect { render(it) }
            }
        }
    }

    private fun render(state: UpdateState) {
        val forced = state as? UpdateState.Required
        blockBack.isEnabled = forced != null
        findViewById<View>(R.id.blocker).isVisible = forced != null
        // Keeps a screen reader out of the app's content while it is blocked.
        findViewById<View>(R.id.content).importantForAccessibility =
            if (forced != null) View.IMPORTANT_FOR_ACCESSIBILITY_NO_HIDE_DESCENDANTS else View.IMPORTANT_FOR_ACCESSIBILITY_AUTO
        if (forced != null) renderForced(forced)

        val banner = if (forced == null) bannerFor(state, Renovo.config.canInstallNow()) else null
        findViewById<View>(R.id.banner).isVisible = banner != null
        findViewById<TextView>(R.id.banner_text).text = banner?.text
        showButton(findViewById(R.id.banner_button), banner)

        findViewById<TextView>(R.id.check_result).text = when {
            checkRequested && state == UpdateState.Checking -> "Checking for updates..."
            checkRequested && state == UpdateState.UpToDate -> "You have the latest version."
            else -> ""
        }
    }

    private fun renderForced(state: UpdateState.Required) {
        val step = state.step
        val percent = (step as? UpdateStep.Downloading)?.let { percentOf(it.progress) }
        findViewById<ProgressBar>(R.id.blocker_progress).apply {
            isVisible = step is UpdateStep.Downloading || step == UpdateStep.Installing
            isIndeterminate = percent == null
            if (percent != null) progress = percent
        }
        val message = forcedMessageFor(state)
        findViewById<TextView>(R.id.blocker_text).text = message.text
        showButton(findViewById(R.id.blocker_button), message)
    }

    // Shows the message's button, or hides the button when the message has none.
    private fun showButton(button: Button, message: UpdateMessage?) {
        button.isVisible = message?.button != null
        button.text = message?.button
        button.setOnClickListener { message?.onClick?.invoke() }
    }
}
```

## What the user sees

With the default settings, an optional update goes like this:

1. **The download runs in the background.** Nothing shows.
2. **The bar says "Version 1.8.0 is ready to install."** The user taps "Install".
3. **The first time only**, Renovo opens the Android setting that allows installs from the app. If the user comes back without the switch on, the bar says "Allow this app to install updates." with "Open settings".
4. **Android shows its confirmation**, or installs without one where it allows that. Android closes the app, and the new version starts without the bar.
5. **If the user cancels** Android's confirmation, the bar says "The install was cancelled." "Try again" installs the same file without a new download.

A forced update covers the activity with "Update required" and the download progress. When the file is ready, it shows "Update now", then the same permission step, confirmation, and restart, all on the blocking screen.

## Variations

- **Without coroutines.** Replace the `lifecycleScope` block with a listener: `Renovo.addListener(listener)` in `onStart` and `Renovo.removeListener(listener)` in `onStop`, where `private val listener = UpdateListener { render(it) }`. Renovo calls it on the main thread, once with the current state when you add it.
- **In a fragment.** Collect in `onViewCreated` with `viewLifecycleOwner.lifecycleScope.launch { viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) { ... } }`, and add the back callback with `requireActivity().onBackPressedDispatcher.addCallback(viewLifecycleOwner, blockBack)`.
- **Several activities.** `Renovo.state` belongs to the whole process. Give every activity a user can stay in for long the same bar and blocking screen, for example through a shared base class.
- **Release notes and size.** `state.info.releaseNotes?.forLanguage(Locale.getDefault().language)` returns the notes for the device language, as typed in the version file. `state.info.size` is the APK size in bytes, or `null`.
- **When the install may start.** Set `canInstallNow` in `Renovo.init` while an install would lose work. See [Forced updates](Forced-updates). When something does not work, see [Troubleshooting](Troubleshooting).
