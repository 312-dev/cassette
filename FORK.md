# 312-dev fork of Cassette

This is a personal fork of [CassetteLab/cassette](https://github.com/CassetteLab/cassette), a
Swift-native Subsonic/OpenSubsonic music client. It tracks upstream `main` and adds the open
upstream pull requests that were reviewed and judged correct and worth having, mainly for the
macOS app. Nothing here is sent back upstream; each PR is merged with a merge commit so the
original authors keep authorship. The `upstream` remote points at CassetteLab/cassette.

Base: upstream `main` at `aed1663` (Merge pull request #136), integrated 2026-12-13.

## Merged upstream PRs

| PR | Title | Author |
|---|---|---|
| #137 | fix(player): stop endless buffering when the server goes away | whoisdennis |
| #138 | fix(cache): play and seek Opus downloads and cached streams | whoisdennis |
| #139 | fix: restore cross-device playback on devices without history | fcannizzaro |
| #143 | fix: load and refresh library scopes reliably | roshansada |
| #145 | i18n: localize hardcoded English and unify zh-Hans terminology | chaichai312 |
| #152 | fix(macOS): handle spacebar playback before focused controls | francisqureshi |
| #153 | fix(macOS): keep final tracks above the floating player | francisqureshi |
| #154 | fix(macOS): artist biography overflow | francisqureshi |
| #155 | fix(macOS): Link album headers to the artist page | francisqureshi |
| #156 | fix(macos): prevent accidental window dragging from Now Playing controls | Juhao73692 |
| #157 | fix(macos): prevent background hover in Now Playing | Juhao73692 |
| #159 | fix(home): keep the Library section on a wide iPhone | mikuta0407 |
| #161 | fix(player): inject the app environment into the full player cover | jqqqqqqqqqq |
| #163 | fix(artwork): send the server's custom headers with cover fetches | jqqqqqqqqqq |

Conflicts resolved during the merge:

- #161 and #137 both changed the iOS full player covers in `MainTabView.swift`. #137 adds
  `.toastOverlay()`, which reads `ToastService` from the environment, and #161 re-injects that
  environment. The overlay is applied inside #161's `fullPlayer` helper, below the injection,
  so it gets the same environment.
- #163 and #143 both edited the default implementations in `LibraryServiceProtocol.swift`. Both
  were kept: #163's `coverArtRequest(id:size:)` default and #143's `reloadMusicFolderScope(_:)`
  signature.

## Skipped upstream PRs

| PR | Title | Author | Reason |
|---|---|---|---|
| #148 | fix(macos): improve button hit targets and add title bar double-click zoom | bjarniivarsson | Goes well past its title: it also removes the glass button styling from detail toolbars and adds an app-wide swipe-back monitor that treats any two-finger rightward scroll as Back, so scrolling a horizontal album row can pop navigation. The double-click monitor also swallows double clicks on anything in the top 52 points and calls a private `_zoomFill:` selector. |

## Building the macOS app

The project is set up for the upstream team's signing identity, and both the app and the widget
extension carry an App Group entitlement, which Xcode refuses to sign without a development
certificate. For a local build, build unsigned and sign ad hoc afterwards:

```sh
xcodebuild -project Cassette.xcodeproj -scheme Cassette \
  -destination 'generic/platform=macOS' -configuration Release \
  -derivedDataPath build/DerivedData CODE_SIGNING_ALLOWED=NO build

APP=build/DerivedData/Build/Products/Release/Cassette.app
codesign --force -s - "$APP/Contents/Frameworks/ogg.framework"
codesign --force -s - "$APP/Contents/Frameworks/vorbis.framework"
# The widget's entitlements file lacks the sandbox keys Xcode adds from build settings.
cp fr.mathieu-dubart.CassetteWidgetsExtension.entitlements /tmp/widget.entitlements
/usr/libexec/PlistBuddy -c "Add :com.apple.security.app-sandbox bool true" \
  -c "Add :com.apple.security.files.user-selected.read-only bool true" /tmp/widget.entitlements
codesign --force -s - --entitlements /tmp/widget.entitlements \
  "$APP/Contents/PlugIns/fr.mathieu-dubart.CassetteWidgetsExtension.appex"
cp Cassette/Cassette-macOS.entitlements /tmp/app.entitlements
/usr/libexec/PlistBuddy -c "Add :com.apple.security.files.user-selected.read-only bool true" /tmp/app.entitlements
codesign --force -s - --entitlements /tmp/app.entitlements "$APP"
codesign --verify --deep --strict "$APP"
ditto "$APP" /Applications/Cassette.app
```

Unit tests run on macOS without signing:

```sh
xcodebuild -project Cassette.xcodeproj -scheme CassetteTests \
  -destination 'platform=macOS' -configuration Debug CODE_SIGNING_ALLOWED=NO test
```

Upstream's own build and contribution rules are in [CONTRIBUTING.md](CONTRIBUTING.md).
