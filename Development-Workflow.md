# Development Workflow

These commands are the package scripts in v1.0.0. Choose targeted commands for the layer you changed; native test and device commands require the generated Rust artifacts for their platform.

## Install and inspect

~~~~sh
npm install
npm --prefix example install
npm run typecheck
npm --prefix example run typecheck
~~~~

The example uses Expo. Start or run it with:

~~~~sh
npm run example:start
npm run example:ios
npm run example:android
~~~~

Regenerate example native projects only after Expo configuration/native dependency changes:

~~~~sh
npm run example:prebuild
~~~~

## Build JavaScript and Rust artifacts

~~~~sh
npm run build
npm run build:rust
npm run build:rust:ios
npm run build:rust:android
~~~~

build:rust first regenerates UniFFI Swift/Kotlin bindings, then builds iOS and Android artifacts. The repository resolves Rust 1.95.0 through rust/toolchain.sh. The iOS build creates and copies ios/EditorCore.xcframework; Android builds arm64-v8a, armeabi-v7a, x86, and x86_64 shared libraries under rust/android.

The iOS flow needs the corresponding Rust iOS targets and Xcode command-line tools. The Android flow needs cargo-ndk, the corresponding Rust Android targets, and an Android NDK available to cargo-ndk. Native test wrappers stop early with a build:rust:ios or build:rust:android instruction when their required artifacts are missing.

## Package preparation

~~~~sh
npm run sync:version
npm run security:validate
npm run package:validate
npm run publish:prepare
~~~~

publish:prepare runs version synchronization, source security validation, full Rust/binding build, TypeScript build, and packed-package/CocoaPods validation. Use it when preparing a release candidate; it is more than a JavaScript build.

## TypeScript and static package checks

~~~~sh
npm test
npm run security:validate
npm run package:validate
~~~~

npm test runs Jest in-band with Watchman disabled. security:validate executes the security-contract validator. package:validate checks the viewer cutover, release security behavior, generated bindings, XCFramework contents, packed package, and publish lifecycle.

## Rust benchmarks

~~~~sh
npm run bench:rust
npm run bench:rust:quick
npm run bench:rust:yrs
npm run bench:rust:yrs:quick
npm run bench:rust:yrs:check
npm run bench:rust:yrs:editing
npm run bench:rust:yrs:editing:check
~~~~

The quick variants pass the benchmark harness quick flag. The two check commands run the selected benchmark and compare it with the checked-in baseline.

## Android commands

~~~~sh
npm run android:compile
npm run android:test
npm run android:test:perf
npm run android:assemble
npm run android:test:device
npm run android:test:ime:device
npm run android:test:perf:device
~~~~

android:compile compiles the library Kotlin target. android:test and android:test:perf run the example Android Gradle unit-test task. android:assemble builds the example debug APK. The device commands run connected instrumentation tests; set ANDROID_DEVICE_ID or ANDROID_SERIAL, or use example/android/.device-test.env. The IME and performance device variants select their corresponding test classes.

## iOS commands

~~~~sh
npm run ios:test
npm run ios:test:perf
npm run ios:test:device
npm run ios:test:perf:device
~~~~

The iOS wrapper runs the CocoaPods workspace, not a raw Xcode project, so ExpoModulesCore stays in the build graph. It can select a booted simulator, a named simulator via IOS_SIMULATOR_NAME, an exact IOS_DESTINATION, or a physical IOS_DEVICE_ID. Physical runs also need IOS_DEVELOPMENT_TEAM. Pass a focused XCTest selector after --.

~~~~sh
npm run ios:test -- -only-testing:NativeEditorTests/RenderBridgeTests
~~~~

If ios-tests project inputs change, regenerate and install its workspace before running:

~~~~sh
cd ios-tests
xcodegen generate
pod install
~~~~

## Change-to-command guide

| Changed area | Useful follow-up |
| --- | --- |
| src public API, types, component binding | npm run typecheck; relevant Jest test. |
| rust/editor-core semantics or FFI | npm run build:rust, then relevant native/package validation. |
| Generated bindings / native ABI | npm run build:rust and npm run package:validate. |
| Android editor or viewer implementation | npm run android:compile, then unit/device coverage appropriate to the change. |
| iOS editor or viewer implementation | npm run ios:test with a focused selector where possible. |
| Example configuration/native dependencies | npm run example:prebuild, then run the required platform. |

For public-API behavior see [Document API Reference](Document-API-Reference); for platform boundaries see [Architecture](Architecture).
