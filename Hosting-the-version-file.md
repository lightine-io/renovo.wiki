# Hosting the version file

This page is for anyone who publishes updates with Renovo; at the end your version file and APK are online, and you know what your server must do so that checks stay cheap and downloads resume.

## What the version file is

The version file is a small JSON document that tells Renovo which version is the latest and where its APK is. Renovo makes two kinds of requests: a `GET` for the version file, and a `GET` for the APK. Both must be HTTPS with a certificate the device trusts. Nothing else is needed on the server: no API, no database, no script.

**Example.** Replace the version numbers, the URL, the hash, and the size with those of your APK.

```json
{
  "versionCode": 42,
  "versionName": "1.8.0",
  "apkUrl": "https://example.com/app/app-1.8.0.apk",
  "sha256": "3b4c8f0e2a9d7c61e5f04b2a8d9c3e7f1a6b5c4d3e2f1a0b9c8d7e6f5a4b3c2d",
  "size": 25165824,
  "releaseNotes": { "en": "- Sync is **faster**\n- Bug fixes" }
}
```

Only `versionCode`, `versionName`, and `apkUrl` are required. The README lists every field under [Where the version information comes from](https://github.com/lightine-io/renovo#where-the-version-information-comes-from).

## Why the server matters

Renovo checks the version file at every app start and every few hours in the background, on every device. A server that sends the right headers makes most of these checks cost almost nothing, and lets an interrupted download resume instead of starting again. Most static file servers already do this; the [details](#details-for-your-server) below say what to look for.

## How to publish a release

1. **Raise `versionCode`** in the app's `build.gradle.kts`. It must be higher than every version in use.
2. **Build a signed release APK** with the same signing key as before, for example with `./gradlew assembleRelease`. Renovo installs one complete APK; if you build app bundles, build a universal APK too.
3. **Compute the hash and the size** of the exact file you upload:

   ```sh
   shasum -a 256 app-release.apk   # macOS; on Linux: sha256sum app-release.apk
   wc -c < app-release.apk         # size in bytes
   ```

4. **Write the version file**, `version.json`, with the new `versionCode`, `versionName`, `apkUrl`, `sha256`, and `size`. For a forced update, add `mandatory` or `minSupportedVersionCode`; see [Forced updates](Forced-updates).
5. **Upload the APK first, then the version file.** In this order, no device reads a version file that points to a missing APK.
6. **Check both URLs**, for example with `curl -I`. Both must answer `200` over HTTPS.

The first time, set `versionUrl` in `Renovo.init` to the address of the version file.

### Where to host it

| Host | What to do |
|---|---|
| A plain web server or static hosting | Put `version.json` and the APK in one folder. Most static file servers already send `ETag` or `Last-Modified` and answer range requests. |
| Object storage | Make both objects publicly readable, or use signed URLs for the APK (see [Signed APK URLs](#signed-apk-urls)). Put a CDN (content delivery network, a cache in front of your storage) in front if many devices check at once. |
| GitHub Releases of a public repository | Attach both files to each release. Private repositories do not work, because the APK request carries no headers. |

The APK and the version file can be on different hosts.

**Example** for GitHub Releases. Replace `OWNER`, `REPO`, and the file names with yours.

- `versionUrl`: `https://github.com/OWNER/REPO/releases/latest/download/version.json`. It always points to the newest release that is not a draft or a pre-release.
- `apkUrl` in the version file: `https://github.com/OWNER/REPO/releases/download/v1.8.0/app-1.8.0.apk`.

## Your own backend

When your backend decides who gets which version, implement `VersionSource` instead of hosting a static file. Renovo calls its `latest()` function for every check, on a background thread. The README shows a basic version source under [Where the version information comes from](https://github.com/lightine-io/renovo#where-the-version-information-comes-from). This example adds a staged rollout: the server releases a new version to a growing share of devices.

### On the device

**Example.** The field names in `parse` are those of an imagined API. Replace them with yours.

The device sends a random installation id, created once and kept in the host app's preferences. It identifies the installation, not the person or the hardware.

```kotlin
import android.content.Context
import io.lightine.renovo.ReleaseNotes
import io.lightine.renovo.UpdateInfo
import io.lightine.renovo.VersionSource
import org.json.JSONException
import org.json.JSONObject
import java.io.IOException
import java.net.HttpURLConnection
import java.net.URI
import java.util.UUID

class RolloutVersionSource(
    private val context: Context,
    private val endpoint: String,
) : VersionSource {
    override suspend fun latest(): UpdateInfo {
        val connection = URI(endpoint).toURL().openConnection() as HttpURLConnection
        try {
            connection.connectTimeout = 15_000
            connection.readTimeout = 30_000
            // In a header, not in the URL, so it does not end up in access logs of proxies.
            connection.setRequestProperty("X-Install-Id", installId())
            if (connection.responseCode != HttpURLConnection.HTTP_OK) {
                throw IOException("HTTP ${connection.responseCode}") // FailureReason.Network
            }
            val body = connection.inputStream.bufferedReader().use { it.readText() }
            return parse(body)
        } finally {
            connection.disconnect()
        }
    }

    private fun installId(): String {
        val prefs = context.getSharedPreferences("rollout", Context.MODE_PRIVATE)
        return prefs.getString("id", null)
            ?: UUID.randomUUID().toString().also { prefs.edit().putString("id", it).apply() }
    }

    private fun parse(body: String): UpdateInfo = try {
        val json = JSONObject(body)
        UpdateInfo(
            versionCode = json.getLong("versionCode"),
            versionName = json.getString("versionName"),
            apkUrl = json.getString("apkUrl"),
            sha256 = if (json.isNull("sha256")) null else json.getString("sha256"),
            mandatory = json.optBoolean("mandatory", false),
            releaseNotes = if (json.isNull("notes")) null else ReleaseNotes(json.getString("notes")),
        )
    } catch (e: JSONException) {
        throw IllegalArgumentException("Unreadable answer", e) // FailureReason.Parse
    }
}
```

**Example.** Replace `https://api.example.com/app/latest` with your endpoint.

```kotlin
Renovo.init(this) {
    versionSource = RolloutVersionSource(this@App, "https://api.example.com/app/latest")
}
```

### On the server

The server puts each installation into one of 100 buckets and answers with the new release only for the buckets that are already in the rollout. The release's version code is part of the key, so a different group of devices goes first in each release. Any language works. **Example**, in Kotlin.

```kotlin
import java.security.MessageDigest

data class Release(val versionCode: Long, val versionName: String, val apkUrl: String, val sha256: String)

fun releaseFor(installId: String, stable: Release, next: Release, percent: Int): Release {
    val digest = MessageDigest.getInstance("SHA-256").digest("$installId:${next.versionCode}".toByteArray())
    val bucket = ((digest[0].toInt() and 0xFF) shl 8 or (digest[1].toInt() and 0xFF)) % 100
    return if (bucket < percent) next else stable
}
```

Raise `percent` step by step, for example 5, 25, 50, 100, while you watch crash reports.

### What Renovo does with the answers

- **Answering an older version stops a rollout.** Renovo treats the newest answer as the truth, even when it names a lower version than the last one. It drops the download of the withdrawn version: a running download is cancelled and a downloaded file is deleted. When the answer is not newer than the installed version, the state becomes `UpToDate`. Devices that already installed the withdrawn version keep it: Android does not allow downgrades.
- **No ETag, so keep the endpoint cheap.** A version source has no conditional request. Renovo calls it at every app start, every `checkInterval`, and on `Renovo.checkNow()`.
- **Throw to report a failure.** An `IllegalArgumentException` means `FailureReason.Parse`. Any other exception means `FailureReason.Network`, and a background check is retried with growing delays.
- **`versionHeaders` is not used** with a version source. Your client adds its own headers.
- **You can force an update for some devices only.** Set `mandatory = true` in the answer for those installations. See [Forced updates](Forced-updates).

If the host app already gets version information in another response, such as its own sync, hand it over with `Renovo.submit(info)` instead of making a second request.

## Details for your server

Everything below is what Renovo does on the wire. Read it when you set up a server, a CDN, or a backend, or when [Troubleshooting](Troubleshooting) points here.

### The headers that matter

#### For the version file

| Header | Direction | What Renovo does with it |
|---|---|---|
| `ETag` | response | Saved with the version information. Sent back as `If-None-Match` on the next check. |
| `If-None-Match` | request | Sent only when a previous answer had an `ETag`. |
| `304 Not Modified` | response status | Ends the check with no body. Renovo reuses the version information it saved. |
| `Accept: application/json` | request | Sent with every request, unless `versionHeaders` sets its own `Accept`. The response `Content-Type` is not checked. |
| `Last-Modified` | response | Not used for the version file. Only `ETag` makes a check conditional. |

A server without `ETag` still works. Renovo then downloads the whole file at every check, which is fine for a file of a few hundred bytes.

A `304` answer to a request that sent no `If-None-Match` counts as a failed check. Answer `304` only to a conditional request.

#### For the APK

| Header | Direction | What Renovo does with it |
|---|---|---|
| `Content-Length` | response | The size of the file. Renovo checks free space against it before it writes a byte, and treats a body that ends early as an interrupted download. |
| `ETag` | response | Saved next to the partial file and sent as `If-Range` when the download resumes. A weak ETag (one that starts with `W/`) is not used. |
| `Last-Modified` | response | Used as the `If-Range` value when there is no strong `ETag`. |
| `Range` | request | `bytes=<offset>-`, sent when a partial file exists and a validator was saved. |
| `If-Range` | request | The saved `ETag` or `Last-Modified`. The server sends the rest only if the file did not change. |
| `Content-Range` | response | Must start at the requested offset in a `206 Partial Content` answer. |
| `Accept-Encoding: identity` | request | Always sent, so the byte counts describe the APK itself, not a compressed form. |
| `Accept-Ranges` | response | Not read. What counts is that the server answers a `Range` request with `206` and a correct `Content-Range`. |

Without `Content-Length`, Renovo cannot tell a complete body from one that the connection cut short. Add `sha256` to the version file, so the hash check catches a cut-off file before it reaches the installer.

### How a download resumes

Renovo downloads the APK into the host app's private storage, as `<versionCode>.apk.part`. When the connection breaks, the partial file stays.

1. The next attempt sends `Range: bytes=<bytes on disk>-` and `If-Range: <saved validator>`.
2. **`206 Partial Content`** with a `Content-Range` that starts at that offset: Renovo appends the rest.
3. **`200 OK`**: the server ignored the range, or the file changed. Renovo starts the file again from the first byte.
4. **`416 Range Not Satisfiable`**, or a `206` for a different range: the partial file cannot be trusted. Renovo deletes it and starts from zero. If the server refuses again, the attempt fails and is retried later.
5. If the server sent neither a strong `ETag` nor `Last-Modified`, there is nothing to send as `If-Range`. A partial file is then deleted and the download starts from zero.

An interrupted download is retried by WorkManager, the Android library for background work, up to five times with growing delays that start at 30 seconds. After the last retry the state shows `FailureReason.Network`.

### Redirects

- Renovo follows up to five redirects (`301`, `302`, `303`, `307`, `308`), for the version file and for the APK.
- Every step must be HTTPS. A redirect to plain HTTP, a redirect without a `Location`, or a sixth redirect is a failed request (`FailureReason.Network`).
- The headers from `versionHeaders` go only to the host and port of `versionUrl`. On a redirect to another host or port, Renovo drops them, so a token does not leak.
- The APK request never carries custom headers, before or after a redirect.

### Limits and timeouts

| Rule | Value |
|---|---|
| Largest version file | 1 MiB. A larger body is a failed check with `FailureReason.Parse`. |
| Encoding of the version file | UTF-8, decoded strictly. A byte sequence that is not valid UTF-8 is a failed check with `FailureReason.Parse`. |
| Version file timeouts | 15 seconds to connect, 30 seconds between bytes. |
| APK timeouts | 30 seconds to connect, 30 seconds between bytes. |
| Any final status other than `200` or `304` for the version file | A failed check with `FailureReason.Network`. |

### CDN caching

Renovo reads the version file past any HTTP cache on the device, so what it sees is what your server or CDN sends.

- **`version.json`**: give it a short cache time, such as `Cache-Control: max-age=300`, or purge it after each release. A long cache time delays every update by that long.
- **The APK**: give each version its own URL, such as `app-1.8.0.apk`, and never replace a file under an existing URL. Then the APK can be cached for a long time.
- **Keep validators intact.** Some CDNs turn a strong `ETag` into a weak one, or drop it, when they change the response. Renovo then falls back to `Last-Modified`. With neither, every interruption restarts the download from zero.
- **Keep range support on.** A CDN that answers every request with `200` makes every interrupted download start again.
- **Publish a new version code for every build.** Renovo treats two descriptions with the same `versionCode` and the same `sha256` as the same file, and never downloads the same file twice. A rebuilt APK under an old version code may never reach devices that already have the old file.

### Signed APK URLs

Object storage and CDNs can give out signed URLs that expire. Renovo works with them:

- The `apkUrl` can change at every check. Renovo recognizes the file by its version code and hash, not its URL, so a new URL does not restart a download.
- Give the URL enough lifetime for a slow download that resumes over several hours, for example a day.
- A `VersionSource` (see [Your own backend](#your-own-backend)) can return a freshly signed URL at every check.
