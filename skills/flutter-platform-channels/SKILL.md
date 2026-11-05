---
name: flutter-platform-channels
description: "Calling native platform code from Flutter — MethodChannel, EventChannel, and BasicMessageChannel, type-safe codegen with Pigeon (HostApi, FlutterApi, async methods), Kotlin and Swift implementations, threading rules (platform main thread, background task queues), PlatformException handling, writing federated plugins (app-facing, platform interface, per-platform implementations), dart:ffi and package:ffigen/jnigen for direct C/Objective-C/Java interop, platform views (AndroidView, UiKitView), and testing with TestDefaultBinaryMessengerBinding mocks. Use when integrating a native SDK, writing a plugin, or debugging MissingPluginException or channel errors."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.5.0"
---

**Persona:** You keep the native boundary thin, typed, and tested. You use Pigeon instead of hand-rolled string method names, and errors cross the boundary as structured data.

## First, check pub.dev

Most native features (camera, location, biometrics, notifications, sharing) already have maintained plugins. Write your own channel only for private SDKs or missing functionality.

## Choosing a mechanism

| Need | Use |
| --- | --- |
| Request/response calls to Kotlin/Swift | **Pigeon** (generates typed MethodChannel code) |
| Native → Dart event stream (sensor, SDK callbacks) | `EventChannel`, or a Pigeon `FlutterApi` / event channel |
| Call C/C++ libraries, or OS C APIs | `dart:ffi` + `package:ffigen` |
| Call Java/Kotlin or Objective-C/Swift APIs directly, without channels | `jnigen` / `ffigen` (Objective-C) |
| Embed a native view (map SDK, web view) | Platform views (`AndroidView`/`PlatformViewLink`, `UiKitView`) |

## Pigeon

```dart
// pigeons/battery_api.dart  (input file, not shipped)
import "package:pigeon/pigeon.dart";

@ConfigurePigeon(PigeonOptions(
  dartOut: "lib/src/battery_api.g.dart",
  kotlinOut: "android/app/src/main/kotlin/com/example/app/BatteryApi.g.kt",
  kotlinOptions: KotlinOptions(package: "com.example.app"),
  swiftOut: "ios/Runner/BatteryApi.g.swift",
))
class BatteryInfo {
  BatteryInfo({required this.level, required this.isCharging});
  int level;
  bool isCharging;
}

@HostApi()
abstract class BatteryApi {
  @async
  BatteryInfo getBatteryInfo();
}
```

Generate the code with `dart run pigeon --input pigeons/battery_api.dart`, then implement the host side:

```kotlin
// MainActivity.kt
class BatteryApiImpl(private val context: Context) : BatteryApi {
  override fun getBatteryInfo(callback: (Result<BatteryInfo>) -> Unit) {
    val bm = context.getSystemService(Context.BATTERY_SERVICE) as BatteryManager
    callback(Result.success(BatteryInfo(
      level = bm.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY).toLong(),
      isCharging = bm.isCharging)))
  }
}
// in configureFlutterEngine:
BatteryApi.setUp(flutterEngine.dartExecutor.binaryMessenger, BatteryApiImpl(this))
```

```swift
// AppDelegate.swift
class BatteryApiImpl: BatteryApi {
  func getBatteryInfo(completion: @escaping (Result<BatteryInfo, Error>) -> Void) {
    UIDevice.current.isBatteryMonitoringEnabled = true
    let d = UIDevice.current
    completion(.success(BatteryInfo(level: Int64(d.batteryLevel * 100), isCharging: d.batteryState == .charging)))
  }
}
// in application(_:didFinishLaunchingWithOptions:):
let controller = window?.rootViewController as! FlutterViewController
BatteryApiSetup.setUp(binaryMessenger: controller.binaryMessenger, api: BatteryApiImpl())
```

Dart side: `final info = await Result.guard(BatteryApi().getBatteryInfo());`. Call it only from the feature's repository, exactly like a Retrofit API. Pigeon's generated data classes are mutable, so map them to immutable domain models at the service boundary and never let them reach state or widgets.

## Raw MethodChannel (when Pigeon is overkill)

```dart
const _channel = MethodChannel("com.example.app/clipboard");

// PlatformException → PlatformFailure, MissingPluginException → UnknownFailure (via AppFailure.from)
Future<Result<String?>> readRich() => Result.guard(_channel.invokeMethod<String>("readRich"));
```

Use reverse-domain channel names. On the native side, return `result.error(code, message, details)` for failures, never just crash.

## Threading

- Channel handlers run on the platform **main thread**. Move slow native work to a background thread or coroutine, and reply when it's done. Blocking the main thread freezes the UI.
- To run the handler itself off the main thread, use a background `TaskQueue` (`binaryMessenger.makeBackgroundTaskQueue()`, supported by Pigeon's `@TaskQueue`).
- Results and events have to be sent back on the main thread (on Android, `Handler(Looper.getMainLooper())`; on iOS, `DispatchQueue.main`).

## Plugins

- Create one with `flutter create --template=plugin --platforms=android,ios,web my_plugin`.
- For multi-platform plugins, use the **federated** structure: `my_plugin` (app-facing API), `my_plugin_platform_interface` (an abstract `PlatformInterface` with `verifyToken`), and `my_plugin_android`, `my_plugin_ios`, `my_plugin_web` (implementations, each declaring `implements: my_plugin` and `dartPluginClass`/`pluginClass` in its pubspec).
- Add platform-specific config (permissions, `Info.plist` keys, Gradle settings) to the plugin's README.

## FFI

```dart
import "dart:ffi";
final lib = DynamicLibrary.open("libnative.so");   // Platform-specific loading
final int Function(int, int) add = lib.lookupFunction<Int32 Function(Int32, Int32), int Function(int, int)>("add");
```

- Generate bindings with `ffigen` from C headers, instead of hand-writing signatures.
- FFI calls are synchronous on the calling isolate. Run long native calls in `Isolate.run`.
- Free native memory you allocate (`calloc.free`), or use `Arena`/`using`.
- For packaging native code, use the `ffiPlugin: true` plugin template or Dart native assets (build hooks), depending on the SDK version.

## Testing

```dart
TestWidgetsFlutterBinding.ensureInitialized();
setUp(() {
  TestDefaultBinaryMessengerBinding.instance.defaultBinaryMessenger
      .setMockMethodCallHandler(
        const MethodChannel("com.example.app/clipboard"),
        (call) async => switch (call.method) {
          "readRich" => "<b>hi</b>",
          _ => null,
        },
      );
});
```

For Pigeon APIs, mock the generated API class in repository tests (`class MockBatteryApi extends Mock implements BatteryApi {}`). Test the native side with JUnit and XCTest against the generated `HostApi` implementations.

## Errors

- **`MissingPluginException`**: the channel isn't registered on this platform. Common causes are a missing hot restart after adding a plugin (native code needs a full rebuild), a background isolate without plugin registration (`BackgroundIsolateBinaryMessenger.ensureInitialized(token)`), or an unsupported platform.
- **`PlatformException`**: the native side reported an error. `Result.guard` turns it into `PlatformFailure(code, message)`. Add feature-specific failures when callers need to tell codes apart (see `dart-error-handling`).
