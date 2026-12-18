# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot and others) working in this repository.

This is the source of `tenjin_plugin`, the Flutter plugin published on pub.dev that wraps the native Tenjin Android SDK (Maven `com.tenjin:android-sdk`) and iOS SDK (CocoaPods `TenjinSDK` / SPM `tenjin-ios-sdk`). App developers add it from pub.dev; the plugin itself is a thin Dart API plus Kotlin and Swift bridges, and the native SDKs are closed-source binaries pulled in as dependencies. `README.md` and `SUBSCRIPTIONS_TRACKING.md` are the customer-facing integration docs.

## Commands

Run from the repo root unless noted. On every PR, `.github/workflows/pr-validation.yml` runs `flutter test` and `cd example && flutter build apk --debug`; it does not run analysis or an iOS build. The other workflows release and publish.

- `flutter pub get` (and anything that runs it implicitly: `flutter test`, `build`, `run`, `pub publish --dry-run`) — resolves the plugin and `example/`. Recent Flutter versions rewrite `analysis_options.yaml`, `example/analysis_options.yaml` (adding `analyzer.exclude`) and `pubspec.lock` as a side effect. Revert those unless the change is intended.
- `flutter analyze --no-fatal-infos` — analyzes `lib/` and `example/lib/`. The baseline has info-level lints only (`avoid_print`, `prefer_final_locals`, `avoid_void_async`, …) and no warnings/errors; plain `flutter analyze` exits 1 because of those infos. Don't add warnings or errors; don't add new infos in code you write.
- `dart format <file>` — the existing `lib/tenjin_sdk.dart` and `example/lib/main.dart` are not format-clean, so formatting a whole file produces an unrelated diff. Format new code in dart-format style, reformat existing files only in a separate PR.
- `flutter test` — runs `test/tenjin_sdk_test.dart`, which mocks the `tenjin_plugin` channel and checks how the Dart getters convert native maps and handle `PlatformException`. `cd example && flutter test` runs `example/test/widget_test.dart`, a stale template test that currently fails (it looks for a `Running on:` text the app no longer renders); CI doesn't run it.
- `cd example && flutter build apk --debug` and `cd example && flutter build ios --simulator --debug` — compile the bridges against the pinned native SDKs. CI runs only the Android build. The example is on Gradle 8.10.2 / AGP 8.7.0, and Flutter 3.50+ requires AGP 9, so the Android build fails on current stable: CI pins Flutter 3.41.9 for it. Use Flutter 3.41.x (for example with `fvm`) for the example until the project moves to AGP 9; don't upgrade Gradle or AGP as a side effect of another change.
- `cd example && flutter run` — the only way to exercise the native calls end to end; needs a device or emulator/simulator and a real SDK key (the example uses the placeholder `'<SDK-KEY>'` in `example/lib/main.dart` — keep it a placeholder).
- `flutter config --enable-swift-package-manager` / `--no-enable-swift-package-manager` — switch the iOS build between SPM and CocoaPods to test both integration paths. This is a global Flutter setting; restore the previous value afterwards.
- `flutter pub publish --dry-run` — validates the package and lists the files that would be uploaded (does not publish).

## Where things live

- `lib/tenjin_sdk.dart` — the whole public Dart API (`TenjinSDK.instance`). `lib/util/version_helper.dart` holds the plugin version string sent to the native SDKs; release-please updates it.
- `android/src/main/kotlin/com/tenjin_sdk/TenjinSdkPlugin.kt` — Android bridge. Package `com.tenjin_sdk` and class name must match `flutter.plugin.platforms.android` in `pubspec.yaml`.
- `ios/tenjin_plugin/Sources/tenjin_plugin/TenjinSdkPlugin.swift` — iOS bridge, Swift only. This single path is shared by CocoaPods (`s.source_files` in `ios/tenjin_plugin.podspec`) and SPM (`ios/tenjin_plugin/Package.swift`, default target path); moving or renaming it breaks one of them. The old `ios/Classes/` (ObjC header copy) was removed when SPM support landed.
- Native SDK versions are pinned in three places: `android/build.gradle` (`com.tenjin:android-sdk`), `ios/tenjin_plugin.podspec` (`s.dependency 'TenjinSDK'`) and `ios/tenjin_plugin/Package.swift` (`tenjin-ios-sdk`, `exact:`). The podspec and Package.swift must name the same iOS version (both files carry a "keep in sync" comment).
- iOS minimum is declared separately: `s.platform` in the podspec and `platforms` in Package.swift (they differ today). System frameworks are only listed in the podspec.
- `version` in `android/build.gradle` and `s.version` in the podspec are stale leftovers, not the plugin version. The plugin version lives in `pubspec.yaml`.
- `example/` — sample app (`publish_to: 'none'`) depending on the plugin via `path: ../`. Its iOS project is not migrated to SPM; building with SPM enabled may rewrite `example/ios/Runner.xcodeproj/project.pbxproj`.
- `CHANGELOG.md`, `.release-please-manifest.json` — owned by release-please; never hand-edit.

## Architecture

- One `MethodChannel` named `tenjin_plugin`, created in `lib/tenjin_sdk.dart`, `TenjinSdkPlugin.onAttachedToEngine` (Kotlin) and `TenjinSdkPlugin.register(with:)` (Swift). There is no EventChannel and no Dart-side `setMethodCallHandler`.
- Each Dart method calls `_channel.invokeMethod('<name>', {args})`; native code dispatches on the string in `when (call.method)` (Kotlin `onMethodCall`) and `switch call.method` (Swift `handle`) to a private function of the same name, which reads argument keys by string and calls the native SDK. Method names and argument keys are a three-way contract (Dart, Kotlin, Swift); nothing checks them at compile time.
- Name mismatches to know: Dart `initialize(sdkKey:)` and the deprecated `init(apiKey:)` both send method `init` with key `apiKey`; the Swift handler function is named `initialize`. `eventAdImpression*` methods pass the caller's map directly as the arguments (no wrapping key); `eventAdImpressionTradPlusAdInfo` remaps platform-specific TradPlus keys in Dart and then sends `eventAdImpressionTradPlus`.
- Init lifecycle: `init` calls `TenjinSDK.setPluginVersion("flutter", VersionHelper.getVersion())` before `getInstance(...)`; keep that order. Android stores the instance in a `lateinit var instance`, so most calls before `init` throw `UninitializedPropertyAccessException` (the ad-impression handlers swallow it with `printStackTrace`) (returned to Dart as a `PlatformException`); only `handleOpenUrl` checks `::instance.isInitialized`. iOS calls static `TenjinSDK` class methods (or `sharedInstance()`).
- Most Dart methods are fire-and-forget `void` wrappers that don't await the result. Methods returning data (`requestTrackingAuthorization`, `getAttributionInfo`, `getCustomerUserId`, `getAnalyticsInstallationId`, `getUserProfileDictionary`) await it and, except `requestTrackingAuthorization`, catch `PlatformException` and return `null`. `subscriptionWithStoreKit` awaits a `void` result and lets `PlatformException` propagate.
- Native maps arrive with `Object?` keys; Dart converts them to `Map<String, dynamic>` with `key.toString()` (see `getAttributionInfo`).
- Async native callbacks reply later: `getAttributionInfo` (SDK callback), `requestTrackingAuthorization` (ATT completion), `subscriptionWithStoreKit` (Swift `Task` reading StoreKit 2 `Transaction.latest(for:)`, iOS 15+). Every path must call `result` exactly once. Android's `getAttributionInfo` guards a repeated callback with `hasResponded`; keep that pattern.
- Platform-only methods: `requestTrackingAuthorization` returns `true` and `registerAppForAdNetworkAttribution` is a no-op on Android; `subscriptionWithStoreKit` is guarded with `Platform.isIOS` in Dart and returns an error on Android. `transactionWithReceipt` and `subscription` validate the platform-specific arguments in Dart and `print` instead of calling native when they're missing. The three `updatePostbackConversionValue*` methods have no Android branch and no Dart guard, so on Android they raise an unhandled `MissingPluginException`; add a stub if you touch them.
- Logging: Dart uses `print`; Kotlin ad-impression handlers use `e.printStackTrace()`; there is no logger abstraction.

## Adding or changing a public API method

1. `lib/tenjin_sdk.dart`: add the method on `TenjinSDK`, calling `_channel.invokeMethod('<methodName>', {...})`. Return `Future<T?>` and catch `PlatformException` if it returns data; otherwise follow the `void` pattern of its neighbours. Add a `///` doc comment for anything non-obvious (required JSON fields, platform limits).
2. `android/.../TenjinSdkPlugin.kt`: add a `"<methodName>" -> handler(call, result)` branch in `onMethodCall` and the handler. Read args with `call.argument<T>("key")` or the `args` map, validate, call the Android SDK, then `result.success(...)` or `result.error("Error", "...", null)`.
3. `ios/.../TenjinSdkPlugin.swift`: add the `case` in `handle` and a `private func` that guards/`if let`s the args, calls the iOS SDK, and replies `result(nil)` / `result(FlutterError(code: "Error", message: ..., details: nil))`.
4. iOS-only or Android-only method: add an explicit branch on the other platform (stub `result.success(...)` or `result.error(...)`) or guard with `Platform.isIOS`/`isAndroid` in Dart. A missing branch hits `notImplemented`, and because the Dart call isn't awaited the `MissingPluginException` surfaces as an unhandled async error.
5. If the method needs a newer native SDK, bump all three pins (see "Where things live") in the same PR.
6. `example/lib/main.dart`: add a `TextButton` that calls the method (see the `eventAdImpressionCustom` button).
7. `README.md`: document it under "Usage" or "Other methods available" and add it to the table of contents; subscription changes go in `SUBSCRIPTIONS_TRACKING.md`.
8. Run `flutter analyze --no-fatal-infos` and `flutter test`, build the example for both platforms, and call the method from the example on a device/simulator.

## Conventions

- Lints: root `analysis_options.yaml` includes `package:lint/analysis_options_package.yaml` (dev dependency `lint`) with a few rules disabled; `example/analysis_options.yaml` uses `flutter_lints`. `avoid_positional_boolean_parameters: ignore` in the root file does not turn that rule off (it still reports); existing positional `bool` params stay for API compatibility.
- Public API is a singleton: `TenjinSDK.instance`, private constructor. Dart method names follow the native SDK method names (camelCase); channel method names equal the Dart method names except `initialize`/`init` → `init` and `eventAdImpressionTradPlusAdInfo` → `eventAdImpressionTradPlus`.
- Argument keys are camelCase strings; platform-specific keys are prefixed (`iosReceipt`, `androidPurchaseToken`) except the older `transactionWithReceipt`, which sends `purchaseData`, `dataSignature`, `receipt`, `transactionId`.
- Native error replies use code `"Error"` (Swift `getAttributionInfo` uses `"ERROR"`) and a message naming the missing/invalid argument (`"Invalid or missing 'url'"`). Kotlin casts number args as `Integer`/`Double` (Dart `int`/`double` over the standard codec); Swift reads them as `Int`, `Int32`, `Double` or `NSNumber`.
- Don't break or remove public Dart methods; deprecate with `@Deprecated('...')` as done for `init(apiKey:)`.
- Keep code comments minimal and match the surrounding style.

## Gotchas

- **Never set `user_target_xcconfig` in the podspec.** The original podspec excluded `arm64` from `iphonesimulator` builds through `user_target_xcconfig`, which leaked into the consuming app's target and broke Apple Silicon simulator builds; it was removed in 1.9.0 (`fix(ios): stop excluding arm64 from the app's simulator builds`). Besides `pod_target_xcconfig` (scoped to the pod, excludes `i386`), the deprecated `s.xcconfig` still pushes `-ObjC -all_load` into the app target; don't add more app-level settings. SPM never had the setting, so the two paths would also diverge.
- **iOS changes must work under both CocoaPods and SPM.** Per README, SPM is the default from Flutter 3.44; older Flutter uses CocoaPods. Build settings, frameworks and linker flags in the podspec have no SPM equivalent unless added to `Package.swift`.
- **Android `onSucessDeeplink`.** `connect` on Android registers `getDeeplink` and calls `channel.invokeMethod("onSucessDeeplink", ...)` (misspelled) back into Dart, but Dart has no handler and iOS sends nothing. If you add a Dart deeplink callback, wire both platforms and keep the name consistent.
- **Android `eventAdImpression*` handlers never call `result`.** The Dart futures never complete; harmless only because Dart doesn't await them. New handlers should reply.
- **iOS `getAttributionInfo` doesn't reply if the SDK returns neither info nor error,** so an awaiting Dart caller hangs. Android replies with an error on `null`.
- **`transaction` quantity is a `double` in Dart** and is converted with `.toInt()` on Android and read `as? NSInteger` on iOS; `transactionWithReceipt` uses an `int`. Keep the types each side expects when touching these.
- **`setCacheEventSetting` persists on device** across sessions on both platforms (README "Retry/cache events and IAP"); document that behaviour for any similar persisted setting.
- **Native SDK pin bumps** touch `android/build.gradle`, the podspec and `Package.swift` together. Use `feat:` when a native SDK moves a minor or major version (`feat: update Android SDK to 2.1.0 and iOS SDK to 1.21.0`) and `fix:` for a native patch (`fix: update Android SDK to 2.1.1`), so each lands in the CHANGELOG with the matching release.

## Testing and verification

- Before a PR: `flutter analyze --no-fatal-infos` (no new issues), `flutter test`, `cd example && flutter build apk --debug`, `cd example && flutter build ios --simulator --debug` (with SPM on and off for iOS packaging changes), and run the affected methods from the example app.
- `test/tenjin_sdk_test.dart` covers Dart-side behaviour against a mocked channel only; add a case there when you change how a Dart method shapes arguments or results. No native unit tests cover the bridges; `example/ios/RunnerTests` and `example/macos/RunnerTests` are template stubs. Channel behaviour can only be verified on a device or emulator/simulator against the real native SDKs (check events in the Tenjin dashboard's SDK Live / test devices tools, see README "Initialization").
- For packaging changes, run `flutter pub publish --dry-run` and check the file list.
- PR CI (`pr-validation.yml`) runs `flutter test` and the Android example build on Flutter 3.41.9. Analysis, the iOS build and device checks are yours to run.

## Releases and versioning

- release-please (`release-please-config.json`, `release-type: dart`, manifest `.release-please-manifest.json`) runs on every push to `main` and keeps a release PR open that bumps `pubspec.yaml` `version`, the `x-release-please-start-version` block in `lib/util/version_helper.dart` (`extra-files`), the manifest and `CHANGELOG.md`. Never hand-edit these for a release.
- Tags are the bare version (`1.2.3`, no `v`, no component: `include-v-in-tag: false`, `tag-format: ${version}`).
- Merging the release PR creates the tag and GitHub release; the `publish` job in `.github/workflows/release-please.yml` then runs `gh workflow run publish.yml --ref <tag>`, because a tag created with `GITHUB_TOKEN` doesn't trigger other workflows and pub.dev only accepts uploads from a run on the tag.
- `.github/workflows/publish.yml` (also runs on a pushed version tag or manual dispatch) refuses non-tag refs, checks the tag equals `pubspec.yaml` `version`, authenticates to pub.dev with GitHub OIDC (`dart-lang/setup-dart`, no stored credentials) and runs `flutter pub publish --force`. Publishing is maintainer-only: never dispatch `publish.yml` or run `flutter pub publish` without `--dry-run`. pub.dev rejects a version that is already published, so a manual re-run only helps after a failed first upload.
- pub.dev uploads every file not excluded by `.pubignore`, which replaces the root `.gitignore` for pub (nested `.gitignore` files still apply). `.pubignore` repeats the root `.gitignore` rules and adds dev-only root files (`AGENTS.md`, `CLAUDE.md`). Mirror any root `.gitignore` change in `.pubignore`, add new dev-only root files there, and confirm with `flutter pub publish --dry-run`.

## Commits and pull requests

- Conventional Commits with an imperative, lower-case summary: `feat:`, `fix:`, `docs:`, `chore:`, `ci:`, `build:`, `refactor:`, `test:`; scopes are used where useful (`fix(ios):`, `feat(example):`).
- PRs are squash-merged; the PR title becomes the commit on `main` and the CHANGELOG entry. `feat` → minor, `fix` → patch, `!` / `BREAKING CHANGE` → major (release-please defaults; no overrides in `release-please-config.json`). `docs`/`chore`/`ci` don't cut a release.
- Maintainers append a ticket reference in brackets to titles (`... [TENJIN-12345]`); it's optional for external contributors.
- Fill in `.github/pull_request_template.md`: Proposed Changes and Testing Steps (what you ran, on which platforms/devices). Leave the maintainer-only items to maintainers.
- Keep native SDK pin bumps, API additions and docs in the PR that needs them so the CHANGELOG entry is complete.
