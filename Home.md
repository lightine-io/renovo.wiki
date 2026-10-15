# Renovo wiki

This page is for anyone who wants to add Renovo to an app; at the end you know which guide fits your app and where to start.

## What Renovo is

Renovo is a Kotlin library for Android apps that are installed from an APK file, outside the Play Store. With Renovo, such an app checks for a new version, downloads it, verifies it, and installs it by itself. You need no server logic: a small JSON file on any HTTPS host is enough.

The README has the short path: [Choose your path](https://github.com/lightine-io/renovo#choose-your-path). This wiki has the long guides: one page per use case, with complete code, and the details behind each feature.

## Four words used on every page

- **Host app** - your app, the one that uses Renovo.
- **Version file** - the small JSON document on your server that describes the latest version: its version code, its name, and where to download the APK.
- **Forced update** - an update the user cannot postpone. The host app stays blocked until it is installed.
- **Update UI** - the ready-made screens in the `renovo-ui` module: dialogs for optional updates and a full screen for forced updates.

## Find your guide

| Your situation | Read this |
|---|---|
| You want ready-made screens, and your app uses Jetpack Compose. | README [Path 1](https://github.com/lightine-io/renovo#path-1-ready-made-screens-in-a-compose-app), then [The update UI](The-update-UI) |
| You want ready-made screens, and your app uses XML layouts (Views). | README [Path 2](https://github.com/lightine-io/renovo#path-2-ready-made-screens-in-an-xml-app), then [The update UI](The-update-UI) |
| You want to draw your own update screens in Jetpack Compose. | [Your own screens with Jetpack Compose](Your-own-screens-with-Jetpack-Compose) |
| You want to draw your own update screens with XML layouts. | [Your own screens with XML layouts](Your-own-screens-with-XML-layouts) |
| You want to know every update state before you design screens. | [Core without the UI](Core-without-the-UI) |
| You need to put the version file online, or your backend should answer instead. | [Hosting the version file](Hosting-the-version-file) |
| Old versions must stop working. | [Forced updates](Forced-updates) |
| Your app uses React Native or Expo. | [React Native](React-Native) |
| Your app uses Flutter. | [Flutter](Flutter) |
| Your app uses Kotlin Multiplatform, Compose Multiplatform, or another cross-platform tool. | [Other stacks](Other-stacks) |
| You change your signing key, or see "file is from a different publisher". | [Signing and verification](Signing-and-verification) |
| Something does not work. | [Troubleshooting](Troubleshooting) |
| You upgrade Renovo to a new version. | [Versioning policy](Versioning-policy) |

## Where to start

1. **Pick a path** in the README: [Choose your path](https://github.com/lightine-io/renovo#choose-your-path). It gets Renovo running in a few lines.
2. **Put the version file online.** [Hosting the version file](Hosting-the-version-file) shows how, step by step.
3. **Go deeper** with the page from the table above that matches your app.
4. **When something goes wrong**, turn on logging and open [Troubleshooting](Troubleshooting).

Every page stands on its own. You do not need to read another wiki page first.

## Reference material

The README holds the reference material, and the wiki links there instead of repeating it:

- The fields of the version file: [Where the version information comes from](https://github.com/lightine-io/renovo#where-the-version-information-comes-from).
- Every setting, state, step, and failure reason: [Reference](https://github.com/lightine-io/renovo#reference).

Found a mistake on a page? Open an issue at [github.com/lightine-io/renovo/issues](https://github.com/lightine-io/renovo/issues).
