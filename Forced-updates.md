# Forced updates

This page is for developers who must stop old versions of their app from being used; at the end you know how to declare a forced update, what the user goes through, and when a forced update is the right tool.

## What a forced update is

A forced update is an update the user cannot postpone. While it is pending, the host app (your app, the one that uses Renovo) stays blocked. With the update UI, a full screen covers the app. With your own screens, the state `UpdateState.Required` tells you to block it.

## When to use one

A forced update stops your users from working until they install it. Use it only when the old version does real harm or no longer works.

- **Prefer `minSupportedVersionCode` to `mandatory`** (both are explained in the next section). It blocks only the versions that are really broken, and gives everyone else an optional update.
- **Ship optional first, force later.** Most users install an optional update within days. Raise `minSupportedVersionCode` when few old versions remain.
- **Keep the old backend working** until the forced update had time to arrive. The host app runs below the forced screen, and its requests may fail if the server already refuses the old version.
- **Think about large APKs on mobile data.** For a big download, set `forcedDownloadNetwork = Network.UnmeteredOnly` and keep the mobile data button, so the user decides.
- **Test the whole flow** on a real device before you publish: a release with `mandatory`, a fresh install of the old version, and the first-time permission step.
- **A broken forced release cannot be rolled back.** Android does not allow downgrades. Ship a fixed version with a higher version code, forced as well.
- **Know the devices that cannot install.** They stay blocked. If you do not have another way to update them, do not force.

## How to declare one: `mandatory` or `minSupportedVersionCode`

Both are fields of the version file, the JSON document that describes the latest version, and of `UpdateInfo` when you use a `VersionSource`. The README lists every field under [Where the version information comes from](https://github.com/lightine-io/renovo#where-the-version-information-comes-from).

| Field | Effect | Use it for |
|---|---|---|
| `"mandatory": true` | Every older installed version must update. | A fix that every user needs now, such as a security fix. |
| `"minSupportedVersionCode": 38` | Installed versions below 38 must update. Versions at or above 38 get an optional update. | Old versions that no longer work, for example with your backend. |

**Example.** Force everyone onto version 42, for example after a security fix. Replace the values with those of your release.

```json
{ "versionCode": 42, "versionName": "1.8.0", "apkUrl": "https://example.com/app/app-1.8.0.apk", "mandatory": true }
```

**Example.** Force only devices on version 37 or lower; devices on 38 to 41 get an optional update. Replace the values with yours.

```json
{ "versionCode": 42, "versionName": "1.8.0", "apkUrl": "https://example.com/app/app-1.8.0.apk", "minSupportedVersionCode": 38 }
```

With a `VersionSource`, set `mandatory` or `minSupportedVersionCode` in the `UpdateInfo` you return.

## What the user sees, step by step

With the update UI and the default `autoDownload = true`:

1. **The check finds the forced update.** The forced update screen covers the app: "Update required", a short text, and the installed and required versions. After a restart, the screen comes back before any network request, because Renovo saved the last version information.
2. **The download runs in the background.** The screen shows "Downloading update" with the progress.
3. **The file is verified.** The screen shows the release notes and "Update now".
4. **The user taps "Update now".** Renovo asks your `canInstallNow`. While it returns `false`, nothing happens and the button stays.
5. **The first time only, the permission step.** The screen explains the three steps to allow installs from the host app, with "Open settings" and no "Cancel". When the user comes back with the switch on, the install continues by itself.
6. **Installing.** The screen shows "Installing update". Android shows its confirmation, or installs without one where it allows that (Android 12 and later, under the conditions in the README [Reference](https://github.com/lightine-io/renovo#reference)).
7. **The update is installed.** Android closes the host app while it installs. When the user opens the app again, the new version runs and the screen is gone.

With `autoDownload = false`, steps 2 and 3 change places. The screen first offers "Update now". The tap starts the download, with a progress notification. When the file is verified, the install starts without a second tap, because the user already asked for it.

The screen cannot be dismissed. Back, Esc, and a tap outside do nothing. The host app keeps running below it.

## Details

### The exact rule

On each device, Renovo compares the version information with the installed version code:

1. If `versionCode` is not higher than the installed version code, the device is up to date. Nothing else is checked.
2. Otherwise the update is forced when `mandatory` is `true`, **or** when `minSupportedVersionCode` is set and the installed version code is below it.
3. Otherwise the update is optional.

An example with `{"versionCode": 42, "minSupportedVersionCode": 38}`:

| Installed version code | Result |
|---|---|
| 37 | Forced update to 42. |
| 38 to 41 | Optional update to 42. |
| 42 or higher | Up to date. |

What follows from the rule:

- **A device that skipped releases is still blocked.** The rule looks at the installed version, not at the releases in between.
- **The rule is applied again at every check.** Remove `mandatory` from the version file, and the next check turns the forced update back into an optional one.
- **A forced update never goes past the latest version.** With `minSupportedVersionCode` 50 and `versionCode` 42, a device on 42 is up to date.
- **A forced update can target some devices only.** A `VersionSource` can set `mandatory` per answer, for example for one group of installations. See [Hosting the version file](Hosting-the-version-file#your-own-backend).

### Networks and the mobile data button

`forcedDownloadNetwork` decides which networks a forced update may download on. The default is `Network.Any`.

- **When the device has no allowed network**, the step is `UpdateStep.WaitingForNetwork`. With `Network.UnmeteredOnly`, the screen says it waits for Wi-Fi. With `Network.NotRoaming` or `Network.Any`, it says it waits for a network.
- **The "Download with mobile data" button** appears when all of these hold: `allowMobileDataOverride` is `true` (the default), `forcedDownloadNetwork` is not `Network.Any`, and the user has not used the button for this version yet. The label includes the size when the version file gives `size`.
- **The choice is for this version only.** Renovo saves it, so the download keeps using mobile data after a restart. The next forced update asks again.
- **The download continues on its own** when an allowed network comes back. The user does not need to do anything.

`optionalDownloadNetwork` does not apply to a forced update, and an optional update never offers the mobile data button.

### Offline

- **A known forced update blocks offline too.** The saved version information is enough.
- **A forced update the device never heard of cannot block.** A device that was offline since before you published it keeps working until its next successful check.
- **While the screen waits for the user and the device is offline**, it adds: "No connection? The update starts when the device is online."
- **A download that keeps failing** ends, after five retries with growing delays, in `UpdateStep.Failed` with `FailureReason.Network`. The screen shows the reason and "Try again".

### When the install fails

| What happened | What the user sees | What to do |
|---|---|---|
| The user cancelled Android's confirmation | "Reason: the install was cancelled", "Try again" | Nothing. "Try again" installs the file that is already verified, without a new download. |
| Android rejected the install (`InstallRejected`) | "Reason: the system rejected the install", "Try again" | Turn on logging and read the installer's message. A failed Google developer verification also ends here, see [Signing and verification](Signing-and-verification). |
| The file failed a check (`HashMismatch`, `SignatureMismatch`, `NotNewer`) | The reason and "Try again" | Fix the version file or the APK. "Try again" downloads again. See [Troubleshooting](Troubleshooting). |
| `canInstallNow` keeps returning `false` | "Update now" does nothing | Let `canInstallNow` return `true` as soon as your data is safe. A forced update waits for it too. |

### When the device cannot install

Some devices cannot install updates from the host app: a policy forbids installs from unknown sources, the user is restricted, the system has no screen to grant the permission, or Android's Advanced Protection Mode is on. The step is then `UpdateStep.Unsupported`. The screen says: "This device does not allow the app to update itself. Ask the person who installed the app for the new version." It has no button.

- The user cannot get past the screen on that device.
- Renovo does not try again until a different version of the host app is installed, for example by hand.
- Plan another way to deliver the APK to such devices before you force an update.

### Your own screens

Without the update UI, block the app while the state is `UpdateState.Required`, and show what its `step` says. [Core without the UI](Core-without-the-UI) has a table of every step. [Your own screens with Jetpack Compose](Your-own-screens-with-Jetpack-Compose) and [Your own screens with XML layouts](Your-own-screens-with-XML-layouts) have complete blocking screens. Also block Back, and offer `Renovo.useMobileDataOnce()` while `step.canUseMobileData` is `true`.
