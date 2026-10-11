# Versioning policy

This page is for developers who depend on Renovo and upgrade it; at the end you know what a Renovo version number promises, what counts as a breaking change, and how to move the host app (your app, the one that uses Renovo) from one Renovo version to the next.

## Semantic versioning

Renovo follows [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html). A version has three numbers, `MAJOR.MINOR.PATCH`:

| Part | Raised when | What you need to do |
|---|---|---|
| `PATCH`, such as 1.2.3 to 1.2.4 | A bug is fixed and the public API does not change. | Upgrade. |
| `MINOR`, such as 1.2.4 to 1.3.0 | Something is added, and everything that compiled before still compiles and runs. | Upgrade, and read the changelog for new settings you may want. |
| `MAJOR`, such as 1.3.0 to 2.0.0 | Something in the public API changes or goes away. | Read the changelog and change your code where it says. |

## One version for both modules

`renovo-core` and `renovo-ui` are always released together, with the same version number. `renovo-ui` depends on the `renovo-core` of its own release.

- Use the same version for both. If you declare only `renovo-ui`, it brings the matching `renovo-core` with it.
- Do not mix versions, for example `renovo-ui` 1.3.0 with `renovo-core` 1.2.0. The two modules are tested only as a pair.

**Example.** Replace `1.0.0` with the version you use.

```kotlin
dependencies {
    implementation("io.lightine.renovo:renovo-ui:1.0.0") // brings renovo-core 1.0.0
}
```

With a version catalog, declare one version and use it for both. **Example.** Replace `1.0.0` with the version you use.

```toml
[versions]
renovo = "1.0.0"

[libraries]
renovo-core = { module = "io.lightine.renovo:renovo-core", version.ref = "renovo" }
renovo-ui = { module = "io.lightine.renovo:renovo-ui", version.ref = "renovo" }
```

## What counts as a breaking change

The public API is everything a host app can call or reference from Kotlin or Java: the classes, functions, properties, and their signatures. It is written down in two API dump files in the repository, `renovo-core/api/renovo-core.api` and `renovo-ui/api/renovo-ui.api`. Every build compares the code with these files, so a change to the public API cannot slip into a release by accident.

**Breaking**, which needs a new major version from 1.0.0 on:

- A public class, function, property, or enum entry is removed or renamed.
- A signature in the API dumps changes, such as a parameter type or a return type.
- A documented behavior changes in a way that breaks correct host code, for example a setting that changes its meaning.

**Not breaking:**

- **Resource names.** The names of strings and drawables, such as `renovo_ui_later` or `renovo_ic_download`, are not part of the API dumps. A release can rename, add, or remove one. Check your overrides after every upgrade, see [The update UI](The-update-UI#changing-texts).
- **Default texts and their wording**, in every language.
- **Log messages.** Their text can change in any release. Do not parse them.
- **Internal classes.** Everything in the `internal` packages, and every Kotlin `internal` declaration, is not part of the API.
- **Look and layout** of the update UI, as long as each screen keeps its purpose and its buttons.

**Additions that need your attention.** `UpdateState`, `UpdateStep`, and `FailureReason` are closed sets: a sealed interface and an enum. A new state, step, or reason is an addition in the API dump, but a `when` over them without an `else` branch stops compiling until you handle it. That is on purpose: the compiler shows you every place that must decide what the new case means. The changelog lists such additions.

## The changelog

The changelog is `CHANGELOG.md` in the repository, in the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.

- Every change that reaches the main branch adds a line under `[Unreleased]`. A check on each pull request fails when the changelog is not touched, unless the pull request is marked as needing no entry, for trivial changes only.
- Lines are grouped by kind: `Added`, `Changed`, `Fixed`, and the other groups of the format when they apply.
- At a release, the `[Unreleased]` section becomes the section of the new version, such as `## [0.2.0]`. The GitHub release of that version shows the same section, under the install lines.
- Each line says what changes for the host app, in plain words, not which file changed.

## How to upgrade

1. **Read the changelog** from your current version up to the new one. Look for `Changed` and `Removed` entries first.
2. **Raise the version** of both modules, or of `renovo-ui` alone if that is all you declare.
3. **Build.** A compile error in a `when` over `UpdateState`, `UpdateStep`, or `FailureReason` means a new case. Decide what it shows.
4. **Check your resource overrides.** Compare your `renovo_ui_` and `renovo_` strings and drawables with the library's `strings.xml` and drawables. A renamed resource silently falls back to the library's text.
5. **Check the requirements.** A new release can raise the `compileSdk`, the Kotlin version, or the Compose version it needs. The README lists them under [Reference](https://github.com/lightine-io/renovo#reference).
6. **Test one update end to end** on a device: install the old build of your app, publish a version file for the new build, and let Renovo install it.

What you do not need to do:

- **Migrate Renovo's saved state.** Renovo keeps a small saved state on the device, such as a download in progress. A newer Renovo reads the state an older one saved, and ignores fields it does not know. If it ever cannot read a saved state, it drops it, logs that, and starts again with a fresh check.
- **Change the version file.** Renovo ignores unknown fields in the version file, so the format can grow without breaking older host apps.

## Which versions to keep in the field

A forced update or an optional one reaches devices only through the Renovo version inside the app they run now. A new Renovo release does nothing for devices that have not installed a host app built with it. If a Renovo release fixes something that matters for updates themselves, ship a host app release with it as soon as you can, and consider `minSupportedVersionCode` to move old installations forward. See [Forced updates](Forced-updates).
