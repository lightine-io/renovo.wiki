# Signing and verification

This page is for developers who sign and publish the host app's APKs; at the end you know what Renovo checks before an install, which failure each check reports, and how to change your signing key without stranding users.

## What Renovo checks, and why

Before Renovo hands a downloaded APK to Android's installer, it checks the file itself. A file that fails a check is deleted and never installed, and the update state says which check failed. These checks are why a compromised server cannot make Renovo install an APK from another publisher. Android and Google add checks of their own on top, described at the end of this page.

## The checks, in this order

| # | Check | Fails with |
|---|---|---|
| 1 | The SHA-256 hash of the file equals `sha256` from the version file. Skipped when the version file has no `sha256`. | `HashMismatch` |
| 2 | The file is a valid APK, and its package name equals the host app's package name. | `HashMismatch` for an invalid file, `SignatureMismatch` for another package name |
| 3 | The APK's version code is higher than the installed version code. | `NotNewer` |
| 4 | The APK's version code equals `versionCode` from the version file. | `HashMismatch` |
| 5 | The APK's signing certificate matches the installed app's signing certificate, directly or through key rotation. | `SignatureMismatch` |
| 6 | Android's own package parser can read the file. | `HashMismatch` |

A file that cannot be read from storage fails with `Storage`. Any unexpected error during the checks counts as `HashMismatch`, because the file is the thing in doubt.

Check 3 comes before check 4 on purpose. An old APK is reported as "not newer", not as a mismatch.

Android's installer checks the full signature again at install time, including every byte of the file. Renovo's own check exists to give a clear reason early, before the user sees an install prompt.

## How the signature is read

Renovo reads the APK Signing Block itself, the same way on every Android version, and picks the scheme the device would pick:

- **Android 9 (API 28) and later:** APK Signature Scheme v3 when the APK has it, and v3.1 on Android 13 (API 33) and later. A broken v3 block is not replaced by v2, as on the platform.
- **Android 7 and 8 (API 24 to 27):** APK Signature Scheme v2.
- **JAR signing (v1) alone is not enough.** An APK without a v2 or v3 signature fails with `HashMismatch`. The Android Gradle Plugin signs with v2 by default, so this mostly happens with APKs signed by hand.

Renovo checks that each signer really signed the signed data with its key. It does not recompute the content digests over the whole file. The `sha256` check and Android's installer cover the integrity of the bytes, which is one more reason to put `sha256` in the version file.

## What "same publisher" means

Renovo compares the APK's certificate with the certificate the installed app is signed with now.

- **One signer (the normal case):** the APK's signer must be the same certificate. Or, with key rotation, the APK's v3 lineage must list the installed certificate as an earlier key that may keep the app's data.
- **Several signers:** the sets of certificates must be equal. Apps with several signers cannot rotate keys.
- **Not supported:** the platform also accepts an APK signed with an older key when the installed app's lineage allows a rollback to it. Renovo cannot read that lineage, so it reports such an APK as `SignatureMismatch`. This is rare.

The lineage, also called proof-of-rotation, is a chain of certificates inside a v3 signature. Each key in it signs the next one, so Android can trust a new key on behalf of an old one.

## Rotating a signing key safely

Renovo follows Android's rules for key rotation, so a rotation that Android accepts also passes Renovo. The tool is `apksigner` from the Android SDK build tools.

1. **Create the lineage** from the old key to the new key with `apksigner rotate`. Keep the old key's capability to keep the app's data, which is the default.
2. **Sign the next release with both keys and the lineage**, with `apksigner sign` and its `--lineage` and `--next-signer` options. The APK then carries the old key for older Android versions and the new key, with the lineage, for newer ones.
3. **Verify** with `apksigner verify --print-certs -v` that the APK has the signers and the lineage you expect.
4. **Publish it as a normal update.** Renovo checks it against each device's installed certificate.
5. **Keep signing with the lineage** in every later release. A device that has not installed the rotation release yet still needs the lineage to accept the new key.
6. **Never publish an APK signed with the old key alone** after devices have rotated. Renovo reports it as `SignatureMismatch`, and Android refuses it.

The exact options and the Android version from which a rotated key takes effect depend on your `apksigner` version. Read Android's [apksigner documentation](https://developer.android.com/tools/apksigner) before you rotate, and test the release on the oldest and the newest Android version you support.

Keep both keystores safe. Losing the old key before every device has rotated means those devices can never update again.

## Typical signing mistakes

| Mistake | Result |
|---|---|
| A debug build is installed and the update is a release build, or the other way round | `SignatureMismatch`: different keys. |
| The update has another `applicationId`, such as a `.debug` suffix | `SignatureMismatch`: different app. |
| The APK was rebuilt or re-signed after `sha256` was computed | `HashMismatch`. Compute the hash from the exact file you upload. |
| `versionCode` in the version file does not match the APK | `HashMismatch` if the APK is newer than the installed app, `NotNewer` if it is not. |
| The APK is signed with JAR signing (v1) only | `HashMismatch`. |
| A new key without rotation | `SignatureMismatch`. Android has no other way to change the key of an installed app. |

After `HashMismatch`, `SignatureMismatch`, or `NotNewer`, Renovo remembers the rejected file and does not download it again at every check. A fixed release needs a new `versionCode` or a new `sha256`. See [Troubleshooting](Troubleshooting).

## The first install prompt

Renovo installs through Android's package installer, from the foreground only.

- **Permission.** The user must allow installs from the host app once. On Android 8 and later this is a per-app switch, "Install unknown apps". On Android 7 it is the device-wide "Unknown sources" setting. The update UI explains both.
- **Confirmation.** Android shows its own confirmation screen. On Android 12 and later, Android may skip it for a self-update when its conditions hold. The README lists them under [Reference](https://github.com/lightine-io/renovo#reference).
- **Data.** The update keeps the app's data, as any update with the same key does.

## Play Protect

Google Play Protect, Google's malware scanner on devices with Google services, may scan or warn when an app installs an APK from outside a store. Renovo cannot suppress or skip it.

- The user may see a scan or a warning screen in the middle of the install.
- When the user leaves the scan screen, Android can report the install as aborted although the new version went in. Renovo then checks the installed version code and reports success.
- If the install does not go through, Renovo reports what Android's installer reports. Turn on logging to see the installer's message.

## Google developer verification

Google is rolling out developer verification for apps on certified Android devices. The developer registers with Google, together with each app's package name and signing key. On a device that enforces it, an install or update of an app from an unregistered developer fails. Renovo reports that as `FailureReason.InstallRejected`, and from API 36.1 it writes the reason the installer gives to your `logger`. Register the host app's package name and signing key before you ship the first update with Renovo, and check Google's page before you rotate a key. Google's page has the dates, the countries, and the exceptions: [developer.android.com/developer-verification](https://developer.android.com/developer-verification).
