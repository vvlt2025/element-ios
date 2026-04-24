# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project context

Element iOS ("Riot") is a Matrix client for iOS. It is the previous-generation client — in maintenance mode (security updates only, no new features). It is based on [MatrixSDK](https://github.com/matrix-org/matrix-ios-sdk), which is vendored as a git submodule at `matrix-ios-sdk/`. The next-generation app lives in the separate `element-x-ios` repo.

Primary language: Swift 5.x, with significant legacy Objective-C in the `Riot/` target (note `Riot-Bridging-Header.h`, `LegacyAppDelegate.m`). Minimum iOS deployment target: **iOS 15.0**. The active development branch is `develop` (not `main`/`master`).

## Project generation and dependencies

`Riot.xcodeproj` is **not checked in**. It must be generated before the workspace can be opened. Do not hand-edit the xcodeproj; any changes must come from `project.yml` + per-target `target.yml` files.

```sh
xcodegen                    # generates Riot.xcodeproj from project.yml
pod install                 # installs CocoaPods deps into Riot.xcworkspace
open Riot.xcworkspace       # always work in the workspace, never the xcodeproj
```

`./setup_project.sh` runs the two commands above in one shot and, when the `Podfile` is clean, runs `fastlane point_dependencies_to_same_feature` to align the MatrixSDK pod version with the current git branch.

Tooling is pinned:
- **Xcode 16.3** (enforced in `fastlane/Fastfile`'s `before_all`).
- **XcodeGen 2.39.0** via Mint (`mint run yonaskolb/XcodeGen@2.39.0`).
- `brew bundle` installs `mint` and `sentry-cli` (see `Brewfile`).
- Use `bundle exec` for Ruby tools (CocoaPods, fastlane) to match `Gemfile.lock`.

### MatrixSDK version selection

`Podfile` controls which MatrixSDK is linked via `$matrixSDKVersion`:
- Default: a published CocoaPods version (for release builds).
- `{:branch => 'develop'}` or any branch name to track a remote branch.
- `:local` to use `../matrix-ios-sdk` on disk (requires checking out the sibling repo and using compatible branches). Also note the `matrix-ios-sdk/` submodule inside this repo.

Re-run `pod install` after changing `$matrixSDKVersion`. The CI `Reset MatrixSDK pod` step (`rm -rf Pods/MatrixSDK`) exists so cached Pods don't pin stale SDK code — do the same locally when switching SDK versions.

## Build, test, and lint

All of these are thin wrappers around `xcodebuild`; prefer them over raw xcodebuild so behaviour matches CI.

```sh
bundle exec fastlane build     # simulator build of the Riot scheme (used by ci-build.yml)
bundle exec fastlane test      # runs RiotSwiftUI + Riot unit-test schemes, code coverage, slather
bundle exec fastlane uitest    # RiotSwiftUITests scheme on iPhone 15 simulator
bundle exec fastlane alpha     # Diawi ad-hoc build via the "Alpha" app variant
bundle exec fastlane app_store build_number:<n>  # App Store IPA (needs SENTRY_AUTH_TOKEN)
```

Running a single test file/case: use Xcode's Test navigator, or
```sh
xcodebuild test -workspace Riot.xcworkspace -scheme Riot \
    -destination 'platform=iOS Simulator,name=iPhone 15' \
    -only-testing:RiotTests/<TestClass>/<testMethod>
```
Swap the scheme for `RiotSwiftUI` when targeting a SwiftUI unit test, or `RiotSwiftUITests` for UI tests.

Lint/format:
- **SwiftLint** runs as an Xcode build phase (`${PODS_ROOT}/SwiftLint/swiftlint`) using `.swiftlint.yml`. Custom rules make `NSLog`, `print`, `println`, and `os_log` compile errors — always use `MXLog` instead.
- **SwiftFormat** config is in `.swiftformat`. Notably, it *excludes* most of the source tree (`Riot`, `RiotNSE`, `RiotTests`, `CommonKit`, `DesignKit`, `Tools`, etc.) — running `swiftformat .` will mostly be a no-op. Follow SwiftLint's rules as the authoritative style check.
- **locheck** runs as a build phase against `Riot/Assets` to catch localisation issues.

## Code generation (SwiftGen)

`Riot/Generated/` is SwiftGen output and **must not be hand-edited** (it's excluded from SwiftLint). A `🛠 SwiftGen` build phase regenerates it from `Tools/SwiftGen/swiftgen-config.yml`:
- `Images.swift` ← `Assets/Images.xcassets` + `Assets/SharedImages.xcassets`
- `Strings.swift` ← `Assets/en.lproj/Vector.strings` (class `VectorL10n`)
- `UntranslatedStrings.swift` ← `Assets/en.lproj/Untranslated.strings`
- `Storyboards.swift` ← all storyboards under `Modules/` (plus template buildables)

When adding a string, add it to `Vector.strings` (or `Untranslated.strings` for dev-only strings) and build — do not write to `Strings.swift` directly. Non-English translations are managed on Weblate, not in PRs.

## Architecture

### Targets (wired via `project.yml` + per-module `target.yml`)

- **Riot** — main iOS app. Contains both Objective-C and Swift. Largest target.
- **RiotNSE** — Notification Service Extension (push decryption/formatting).
- **BroadcastUploadExtension** — live audio broadcast upload extension.
- **RiotSwiftUI** — SwiftUI framework target; new screens live here and are consumed by the main app. Has its own `targetUnitTests.yml` and `targetUITests.yml`.
- **CommonKit** — small framework of cross-target utilities (with its own unit-test target).
- **DesignKit** — theming/colours/fonts framework (nested `colors`/`fonts` on themes). UIKit screens use the legacy `Riot/Managers/Theme/Themes`; SwiftUI and newer UIKit screens use DesignKit.
- **RiotShareExtension** and **SiriIntents** targets are intentionally **disabled** in `project.yml` and `Podfile` (crypto corruption — see issue #7618). Don't re-enable them casually.

### Two screen patterns — know which you're in

1. **UIKit MVVM-Coordinator** (legacy, still dominant). Lives under `Riot/Modules/<Feature>/`. Each screen has `Coordinator`, `CoordinatorType`, `ViewAction`, `ViewController(.storyboard)`, `ViewModel`, `ViewModelType`, `ViewState`. Flow/root coordinators have a `BridgePresenter` so Objective-C callers can present them.
2. **SwiftUI** (new work). Lives under `RiotSwiftUI/Modules/<Feature>/`. Same MVVM-C shape but SwiftUI views. These are compiled both into the `RiotSwiftUI` framework and (via `project.yml` `sources`) directly into the `Riot` target — hence the `excludes: "**/Test/**"` and `Common/Locale/LocaleProvider.swift`.

Use the generator scripts in `Tools/Templates/` to scaffold either kind — they produce files that build out of the box:
```sh
./Tools/Templates/createScreen.sh          <folder> <ScreenName>        # UIKit MVVM-C screen
./Tools/Templates/createSimpleScreen.sh    <folder> <ScreenName>
./Tools/Templates/createRootCoordinator.sh <folder> <CoordinatorName> [DefaultScreen]
./Tools/Templates/createSwiftUISimpleScreen.sh <folder> <ScreenName>
./Tools/Templates/createSwiftUISingleScreen.sh <folder> <ScreenName>
./Tools/Templates/createSwiftUITwoScreen.sh    <folder> <Coord> <First> <Second>
```
After running, import the generated folder into Xcode (or re-run `xcodegen`).

### Composition

- `Riot/Modules/Application/AppDelegate.swift` + `LegacyAppDelegate.m` form the app entry. `AppCoordinator` is the root coordinator, backed by `RootRouter` / `NavigationRouter` (see `Riot/Routers/`).
- `Riot/Managers/` holds long-lived singletons/services (Theme, Call, PushNotification, KeyValueStorage, UserSessions, Widgets, ...). Treat these as the composition root for cross-cutting concerns.
- `Config/BuildSettings.swift` is the flag panel for enabling/disabling features, default homeserver, VoIP config, and UI gating. Fork-style customisation goes here (see `docs/Customisation.md`).
- `Config/AppIdentifiers.xcconfig` holds bundle/app-group/app-name. `Variants/` defines build variants (e.g. `Alpha`) applied via `Variants/setup_app_variant.sh`.

## Conventions

- **Logging**: always `MXLog` (SwiftLint bans `NSLog`, `print`, `println`, `os_log`).
- **Base branch**: PRs target `develop`.
- **Changelog**: every PR adds a file in `changelog.d/` per `towncrier.toml` (categories: `feature`, `change`, `bugfix`, `api`, `i18n`, `build`, `doc`, `wip`, `misc`). Filenames like `1234.bugfix` where `1234` is the issue/PR number.
- **Sign-off** is required on commits (matrix-org contributing convention).
- **Accessibility + dark/light theme + iPhone/iPad/portrait/landscape** are part of the PR checklist for UI changes (`.github/PULL_REQUEST_TEMPLATE.md`).
- SwiftLint rule relaxations of note (`.swiftlint.yml`): `line_length` warning at 250, `file_length` warning at 800, `type_body_length` warning at 700, `function_body_length` warning at 100, `identifier_name` disabled, `inclusive_language` disabled pending `MasterTabBarController` refactor. Opt-in: `force_unwrapping`, `private_action`, `explicit_init`.
- Don't edit `Riot/Generated/` — regenerate via SwiftGen (build phase does it automatically).
- Don't edit `Riot.xcodeproj` — regenerate via XcodeGen.
