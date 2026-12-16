# cortex

A Flutter plugin to access Cortex library and work with Emotiv EEG headset

## Platform Support

| Android |  iOS  | MacOS |  Web  | Linux | Windows |
| :-----: | :---: | :---: | :---: | :---: | :-----: |
|   ✔️    |  ✔️  |      |     |       |         |

## Development Environment

- Flutter 3.50.1 (stable)
- Dart 3.14.0

## Usage

To use this plugin, add `cortex` as a dependency in your pubspec.yaml.

This will expose three classes of Cortex events through 3 different
streams:

- `ResponseEvent` describes the response from Cortex for each request.
- `WarningEvent` describes the warning message from Cortex.
- `DataStreamEvent` describes the data stream event when subscribing data (eeg, motion, ...) from Cortex.

Each of these is exposed through `BroadcastStream`:`responseEvents`, `warningEvents`, and `dataStreamEvents`,
respectively.

It also provides 4 functions to work with Cortex:

- `startCortex` will launch Cortex.
- `authenticateWithCortex(clientId)` will open a webview for user login and get authentication code from Emotiv backend server.
- `sendRequestToCortex` will send request to Cortex with [json format](https://emotiv.gitbook.io/cortex-api/).
- `stopCortex` is implemented in Java layer when application terminates, we don't export it to dart layer.

### Example

```dart
import 'package:cortex/cortex.dart';

responseEvents.listen((event) {
  print(event);
});

warningEvents.listen((event) {
  print(event);
});

dataStreamEvents.listen((event) {
  print(event);
});


sendRequestToCortex('{ "id": 1, "jsonrpc": "2.0", "method": "queryHeadsets"}');

```

Also see the `example` subdirectory for the example application that uses to work with real device.

## Android requirements

- Use Android SDK Platform 36 or later to build. The Cortex AAR declares `minCompileSdk=36`.
- Add `EmotivCortexLib.aar` to the Android project as described by its setup instructions.

## iOS setup

### 1. Install the required tools

- Install Xcode and its iOS platform components.
- Install Flutter (stable; this repository was developed with Flutter 3.50.1). Dart is included with Flutter.
- Install CocoaPods and Git LFS. With Homebrew:

  ```sh
  brew install cocoapods git-lfs
  ```

- Check the installations:

  ```sh
  flutter doctor -v
  pod --version
  git lfs version
  ```

### 2. Download the iOS framework

Obtain `EmotivCortexLib.xcframework` separately from Emotiv and copy it into `packages/cortex/ios/Frameworks/` (create the directory if needed). The framework is not included in this repository and is not downloaded by Git LFS.

Confirm this file exists:

```text
packages/cortex/ios/Frameworks/EmotivCortexLib.xcframework/Info.plist
```

The plugin's podspec integrates and embeds the framework; do not add the XCFramework manually in Xcode.

### 3. Install dependencies for the example app

From the repository root:

```sh
cd packages/cortex/example
flutter pub get
cd ios
pod install
cd ..
```

### 4. Build and run

Open the CocoaPods workspace (not `Runner.xcodeproj`):

```sh
open ios/Runner.xcworkspace
```

In Xcode, select the `Runner` target and configure a Development Team under **Signing & Capabilities** to run on a physical iPhone. Or run from the example directory:

```sh
flutter devices
flutter run -d <device-id>
```

To build an iOS device app without signing:

```sh
flutter build ios --no-codesign
```

### 5. iOS requirements

- Use **iOS 16.0 or later**. Set the app deployment target and the Podfile platform to `16.0`.
- Physical iOS devices use the framework's `arm64` slice.
- The supplied simulator slice is **x86_64 only**. The podspec excludes `arm64` simulator builds; an `arm64` simulator slice must be provided by the framework vendor for native Apple Silicon simulator builds.
- Apps using the headset's Bluetooth features must include `NSBluetoothAlwaysUsageDescription` in their `Info.plist`.

### Attention

The embedded Cortex library (`EmotivCortexLib.aar` for Android and `EmotivCortexLib.xcframework` for iOS) is in private beta only, and will be published in the future.
