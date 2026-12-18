# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot and others) working in this repository.

This is the source of `react-native-tenjin`, a React Native TurboModule (with old-architecture fallback) that wraps the closed-source native Tenjin SDKs: the `TenjinSDK` CocoaPod on iOS and `com.tenjin:android-sdk` from Maven Central on Android. It ships to npm (React Native app developers install it and autolinking picks up `Tenjin.podspec` and `android/` from `node_modules`). The JS/TS layer is built by react-native-builder-bob; the native code ships as source. `example/` is a Yarn workspace app for manual testing.

## Commands

Yarn 3 (`.yarn/releases`, `nodeLinker: node-modules`); run `yarn install --immutable` first (the repo pins Yarn through `yarnPath`; CI also runs `corepack enable`, which changes the global Node install). CI uses Node 24.

- `yarn lint` — ESLint (`@react-native` + Prettier plugin) over every `js/ts/tsx` file, including `example/`. `yarn lint --fix` applies Prettier.
- `yarn typecheck` — `tsc` with `tsconfig.json` (strict, `noUncheckedIndexedAccess`, `verbatimModuleSyntax`, no emit).
- `yarn test` — Jest (`react-native` preset) over `src/__tests__/`. Single file: `yarn test src/__tests__/index.test.tsx`.
- `yarn prepare` — `bob build` into `lib/` (ESM module + `.d.ts` via `tsconfig.build.json`).
- `yarn clean` — deletes `lib/` and Android/iOS build dirs of the library and example.
- `yarn example start | android | ios` — Metro / run the example app on a device or simulator.
- `yarn example build:android` — the CI Android build (Gradle, `arm64-v8a` only, needs JDK 17). It resolves the native Android SDK from Maven Central.
- iOS example build as CI does it: `cd example && bundle install`, then in `example/ios`: `bundle exec pod update TenjinSDK` and `xcodebuild -workspace TenjinExample.xcworkspace -scheme TenjinExample -configuration Debug -sdk iphonesimulator -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO build`. `yarn example build:ios` is the RN CLI equivalent. `pod update` rewrites the tracked `example/ios/Podfile.lock`; don't commit that unless intended.
- `turbo.json` is a create-react-native-library leftover (Turbo 1 `pipeline` key, no matching root scripts) and is not used by CI; don't rely on it.

## Where things live

- `src/NativeTenjin.ts` — the codegen spec (`codegenConfig` in `package.json`: name `TenjinSpec`, Java package `com.tenjin`). Source of truth for the native interface, not the public API.
- `src/index.tsx` — the public API: the `TenjinSDK` interface, JS-side overrides and the `PLUGIN_VERSION` constant. `src/subscription.ts` and `src/updatePostbackConversionValue.ts` hold the other overrides.
- `ios/Tenjin.h`, `ios/Tenjin.mm` — the Objective-C++ module; `ios/TenjinStoreKit.swift` — the StoreKit 2 helper. `Tenjin.podspec` packages `ios/**/*.{h,m,mm,cpp,swift}`.
- `android/src/main/java/com/tenjin/TenjinModule.kt` (module) and `TenjinPackage.kt` (registration, `isTurboModule = true`).
- `android/build/generated/source/codegen/...` and `android/build/generated/source/buildConfig/...` are tracked even though `build/` is gitignored. They are codegen output that a local Android build rewrites; never hand-edit them, and commit the regenerated `NativeTenjinSpec.java` when the spec changes. They are excluded from the npm package (`!android/build` in `files`).
- Native SDK versions are pinned in `Tenjin.podspec` (`s.dependency "TenjinSDK"`, exact version) and `android/build.gradle` (`implementation 'com.tenjin:android-sdk:…'`).
- `android/gradle.properties` holds `Tenjin_*` defaults (Kotlin, min/target/compile SDK) used only when the host app's root project doesn't define them in `ext`.
- `SUBSCRIPTIONS_TRACKING.md` — integrator guide for `subscription()` / `subscriptionWithStoreKit()` and react-native-iap; `README.md` documents every other public method.
- `example/src/subscriptions/` — react-native-iap and RevenueCat providers behind one interface; switch with `ACTIVE_PROVIDER` in `index.ts`.

## Architecture

- **Module resolution.** `index.tsx`, `subscription.ts` and `updatePostbackConversionValue.ts` each pick the native module the same way: `global.__turboModuleProxy != null` → `require('./NativeTenjin').default` (`TurboModuleRegistry.getEnforcing('Tenjin')`), else `NativeModules.Tenjin` (old architecture). With the new architecture a missing module already throws from `getEnforcing` at import; on the old architecture `Tenjin` is a Proxy that throws the linking error on any property access.
- **The module name `Tenjin` must match everywhere:** `getEnforcing('Tenjin')`, `RCT_EXPORT_MODULE(Tenjin)`, `TenjinModule.NAME`, `libraryName = "Tenjin"` in `android/build.gradle`.
- **Public object.** `makeTenjin()` builds an object holding the JS overrides (`initialize`, `updatePostbackConversionValue`, `eventWithNameAndValue`, `subscription`) whose prototype is the native module, so every other method falls through to native unchanged. It is wrapped in a Proxy that logs a single `console.warn` if any method runs before `initialize()`; the call is still forwarded. Wrappers are cached per property so `Tenjin.connect === Tenjin.connect`. `initialize` is exempt.
- **JS overrides:**
  - `initialize(apiKey)` calls native `initialize(apiKey, PLUGIN_VERSION)`; native passes it to `TenjinSDK.setPluginVersion("react-native", …)`. The public and spec signatures differ on purpose.
  - `updatePostbackConversionValue(value, coarse?, lockWindow?)` routes to one of three spec methods depending on which optional arguments are defined. SKAdNetwork is iOS-only; the Android implementations are empty.
  - `eventWithNameAndValue` accepts a deprecated string value, warns, and `parseInt`s it; a non-numeric string logs an error and drops the event.
  - `subscription(params)` turns the params object into ten positional arguments, coercing `undefined` to `null` and IDs to strings (IAP libraries sometimes hand over numbers).
- **iOS (`Tenjin.mm`).** `RCT_EXPORT_METHOD` methods call the `TenjinSDK` class API (a few use `[TenjinSDK sharedInstance]`). `Tenjin.h` conforms to the generated `NativeTenjinSpec` protocol under `RCT_NEW_ARCH_ENABLED`, otherwise to `RCTBridgeModule`; `getTurboModule:` returns `NativeTenjinSpecJSI`. Ad-impression dictionaries are serialized to JSON strings before being passed to the SDK.
- **iOS StoreKit helper.** `subscriptionWithStoreKit` (iOS 15+) calls `TenjinStoreKit.handleSubscription` in Swift, which awaits `Transaction.latest(for:)` in a `Task`, accepts verified and unverified results, and sends the transaction ID, original ID, the JWS (as the receipt) and `jsonRepresentation` to `TenjinSDK.subscription`. Its completion and the RN callbacks run off the main thread. `Tenjin.mm` does not import the generated Swift header; it forward-declares `@interface TenjinStoreKit`, so a change to the Swift signature must be mirrored by hand there. `@objc(TenjinStoreKit)` keeps the ObjC class name stable, and the podspec sets `DEFINES_MODULE` and `SWIFT_OBJC_INTEROP_MODE = objcxx` for this interop.
- **Android (`TenjinModule.kt`).** Extends the generated `NativeTenjinSpec` (an abstract `ReactContextBaseJavaModule`, used by both architectures); each method is `@ReactMethod override fun`. `initialize` stores `TenjinSDK.getInstance(reactContext, apiKey)` in `instance`, and every other call is `instance?.…`, so calls before `initialize` are silently dropped on Android. Private helpers convert `ReadableMap`/`ReadableArray` ↔ `JSONObject` ↔ `WritableMap`.
- **Platform-specific methods are still implemented on both platforms**, because the spec is shared: `transactionWithDataSignature` and `setAppStore` are empty on iOS; `updatePostbackConversionValue*` are empty on Android; `subscriptionWithStoreKit` invokes `errorCallback` on Android and on iOS < 15. `subscription` uses only the `ios*` arguments on iOS (nil → `@""`) and returns early on Android unless all three `android*` arguments are non-null (`purchaseTime` comes from `androidPurchaseData`).
- **Callbacks, not promises.** Async results use success/error `Callback`s. An RN callback may be invoked at most once; Android's `getAttributionInfo` guards that with an `AtomicBoolean`, a pattern to keep for any SDK callback that might fire again. Getter callbacks fall back to `""` / `{}` rather than erroring.

## Adding or changing a public API method

1. `src/NativeTenjin.ts`: add it to `Spec` using codegen-safe types (`string`, `number`, `boolean`, `string[]`, `T | null`, the flat `JSONObject` alias, callback functions). Parameter names matter: on iOS the generated protocol's selector labels come from them.
2. `src/index.tsx`: add it to the `TenjinSDK` interface with the public types (literal unions, `Record<string, any>`, optional args). If it needs JS logic, implement it (in its own file if non-trivial, with the same TurboModule/`NativeModules` selection) and add it to the override object in `makeTenjin()`; export any new public types at the bottom.
3. `ios/Tenjin.mm`: `RCT_EXPORT_METHOD` whose selector labels match the spec parameter names; `number` → `double`, `boolean` → `BOOL`, callbacks → `RCTResponseSenderBlock`, nullable strings → `NSString * _Nullable`, objects → `NSDictionary *`. Implement an empty body if Android-only.
4. `android/src/main/java/com/tenjin/TenjinModule.kt`: `@ReactMethod override fun` with `Double`, `Boolean`, `String?`, `ReadableArray`, `ReadableMap` or `Callback`; call through `instance?.`. Implement a no-op (or `errorCallback`) if iOS-only.
5. Build the example on Android so codegen rewrites `android/build/generated/source/codegen/java/com/tenjin/NativeTenjinSpec.java`, and commit that file.
6. If the method needs a newer native SDK, bump both pins (see Releases).
7. `README.md`: add a section under "Available methods" and its table-of-contents entry; subscription changes go in `SUBSCRIPTIONS_TRACKING.md`. The README also points integrators to an external LLM integration guide, which may need the same change.
8. `example/src/App.tsx`: add a button that calls it.
9. Add Jest tests in `src/__tests__/` for any JS-side logic.

## Conventions

- TypeScript/JS formatting is Prettier through ESLint (single quotes, 2 spaces, `es5` trailing commas, `quoteProps: consistent`; the config is duplicated in `package.json` and `.eslintrc.js`, so keep them in sync).
- No formatter or linter for Kotlin, Objective-C or Swift. Match each file: `Tenjin.mm` uses 4-space indentation, Kotlin and Swift use 2.
- Keep method names identical across the spec, `TenjinSDK`, `Tenjin.mm` and `TenjinModule.kt`, even when the native SDK call underneath has a different name (for example `eventAdImpressionAdMob` → `adMobImpressionFromJSON:` on iOS).
- User-facing JS messages start with `Tenjin: `. Native code doesn't log; Android swallows `JSONException` with `printStackTrace()`.
- Comments are sparse and explain why (see the `JSONObject` alias and the before-init Proxy).

## Gotchas

- **The `JSONObject` alias in `NativeTenjin.ts` is non-recursive on purpose.** A self-referential type stack-overflows newer RN codegen (see the comment there). Nested ad-impression payloads still work at runtime; Android's `convertMapToJson` recurses.
- **Numbers cross the bridge as doubles.** Quantity, event value, conversion value and app subversion are truncated to integers natively (except iOS `appendAppSubversion`, which passes the double as an `NSNumber`); prices go to `NSDecimalNumber` on iOS and `Double` on Android.
- **Silent no-ops on Android before `initialize`.** `instance` is null, so calls do nothing, and `getAttributionInfo` never calls either callback. The JS warning is the only signal.
- **`android/build/generated` is tracked, so a local Android build can dirty the tree.** Commit it only when it reflects a spec change you made.
- **Only the new architecture is exercised.** `example/ios/Podfile` forces `RCT_NEW_ARCH_ENABLED=1` and `example/android/gradle.properties` has `newArchEnabled=true`. The old-arch path (`NativeModules.Tenjin`, the `RCTBridgeModule` branch) is only checked by hand, while Jest runs through it (no `__turboModuleProxy` in Jest).
- **`example/ios/Podfile.lock` lags behind the podspec.** CI runs `pod update TenjinSDK` instead of `pod install` because a TenjinSDK pin bump conflicts with the committed lock; plain `pod install` locally can fail after a bump.
- **Module-level state in `index.tsx`.** `isInitialized` and `warnedBeforeInit` live at module scope, so tests load a fresh copy with `jest.isolateModules` (see `src/__tests__/index.test.tsx`).
- **lefthook is a devDependency but both hooks are `skip: true`,** and no CI job runs commitlint, so commit messages aren't checked automatically.
- **`npm install` won't work in this repo.** It's a Yarn 3 workspace; `package-lock.json` is gitignored.
- **Sample keys stay placeholders.** `example/src/App.tsx` uses `'YOUR_SDK_KEY'`.

## Testing and verification

- Before a PR: `yarn lint && yarn typecheck && yarn test && yarn prepare` (the CI `lint-test-build` job).
- `.github/workflows/ci.yml` runs on every PR and on pushes to `master`: that job plus `yarn example build:android`, which also checks that the pinned Android SDK exists on Maven Central.
- `.github/workflows/ios.yml` builds the example for the iOS simulator on macOS, only when `ios/`, `src/`, `Tenjin.podspec`, `package.json`, `yarn.lock`, `example/ios/`, `example/package.json`, `example/Gemfile*` or `.github/workflows/ios.yml` change.
- CI only compiles. Behaviour (events reaching Tenjin, attribution callbacks, SKAdNetwork, StoreKit 2 / Play Billing subscriptions via `example/ios/TenjinExample/Subscriptions.storekit`) has to be checked on a simulator or device with a real SDK key, kept out of commits.

## Releases and versioning

- release-please (`release-please-config.json`, `.release-please-manifest.json`, `.github/workflows/release-please.yml`, release type `node`). Each push to `master` updates a `chore(master): release X.Y.Z` PR. That PR bumps `package.json`, `.release-please-manifest.json`, `CHANGELOG.md` and `PLUGIN_VERSION` in `src/index.tsx` (between the `x-release-please-start-version` / `x-release-please-end` markers). Don't edit any of these by hand.
- Merging the release PR tags `X.Y.Z` (no `v`, no component) and runs the `publish` job: `yarn prepare`, then `npm publish --provenance --access public` via npm trusted publishing (OIDC, no token). `workflow_dispatch` with a `tag` input republishes an existing release that failed to publish.
- `Tenjin.podspec` reads its version from `package.json`, and `s.source` uses the same tag.
- Native SDK bumps change the two pins (`Tenjin.podspec`, `android/build.gradle`) in one commit. History uses `feat:` when a native SDK minor version moves and `fix:` for patch-only bumps. Both CI builds check that the new versions resolve.
- The npm package ships only what `files` in `package.json` allows (`src`, `lib`, `android`, `ios`, `*.podspec`, minus build dirs, tests and dotfiles). Root docs other than README/LICENSE, including `AGENTS.md` and `CLAUDE.md`, are not published.

## Commits and pull requests

- Conventional Commits (`@commitlint/config-conventional` is configured in `package.json`): `feat:`, `fix:`, `docs:`, `chore:`, `ci:`, `build:`, `refactor:`, `test:`, with an imperative, lower-case summary, e.g. `fix: warn when SDK methods are called before initialize()`.
- PRs are squash-merged, so the PR title becomes the commit on `master` and the CHANGELOG entry. `feat` → minor, `fix` → patch, `!` / `BREAKING CHANGE` → major. `docs`/`ci`/`build`/`chore` don't cut a release; Dependabot's `build(deps)` PRs don't either.
- Maintainers append a ticket reference in brackets to titles; it's optional for external contributors.
- Fill in `.github/pull_request_template.md` (Proposed Changes, Testing Steps). Reviewers come from `CODEOWNERS`.
