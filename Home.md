# Renovo wiki

Renovo is a Kotlin library that lets an Android app installed from an APK file, outside the Play Store, update itself. This wiki goes deeper than the README: how to host the version file, how the update state works when you draw your own screens, how the update UI behaves, and what to do when something goes wrong. Every page assumes you have read the [quick start](https://github.com/lightine-io/renovo#quick-start) and have Renovo running.

## Words used in this wiki

- **Host app** - your app, the one that uses Renovo.
- **Version file** - the small JSON document on your server that describes the latest version.
- **Forced update** - an update the user cannot postpone. The host app stays blocked until it is installed.
- **Update UI** - the ready-made screens in the `renovo-ui` module: dialogs for optional updates and a full screen for forced updates.

## Pages

- [Hosting the version file](Hosting-the-version-file) - which HTTP headers matter, how resumed downloads work, redirects, caching, and a version source with a staged rollout on your own backend.
- [Core without the UI](Core-without-the-UI) - every update state, step, and failure reason, with the right message and action, and complete screens of your own in Compose and in Views.
- [The update UI](The-update-UI) - what each dialog and the forced update screen show, what the buttons remember, keyboard and screen reader use, window sizes, theming, and overriding texts and icons.
- [Forced updates](Forced-updates) - `mandatory` versus `minSupportedVersionCode`, what the user sees step by step, networks, offline use, and when to use a forced update at all.
- [Signing and verification](Signing-and-verification) - what Renovo checks before an install, which failure each check reports, how to rotate a signing key safely, Play Protect, and Google developer verification.
- [Troubleshooting](Troubleshooting) - symptoms, causes, and fixes, and how to read Renovo's log.
- [Versioning policy](Versioning-policy) - what a version number promises, what counts as a breaking change, and how to upgrade.

## Where to start

- New to Renovo: follow the [quick start](https://github.com/lightine-io/renovo#quick-start) in the README, then read [Hosting the version file](Hosting-the-version-file).
- Building your own screens: read [Core without the UI](Core-without-the-UI).
- Something does not work: go to [Troubleshooting](Troubleshooting) and turn on logging first.

The README stays the reference for the [version file format](https://github.com/lightine-io/renovo#the-version-file), every [setting](https://github.com/lightine-io/renovo#settings-reference), and the [update state reference](https://github.com/lightine-io/renovo#update-state-reference). The wiki links to it instead of repeating it.

Found a mistake on a page? Open an issue at [github.com/lightine-io/renovo/issues](https://github.com/lightine-io/renovo/issues).
