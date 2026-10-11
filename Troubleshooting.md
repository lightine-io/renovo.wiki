# Troubleshooting

This page is for anyone whose update does not arrive, does not install, or shows a reason they do not understand; at the end you know the likely cause and the fix.

**Turn on logging first** (see [Logs](#logs) at the end): most problems explain themselves in one log line. The host app is your app, the one that uses Renovo. The version file is the JSON document that describes the latest version.

## Symptoms at a glance

| Symptom | Most likely cause | Fix |
|---|---|---|
| Nothing happens after `Renovo.init` | The version file does not name a higher `versionCode`, or no activity shows the update UI, or the download is still running in the background. | See [Nothing happens after init](#nothing-happens-after-init). |
| `IllegalStateException: Renovo.init was not called` | `init` never ran, or the call comes from another process than the main one. | Register your `Application` class in the manifest and call `Renovo.init` in its `onCreate`. |
| The check never runs in the background | WorkManager is not set up, the app was force-stopped, or the first period has not passed. | See [Background checks](#the-check-never-runs-in-the-background). |
| The download waits for a network forever | The network setting does not allow the current network. | See [Waiting for a network](#download-stuck-in-waiting-for-network). |
| The download starts from zero after every interruption | The APK server sends neither a strong `ETag` nor `Last-Modified`, or ignores `Range`. | See [Hosting the version file](Hosting-the-version-file#how-a-download-resumes). |
| "the version information could not be read" | Broken JSON, a missing required field, a value of the wrong type, an `apkUrl` that is not HTTPS, a file over 1 MiB, or not UTF-8. | Validate the file. The log names the field. |
| "no connection" although the device is online | The server answers an error status, redirects to plain HTTP, or redirects more than five times. | Check both URLs answer `200` over HTTPS. The log names the status. |
| "file check failed" | Wrong `sha256`, a version code mismatch, or not a valid APK. | See [File check failed](#file-check-failed). |
| "file is from a different publisher" | Another signing key or another package name. | See [Different publisher](#different-publisher). |
| "the downloaded version is not newer" | The APK's version code is not higher than the installed one. | See [Not newer](#not-newer). |
| "not enough free space" | The device is full, or the file could not be written. | Ask the user to free space, then "Try again". |
| "the system rejected the install" | Android's installer refused the APK, for example developer verification. | Read the installer's message in the log. See [Signing and verification](Signing-and-verification). |
| The permission screen comes back again and again | The user returns without turning the switch on, or the process restarted. | See [Install permission loop](#install-permission-loop). |
| The "Update ready" notification never shows | Notifications are not allowed, or the app was in the foreground. | See [Notification never shows](#notification-never-shows). |
| The forced update screen does not appear | The installed version is not below the minimum, or the activity has no update UI. | See [Forced screen does not appear](#forced-screen-does-not-appear). |
| Works on the emulator, not on a device | Local addresses, certificates, or device policy. | See [Emulator versus device](#works-on-the-emulator-but-not-on-a-device). |
| Requests to a local server time out on Android 17 | The local network permission is missing. | See [Local update server on Android 17](#local-update-server-on-android-17). |
| The device shows "This device does not allow the app to update itself" | A policy forbids installs, or `REQUEST_INSTALL_PACKAGES` was removed from the merged manifest. | See [Forced updates](Forced-updates#when-the-device-cannot-install). Renovo tries again only after another version is installed. |

## Nothing happens after init

Go through these in order:

1. **Is `Renovo.init` running?** Register the `Application` class with `<application android:name=".App" ...>`. Renovo skips `init` outside the main process and logs that.
2. **Is the version file newer?** Renovo only acts when `versionCode` is higher than the installed version code. Read `Renovo.state.value`: `UpToDate` means the file is not newer.
3. **Does the resumed activity have the update UI?** It needs `RenovoUpdateHost` or `Renovo.attachUi(this)`. The update UI appears only in the activity that resumed last and has one of them.
4. **Is it still downloading?** With the default `autoDownload = true`, the download runs silently. The first thing the user sees is "Ready to install", after the download and the checks.
5. **Does `canInstallNow` return `true`?** "Ready to install" shows only while it does.
6. **Did a background check fail?** Failures the user did not start show nothing. Call `Renovo.checkNow()` from a debug button: a failure then shows in the update UI with its reason.

## The check never runs in the background

- **WorkManager is not set up.** If the host app turns off WorkManager's automatic start and provides no configuration, Renovo cannot schedule the check. The log says "WorkManager is not initialized, so the periodic check is not scheduled."
- **The app was force-stopped.** Android runs no background work for a force-stopped app until the user opens it again. The check at app start covers this.
- **The first period has not passed.** The first background check waits one full `checkInterval` after scheduling, because the app start already checked.
- **No network.** The background check needs a connected network. A background check that fails with `FailureReason.Network` is tried up to three times per period, with growing delays. After that it waits for the next period.
- **Android delays it.** Doze and battery savers move background work to later maintenance windows. Some device makers restrict background work further. Test with the device on a charger, or call `Renovo.checkNow()`.

## Download stuck in "waiting for network"

The state is `WaitingForNetwork`, or `Required` with `UpdateStep.WaitingForNetwork`.

- `optionalDownloadNetwork = Network.UnmeteredOnly` waits for Wi-Fi or another network that is not billed by usage. A phone on mobile data waits.
- `Network.NotRoaming` waits while the phone is roaming on mobile data.
- A forced update can offer "Download with mobile data". It needs `allowMobileDataOverride = true` and a `forcedDownloadNetwork` other than `Network.Any`.
- Some Wi-Fi networks are marked as metered by the user or the hotspot. They count as metered.
- With `Network.Any`, the device simply has no connection. The download starts by itself when it has one.

## File check failed

The reason is `FailureReason.HashMismatch`. The log line starts with "Verification failed (HashMismatch)" and says which check.

- **"SHA-256 does not match the version file"**: the hash was computed from another file. Rebuilding or re-signing changes the hash. Compute it from the exact file you upload.
- **"has version code 43, the version file announced 42"**: the APK and `versionCode` disagree.
- **"is not a valid APK"**: the server sent something else, often an HTML error or login page with status `200`. Open `apkUrl` in a browser without being signed in.
- **"no APK Signing Block"**: the APK is signed with JAR signing (v1) only. Sign it with scheme v2 or v3.
- **"The system cannot parse the downloaded APK"**: Android's own parser refused the file.

Renovo remembers a rejected file and does not download it again at every check. Publish a fixed version file with a new `sha256` or a new `versionCode`. A user who taps "Try again" also downloads once more.

## Different publisher

The reason is `FailureReason.SignatureMismatch`.

- **"signed with a different key"**: the APK's certificate is not the installed app's. Typical: a debug build installed, a release build offered, or the reverse. Android would refuse this install too.
- **"for a different app"**: the package name differs, for example because of an `applicationIdSuffix` in one build type.
- A new signing key needs key rotation. See [Signing and verification](Signing-and-verification#rotating-a-signing-key-safely).

## Not newer

The reason is `FailureReason.NotNewer`. The version file announced a higher `versionCode`, but the APK itself has a version code that is not higher than the installed one. Usually the APK was built before `versionCode` was raised, or the device has a newer development build installed. Build the APK again with the raised `versionCode`.

## Install permission loop

- **The user came back without turning on the switch.** The state stays `PermissionNeeded`. On Android 8 and later the switch is "Allow from this source" on the "Install unknown apps" screen for the host app. On Android 7 it is the device-wide "Unknown sources" setting.
- **The process restarted while the user was in the settings.** The update UI then shows "Ready to install" again. One more tap on "Install" continues.
- **The user tapped "Cancel".** The permission dialog stays away until the process ends, then asks again.
- **The tap came while no activity was resumed**, for example right after the user left. Renovo drops it and logs that; the next tap works.

## Notification never shows

- `notifications = false` turns it off.
- On Android 13 and later the host app must hold the notification permission. Renovo never asks on its own; call `Renovo.requestNotificationPermission(activity)` at a good moment.
- The user turned off notifications for the app, or the "App updates" channel.
- It shows only when the file becomes ready **while no activity of the host app is in the foreground**. In the foreground the update UI shows "Ready to install" instead.
- The log says which of these applied, for example "Update ready notification skipped: notifications are not allowed."

## Forced screen does not appear

- The installed version code is not below `minSupportedVersionCode`, and `mandatory` is not `true`. See the exact rule in [Forced updates](Forced-updates#the-exact-rule).
- The version file's `versionCode` is not higher than the installed one. A forced update never goes past the latest version.
- The device never completed a check since you published the forced update.
- The resumed activity has no `RenovoUpdateHost` and did not call `Renovo.attachUi`.
- You use `renovo-core` alone. Then your own screens must block the app on `UpdateState.Required`.

## Works on the emulator but not on a device

- **`10.0.2.2` is the emulator's name for your computer.** A real device cannot reach it. Use your computer's network address, or a public HTTPS host.
- **Certificates.** Apps that target API 24 or higher do not trust certificates the user installed, unless the app's network security configuration allows it. A self-signed test certificate that works in one setup can fail in another.
- **Device policy.** A work profile, a managed device, or Android 17's Advanced Protection Mode can forbid installs from unknown sources. Renovo then reports the device as unsupported.
- **Developer verification.** Certified devices with Google services can enforce Google's developer verification, which an emulator image may not. See [Signing and verification](Signing-and-verification#google-developer-verification).
- **Background limits.** Some device makers stop background work more aggressively than the emulator does.

## Local update server on Android 17

An app that targets Android 17 (API 37) or higher needs the `ACCESS_LOCAL_NETWORK` permission to reach a private address such as `192.168.1.20`. Without it, requests time out and Renovo reports `Network`. Declare the permission in the host app and request it at run time where Android asks for it. Renovo does not declare it, because public hosts do not need it. The README [Reference](https://github.com/lightine-io/renovo#reference) has the details.

## Logs

Logging is off until you set a `logger` in `Renovo.init`.

**Example.** Replace `https://example.com/app/version.json` with the address of your version file.

```kotlin
Renovo.init(this) {
    versionUrl = "https://example.com/app/version.json"
    logger = RenovoLogger { message, error -> Log.d("Renovo", message, error) }
}
```

Then filter Logcat by the tag, for example with `adb logcat -s Renovo`. Each message is one English sentence, sometimes with an exception attached. **Example** output:

```text
D Renovo  : The version file request returned HTTP 404.
D Renovo  : The download of version 42 was interrupted. Retrying.
D Renovo  : Verification failed (HashMismatch). The downloaded file's SHA-256 does not match the version file.
D Renovo  : The install waits until the app is in the foreground.
D Renovo  : Update ready notification skipped: notifications are not allowed.
```

- The messages never contain personal data, URLs, or header values. An attached exception comes from the platform and can name a host or a file path.
- A logger that throws cannot break Renovo. Its exception is ignored.
- The text of the messages is not part of the public API and can change between versions. Do not parse it.
