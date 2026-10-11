# The update UI

This page is for developers who use the ready-made screens of `renovo-ui`; at the end you know what each screen shows and when, and how to change its colors, texts, and icons.

## What the update UI is

The update UI is the set of ready-made screens in the `renovo-ui` module: five dialogs for optional updates and one full screen for a forced update, an update the user cannot postpone. The screens follow the update state by themselves. The host app (your app, the one that uses Renovo) adds them once and writes no other update code.

## Why use it

- **No screens to write.** Every state, every failure, the first-time install permission, and the forced update are covered.
- **It works in Compose apps and in XML apps.** The screens are built with Compose, and an XML app needs no Compose code of its own.
- **It handles the details**: English and Azerbaijani texts, keyboard and screen reader use, every window size, light and dark.

Use your own screens instead when they must follow your own design beyond colors, texts, and icons. See [Your own screens with Jetpack Compose](Your-own-screens-with-Jetpack-Compose) or [Your own screens with XML layouts](Your-own-screens-with-XML-layouts).

## How to add it

Add `io.lightine.renovo:renovo-ui` and start Renovo with `Renovo.init` in your `Application` class, as the README shows in [Path 1](https://github.com/lightine-io/renovo#path-1-ready-made-screens-in-a-compose-app) and [Path 2](https://github.com/lightine-io/renovo#path-2-ready-made-screens-in-an-xml-app). Then add the update UI to each activity a user can stay in for long.

**In a Compose app**, wrap your content in `RenovoUpdateHost`, inside your theme. **Example.** Replace `AppTheme` and `AppContent` with yours.

```kotlin
// In MainActivity.onCreate. Import io.lightine.renovo.ui.RenovoUpdateHost.
setContent { AppTheme { RenovoUpdateHost { AppContent() } } }
```

**In an XML app**, call `Renovo.attachUi(this)` in `onCreate`, after `setContentView`. The activity must be a `ComponentActivity`; every `AppCompatActivity` is one.

```kotlin
// In MainActivity.onCreate. Import io.lightine.renovo.Renovo and io.lightine.renovo.ui.attachUi.
setContentView(R.layout.activity_main)
Renovo.attachUi(this)
```

Call it every time the activity is created, so the update UI comes back after a rotation. A second call for the same activity does nothing.

## What each screen shows

| Screen | Shows when | Content | Buttons |
|---|---|---|---|
| Update available | `Available`: a newer optional version is not downloaded yet, with `autoDownload = false` or after the user cancelled the download. | Download icon, "Update available", and a body with the version. When there are release notes, a "What's new" card with the notes and a line with the version and its size. Without release notes the size is not shown. | "Later", "Update" |
| Downloading | `Downloading` with `userInitiated = true`. A background download shows nothing. | "Downloading update", a short text, the progress bar, and the percent with "12 MB of 24 MB" when the size is known. | "Hide" |
| Ready to install | `ReadyToInstall`, while `canInstallNow` returns `true` and the activity is started. | Verified icon, "Ready to install", a note that the app closes while it installs, and "Verified - file is intact and from the same publisher". | "Not now", "Install" |
| Permission | `PermissionNeeded`. | "Allow this app to update itself", three numbered steps, and a picture of the switch to turn on. On Android 7, step 2 names the device-wide "unknown sources" setting. | "Cancel", "Open settings" |
| Update not installed | `Failed` with `userInitiated = true`. A failed background check shows nothing. | Error icon, "Update not installed", a body, and "Reason: ..." in a card. | "Close", "Try again" |
| Forced update | `Required`, whatever its step. | A full screen with "Update required", the installed and required versions, and then the part for the step. See [Forced updates](Forced-updates). | Depends on the step. Never a way out. |

Details:

- **The body of "Update not installed"** says the file did not pass the safety check for `HashMismatch`, `SignatureMismatch`, and `NotNewer`. For every other reason it says the update could not be completed. Both add that the current version keeps working.
- **"Try again"** checks again when the failure came from a check, and downloads again otherwise.
- **"Ready to install" asks `canInstallNow`** when the dialog is about to show, and again every time the activity resumes. So when your app allows the install again, the dialog appears at the next resume.
- **States without a screen:** `Idle`, `Checking`, `UpToDate`, `Unsupported`, `WaitingForNetwork`, and `Installing` of an optional update show nothing. Android shows its own install confirmation.
- **The "Update ready" notification** opens the host app's launcher activity. The update UI then shows "Ready to install", unless the user already chose "Not now" for that version in the same process.

## What the buttons remember

| Choice | Remembered for | Until |
|---|---|---|
| "Later" | That version code | The process ends. |
| "Not now" | That version code | The process ends. |
| "Cancel" on the permission dialog | That version code | The process ends. |
| "Hide" | That download | The download ends. A download that waits for a network and then goes on stays hidden. |
| "Close" | That failure | The state moves on from that failure. A new failure shows again. |

- **"The process ends" usually means the next app start.** Leaving the app and coming back does not end the process, so the choice usually holds. When Android ends the process, the dialog asks again.
- **A newer version asks again**, because every choice is kept with its version code.
- **Rotation, resizing, folding, and unfolding** never bring back a dialog the user put away, and never restart a download.
- **Several activities share the choices.** The update UI appears only in the activity that resumed last and has `RenovoUpdateHost` or called `attachUi`. When the user opens a second activity, it does not show the dialog again.

## Theming

The update UI picks its colors by the first rule that applies:

1. **`RenovoUpdateHost` inside your `MaterialTheme`**, without `colorSchemes`: your color scheme, typography, and shapes. Your theme already chose light or dark, so the `ui { }` settings are ignored.
2. **`colorSchemes` passed** to `RenovoUpdateHost` or `Renovo.attachUi`: its `light` or `dark` scheme. `ui { themeMode }` chooses which one.
3. **`ui { dynamicColor = true }`** (the default) on Android 12 or later: colors from the wallpaper, called dynamic color.
4. **Otherwise** the Material 3 baseline colors.

`attachUi` has no Compose theme to inherit, so it always starts at rule 2. `ui { themeMode }` is `ThemeMode.System` by default, which follows the device's dark mode. `ThemeMode.Light` and `ThemeMode.Dark` fix it.

**Example.** Brand colors in an XML app, always light, no wallpaper colors. Replace the URL and the color with yours.

```kotlin
// In Application.onCreate:
Renovo.init(this) {
    versionUrl = "https://example.com/app/version.json"
    ui { themeMode = ThemeMode.Light; dynamicColor = false }
}

// In the activity's onCreate, after setContentView:
Renovo.attachUi(this, colorSchemes = RenovoColorSchemes(light = lightColorScheme(primary = Color(0xFF00658E)), dark = darkColorScheme()))
```

The color roles the update UI uses, so you know what to set: `surfaceContainerHigh` for dialogs, `surface` for the forced update screen, `primary` and `onPrimary` for main buttons, `primaryContainer` and `onPrimaryContainer` for icon tiles, `surfaceContainerLow` for the inner cards and the version line, `onSurface` and `onSurfaceVariant` for text, `outline` for the mobile data button, `errorContainer` and `error` for failures, and the opacity of `scrim` for the dim behind dialogs (Android always dims with black).

**The one blind spot.** Compose cannot tell whether a `MaterialTheme` surrounds the update UI. Renovo assumes one does when the color scheme differs from the Material 3 baseline light scheme. A host theme that uses exactly that baseline light scheme therefore looks like no theme at all. The update UI then follows `ui { }`: in dark mode it turns dark, and on Android 12 and later it uses the wallpaper colors, while your app stays light. To avoid it, pass `colorSchemes`, or set `ui { themeMode = ThemeMode.Light; dynamicColor = false }`.

## Changing texts

Every text is an Android string resource. Define a string with the same name in your app, and Android uses yours, because app resources take precedence over library resources. Keep the placeholders (`%1$s`, `%2$s`), and change every language you support, or those devices keep the original.

**Example.** Replace the text with yours.

```xml
<!-- res/values/strings.xml of the host app -->
<string name="renovo_ui_forced_headline">Please update to continue</string>
```

These are all the names a host app may override:

| Where | Names |
|---|---|
| Update available | `renovo_ui_available_headline`, `renovo_ui_available_body` (`%1$s` version), `renovo_ui_whats_new`, `renovo_ui_version_line` (`%1$s` version, `%2$s` size), `renovo_ui_version_line_no_size` (`%1$s`), `renovo_ui_later`, `renovo_ui_update`, `renovo_ui_keyboard_hint` |
| Downloading | `renovo_ui_downloading_headline`, `renovo_ui_downloading_body`, `renovo_ui_download_size` (`%1$s` done, `%2$s` total), `renovo_ui_hide`, `renovo_ui_download_progress_description` (`%1$s` percent) |
| Ready to install | `renovo_ui_ready_headline`, `renovo_ui_ready_body` (`%1$s`), `renovo_ui_ready_verified`, `renovo_ui_not_now`, `renovo_ui_install` |
| Permission | `renovo_ui_permission_headline`, `renovo_ui_permission_body`, `renovo_ui_permission_step_1`, `renovo_ui_permission_step_2`, `renovo_ui_permission_step_2_legacy` (Android 7), `renovo_ui_permission_step_3`, `renovo_ui_permission_switch_label`, `renovo_ui_cancel`, `renovo_ui_open_settings` |
| Forced update | `renovo_ui_forced_headline`, `renovo_ui_forced_body`, `renovo_ui_forced_installed`, `renovo_ui_forced_required`, `renovo_ui_update_now`, `renovo_ui_forced_offline_note`, `renovo_ui_forced_progress_label`, `renovo_ui_forced_installing_label`, `renovo_ui_forced_waiting_note` (Wi-Fi), `renovo_ui_forced_waiting_note_any_network`, `renovo_ui_forced_mobile_data_button` (`%1$s` size), `renovo_ui_forced_mobile_data_button_no_size`, `renovo_ui_unsupported_body` |
| Update not installed | `renovo_ui_failed_headline`, `renovo_ui_failed_body_verification`, `renovo_ui_failed_body_general`, `renovo_ui_failed_reason_label`, `renovo_ui_failed_reason_network`, `renovo_ui_failed_reason_hash`, `renovo_ui_failed_reason_signature`, `renovo_ui_failed_reason_storage`, `renovo_ui_failed_reason_rejected`, `renovo_ui_failed_reason_cancelled`, `renovo_ui_failed_reason_parse`, `renovo_ui_failed_reason_not_newer`, `renovo_ui_close`, `renovo_ui_try_again` |
| Notifications (`renovo-core`) | `renovo_notification_channel_name`, `renovo_notification_ready_title`, `renovo_notification_ready_text` (`%1$s` version), `renovo_download_channel_name`, `renovo_download_notification_title`, `renovo_download_notification_progress` (`%1$s` done, `%2$s` total) |

The cancel button of the download notification uses Android's own "Cancel" text, which has no Renovo name.

## Changing icons

The icons are vector drawables. Define a drawable with the same name in your app, for example `res/drawable/renovo_ic_verified.xml`. Only the shape matters: the update UI tints its icons with theme colors, and Android draws a notification small icon as a mask.

| Drawable | Used in |
|---|---|
| `renovo_ic_update_ready` | Small icon of the "Update ready" notification. |
| `renovo_ic_download` | Small icon of the download notification, the "Update available" icon tile, and the picture on the forced update screen. Both modules ship it, and your drawable replaces it everywhere. |
| `renovo_ic_verified` | Icon tile of "Ready to install". |
| `renovo_ic_check` | The check mark next to "Verified". |
| `renovo_ic_error` | Icon tile of "Update not installed" and the reason card on the forced update screen. |

## Adding a language

Renovo ships English, the default, and Azerbaijani. A device in any other language sees English. To add a language, define every name from the table above in the host app's folder for that language, such as `res/values-de/strings.xml`.

**Example** for German. Replace the language folder and the texts with yours.

```xml
<resources>
    <string name="renovo_ui_later">Später</string>
    <string name="renovo_ui_update">Aktualisieren</string>
    <!-- ...and every other name in the table -->
</resources>
```

Add the same language code to `releaseNotes` in the version file, so the release notes match. Renovo picks the release notes for the device language, then `en`, then the first entry.

Resource names are not part of the checked public API. After you upgrade Renovo, compare your overrides with the library's `strings.xml`. See [Versioning policy](Versioning-policy).

## Keyboard, screen readers, and window sizes

### Keyboard

- When a dialog opens, its main button has the focus. Enter runs the main action, unless the user moved the focus to another button: then Enter presses that button.
- Esc, Back, and a tap outside the dialog do the same as the dismiss button: "Later", "Hide", "Not now", "Cancel", or "Close".
- On a window at least 840dp wide with a hardware keyboard attached, the "Update available" dialog shows a hint line: "Enter to update - Esc for later".
- **The forced update screen ignores Esc, Back, and a tap outside.** When a step has a main button ("Update now", "Open settings", or "Try again"), that button takes the focus. The screen draws in its own window, so the focus cannot move to the host app behind it.

### Screen readers

- Headlines are marked as headings, so a screen reader can jump between them.
- Icons are decoration and are not read. The text carries the meaning.
- The progress bar announces "Download progress, 42 percent", rounded down, so it never says 100 before the end. When the size is unknown, or while installing, the bar is indeterminate.
- "Reason: no connection" and "Installed 1.6.2" are each read as one phrase.
- The forced update screen is a separate window, so a screen reader stays inside it.
- Buttons are at least 48dp tall. With a large font size, buttons wrap to a second line and the text scrolls, so the buttons stay on screen.

### Window sizes

The layout follows the window width, never the device type. Nothing is locked to one orientation.

| Window width | Dialogs | Forced update screen |
|---|---|---|
| Compact, below 600dp | The window width minus 24dp on each side. | One column. |
| Medium, 600 to 839dp | 440dp wide. | One centered column, at most 420dp wide. |
| Expanded, 840dp and wider | Up to 560dp wide. | Two columns: the picture beside a 480dp text column. |

The permission step of the forced update screen has a tighter layout on a compact window that is less than 740dp tall, so "Open settings" fits without scrolling. Every screen keeps clear of the status bar, the navigation bar, display cutouts, and the on-screen keyboard.
