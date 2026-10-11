# Core without the UI

This page is for developers who use `renovo-core` without the update UI; at the end you know every state your own screens must handle, what to show for each one, and which action fits.

## What "core without the UI" means

Renovo has two modules. `renovo-core` checks, downloads, verifies, and installs. `renovo-ui` adds the update UI, the ready-made screens. With `renovo-core` alone, the host app (your app, the one that uses Renovo) draws every screen itself. Renovo still does all the work. Your screens only do two things:

1. **Read the update state**, `Renovo.state`, and show what it says.
2. **Call Renovo's actions**, such as `Renovo.startDownload()`, when the user taps a button.

## Why you would choose it

- Your update screens must match your own design system, beyond what colors and texts can change.
- You want the update offer somewhere else than a dialog, for example a row on your settings screen.
- Your app does not use Compose and must not add it. `renovo-ui` is built with Compose; `renovo-core` is not.

If none of these apply, the update UI is less work. See README [Path 1](https://github.com/lightine-io/renovo#path-1-ready-made-screens-in-a-compose-app) and [Path 2](https://github.com/lightine-io/renovo#path-2-ready-made-screens-in-an-xml-app).

## How the update state works

`Renovo.state` is a `StateFlow<UpdateState>`: it always holds one value, and it tells you when the value changes. It belongs to the whole process, so it survives rotation, and you need no ViewModel to keep it.

The state moves like this, in words:

1. **Start.** After `Renovo.init`, the state is `Idle`. Renovo checks the version file (the JSON document that describes the latest version), and the state is `Checking` while it does, as long as no update is known yet.
2. **Nothing new.** The state becomes `UpToDate`.
3. **Something new, optional.** By default Renovo downloads at once, in the background: `Downloading`. With `autoDownload = false` it stops at `Available` and waits for `Renovo.startDownload()`. A download that waits for an allowed network is `WaitingForNetwork`.
4. **Downloaded and verified.** The state is `ReadyToInstall`. Your screen offers "Install", and `Renovo.installIfReady()` starts it.
5. **First install only.** If the user has not allowed installs from the host app yet, the state is `PermissionNeeded`. The same call opens the Android setting.
6. **Installing.** The state is `Installing` while Android's installer has the file. Android closes the host app, and the new version starts.
7. **Something failed.** The state is `Failed`, with a reason. Show it only when the user started the action.
8. **A forced update** (an update the user cannot postpone) replaces all of the above with one state, `Required`. Its `step` goes through the same stages.
9. **A device that cannot install** gives `Unsupported`.

Two guides turn this into complete, working screens:

- [Your own screens with Jetpack Compose](Your-own-screens-with-Jetpack-Compose)
- [Your own screens with XML layouts](Your-own-screens-with-XML-layouts)

## The actions

| Call | What it does |
|---|---|
| `Renovo.checkNow()` | Checks for a new version now. |
| `Renovo.startDownload()` | Starts the download, or tries again after a failure. When the file is already verified, it starts the install. |
| `Renovo.installIfReady()` | Installs the verified file after asking your `canInstallNow`. Opens the install setting when the permission is missing. |
| `Renovo.useMobileDataOnce()` | Lets a waiting forced update download with mobile data, for this version only. |
| `Renovo.addListener(listener)`, `Renovo.removeListener(listener)` | Calls a listener on the main thread with every state, for code without coroutines. |

## Every `UpdateState`

| State | When you get there | What the user should see | Action |
|---|---|---|---|
| `Idle` | No check has succeeded since the process started, and nothing was saved from an earlier run. A failed background check returns here too. It also stays `Idle` if Renovo could not read the installed version. | Nothing. | None. Renovo checks by itself when the process starts. |
| `Checking` | A check runs and no update is known. | A spinner, only if the user tapped your "Check for updates" button. | None. |
| `UpToDate` | The version file names a version that is not newer than the installed one. Also right after an install succeeded. | "You have the latest version", only if the user asked. | `Renovo.checkNow()` for a manual check. |
| `Available` | A newer optional version is known and not downloading. This happens with `autoDownload = false`, or after the user cancelled the download from its notification. | The version, size, and release notes, with an "Update" button. | `Renovo.startDownload()` |
| `Downloading` | The APK is downloading. `userInitiated` is `true` when the user started it. | Progress, only when `userInitiated` is `true`. A background download stays silent. | None. Calling `Renovo.startDownload()` during a background download makes it the user's: it then runs with a progress notification. |
| `WaitingForNetwork` | The download waits for a network that `optionalDownloadNetwork` allows, for example Wi-Fi. | At most a quiet note. | None. |
| `ReadyToInstall` | The file is downloaded and verified. | "Ready to install" with an "Install" button, but only while your `canInstallNow` returns `true`. | `Renovo.installIfReady()` |
| `PermissionNeeded` | An install was asked for, and the user has not allowed installs from the host app yet. | Why the permission is needed, and an "Open settings" button. | `Renovo.installIfReady()` opens the setting. The install continues when the user comes back with the switch on. |
| `Installing` | The file is with Android's installer. | Nothing of your own. Android shows its confirmation, or installs silently. | None. |
| `Failed` | A check, download, verification, or install failed. | The reason, only when `userInitiated` is `true`. | `Renovo.checkNow()` when `info` is `null` (a check failed), else `Renovo.startDownload()`. |
| `Unsupported` | This device does not allow the host app to install updates, and no forced update is known. | Hide your update entry points. | None. Renovo tries again only after a different version of the host app is installed. |
| `Required` | A forced update exists. | A screen that blocks the app. What it shows depends on `step`. | Depends on `step`, see below. |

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

## Without coroutines

Use a listener instead of collecting the flow. Renovo calls it on the main thread, once with the current state when you add it, and after every change.

```kotlin
// Inside an activity. render() is your own function.
private val listener = UpdateListener { state -> render(state) }

override fun onStart() {
    super.onStart()
    Renovo.addListener(listener)
}

override fun onStop() {
    Renovo.removeListener(listener)
    super.onStop()
}
```

## Process death and restarts

Android can end the host app's process at any time. Renovo saves what it needs on the device and rebuilds the state at the next start:

- **Right after `Renovo.init`, the state is `Idle`** for a moment, while the saved state loads in the background. Do not read that first `Idle` as "no update".
- **A forced update blocks again at once**, before any network request, because the last version information is saved. This also works offline.
- **A download resumes in the background** from its partial file. It comes back as `Downloading` with `userInitiated = false`, because who started it is not saved.
- **A verified file is kept.** `ReadyToInstall`, `PermissionNeeded`, and an unfinished `Installing` all come back as `ReadyToInstall` (or `Required` with `WaitingForUser`). A file that was downloaded but not yet verified is verified again.
- **After a finished install**, Android closes the host app. At the next start, Renovo sees the new installed version, deletes the downloaded file, and removes the "Update ready" notification. The saved version information is now not newer than the installed version, so the state becomes `UpToDate` at once.
- **A rejected file** comes back as `Failed` with `userInitiated = false`. A download the user cancelled from its notification comes back as `Available` (or `Required` with `WaitingForUser`). A failed check, download, or install the user started is not shown again after a restart.
- **`Unsupported`** stays until a different version of the host app is installed.
