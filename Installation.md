# Installation

React Native Prose Editor contains native iOS and Android code built with Expo Modules. Use an Expo development build or a bare React Native app with Expo Modules configured. It does not run in Expo Go.

## Published peer dependencies

- Expo 52 or later
- `@expo/vector-icons` 14 or later

Your host app also supplies its React and React Native runtime. The checked-in v1 example is currently validated with Expo SDK 57, React Native 0.86, and React 19.2.3; these are example/validation versions, not published minimum versions. SDK 57 uses the New Architecture and requires iOS 16.4+ and Android 7+. `NativeProseViewer` is New Architecture-only.

## Android: React Native New Architecture required

This is a hard Android requirement for `ReactNativeProseEditor`: its Gradle build fails unless the host project enables the React Native New Architecture. Add this exact property to `android/gradle.properties`:

```properties
newArchEnabled=true
```

The Expo config plugin does not enable the New Architecture. It only adds the JNA packaging exclusions described below.

## Expo app

Install the package and its icon peer:

```sh
npm install @apollohg/react-native-prose-editor
npx expo install @expo/vector-icons
```

Add the config plugin to the Expo configuration:

```ts
export default {
  expo: {
    plugins: ['@apollohg/react-native-prose-editor'],
  },
};
```

Regenerate native projects and build a development client:

```sh
npx expo prebuild
npx expo run:ios
# or
npx expo run:android
```

Run `expo prebuild` again after adding or upgrading this package, changing the plugin configuration, or changing native dependencies. Build the app on a simulator, device, or CI development/release build; Expo Go cannot load the module.

## Existing bare React Native app

First configure Expo Modules in the host application, then use the same package installation, Expo config plugin, native regeneration, and platform rebuild steps above. The package must share the app's Expo, React, React Native, and vector-icons installation rather than bundling another copy.

For Android bare apps, enable the required architecture in `android/gradle.properties` before building:

```properties
newArchEnabled=true
```

The plugin adds Android packaging exclusions for obsolete JNA ABIs. If an existing generated/bare Android project cannot run the plugin, apply the equivalent setting yourself:

```properties
android.packagingOptions.excludes=**/armeabi/libjnidispatch.so,**/mips/libjnidispatch.so,**/mips64/libjnidispatch.so
```

## Setup checklist

- Build a native development client; do not use Expo Go.
- Keep one version of Expo, React, React Native, and `@expo/vector-icons` in the app.
- Regenerate native projects after native configuration changes.
- Let prebuild run CocoaPods installation, or install pods after changing iOS native dependencies.

Next, create the shared document handle and mount your first editor in [Getting Started](Getting-Started).
