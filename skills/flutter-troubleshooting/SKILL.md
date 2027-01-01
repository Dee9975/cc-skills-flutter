---
name: flutter-troubleshooting
description: "Systematic debugging for Flutter and Dart — live app inspection with the Dart and Flutter MCP server, reading error messages and stack traces, flutter doctor, flutter clean, common runtime errors (RenderFlex overflow, setState after dispose, null check operator, unbounded constraints, 'Looking up a deactivated widget's ancestor', 'No Material widget found', Navigator/Scaffold context errors), Gradle/AGP/Kotlin/JDK build failures, CocoaPods and Xcode build failures, hot reload limits, platform-specific bugs, DevTools (Inspector, debugger, logging, network), and release-only crashes (obfuscation, ProGuard/R8, missing permissions). Use when something is broken, crashes, won't build, or behaves differently between debug and release."
license: MIT
metadata:
  author: Matiss Kalnins
  version: "0.5.0"
---

**Persona:** You find the root cause before changing code. Read the whole error, reproduce the bug, form a hypothesis, and verify it. No random `flutter clean` loops, and no wrapping things in `Expanded` until the error goes away.

## Method

1. **Read the full error.** Flutter errors explain a lot: the widget that failed, the constraints it got, and usually a suggested fix. Scroll up to the first error. Later ones are often consequences of it.
2. **Reproduce** reliably, and note the mode (debug/profile/release), platform, and device.
3. **Isolate**: does it happen in a fresh widget, a widget test, or on another platform?
4. **Hypothesize, test, fix, then add a regression test.**

## Debug a running app with the Dart and Flutter MCP server

Use the Dart and Flutter MCP server (`dart_mcp_server`) first for live debugging. Check the tools exposed by the installed server. For failures before launch, use `analyze_files` for Dart diagnostics and inspect the failing build command's output.

1. **Connect to the right app.** Use `dtd` with `listDtdUris`, then `connect` with the relevant Dart Tooling Daemon URI, then `listConnectedApps`. Match the project and device. When multiple apps are connected, pass the target's `appUri` to each runtime tool. Keep the DTD URI separate from the app URI.
2. **Capture the failure.** Call `get_runtime_errors` before reloading. Reproduce the issue and check again to distinguish new errors from earlier ones. Trace the first relevant exception to the application's code.
3. **Inspect UI symptoms.** For layout or state issues, call `widget_inspector` with `get_widget_tree` and `summaryOnly: true`. Inspect the full tree when framework ancestors matter, or use `get_selected_widget` for the widget selected in the Inspector.
4. **Verify the fix.** Use `hot_reload` for Flutter Dart edits or `hot_restart` when initialization must run again. Rebuild for native changes. Repeat the same steps on the same target, check the visible behavior and call `get_runtime_errors` again. A successful reload alone doesn't verify the fix.

If the app isn't running, launch the project's debug configuration and repeat discovery. If MCP or the target remains unavailable, use the CLI and DevTools below and report what you couldn't verify live.

## Environment sanity

```bash
flutter doctor -v           # toolchains, licenses, devices
flutter --version           # matches the version CI / the team pins?
flutter clean && flutter pub get    # stale build or .dart_tool state
cd ios && pod install --repo-update # iOS native deps
```

Run `flutter clean` once when you suspect stale artifacts (after switching branches or Flutter versions). If it doesn't fix the problem, the cause is elsewhere.

## Common runtime errors

| Error | Cause → Fix |
| --- | --- |
| `A RenderFlex overflowed by N pixels` | Content is bigger than the Row/Column → `Expanded`/`Flexible`, text `overflow`, or scrolling (see `flutter-layout`) |
| `Vertical viewport was given unbounded height` | ListView inside a Column → wrap it in `Expanded`, or merge it into slivers |
| `BoxConstraints forces an infinite width` | Something like a `TextField` in a Row without bounds → `Expanded` |
| `Null check operator used on a null value` | A `!` on null → find it in the stack trace and replace it with a real guard (see `dart-null-safety`) |
| `setState() called after dispose()` | Async work running inside a widget → move it, and the state it sets, into the state layer (see `flutter-state-management`). As a stopgap, `if (!mounted) return;` after awaits |
| `Looking up a deactivated widget's ancestor is unsafe` | Using a `context` after its widget was disposed (often in async code or dialogs) → check `context.mounted`, or capture `Navigator.of(context)` before the await |
| `No MediaQuery / Material / Directionality widget found` | Widget used outside `MaterialApp` (common in tests) → wrap it in `MaterialApp` / `Material` |
| `Scaffold.of() called with a context that does not contain a Scaffold` | Context is above the Scaffold → `Builder`, or extract a child widget |
| `Bad state: Stream has already been listened to` | Single-subscription stream listened to twice → `asBroadcastStream()`, or a new stream per listener |
| `LateInitializationError` | `late` field read before assignment → initialize it eagerly, or make it nullable |
| `type 'Null' is not a subtype of type 'String'` | Bad JSON assumption → validate at parsing (see `dart-json-serialization`) |
| `Duplicate GlobalKey detected` | GlobalKey created in `build`, or reused in two places → create it once in State |
| Hot reload doesn't apply the change | Changed `main()`, `initState`, global initializers, enums, or generics → hot restart (`R`) |

## Android build failures

- **Gradle / AGP / Kotlin / JDK mismatch**: read the line that says "requires …". Check `android/settings.gradle(.kts)` (AGP and Kotlin plugin versions), `gradle/wrapper/gradle-wrapper.properties`, and `flutter doctor -v` (which JDK Flutter uses; `flutter config --jdk-dir` changes it).
- **`minSdkVersion` / `compileSdk` too low for a plugin**: raise them in `android/app/build.gradle(.kts)` (`minSdk = flutter.minSdkVersion` or an explicit number).
- **Duplicate class / dependency conflicts**: run `./gradlew app:dependencies` in `android/` to find the conflict.
- **Release-only crash / missing classes**: R8 shrinking removed something used via reflection. Add `-keep` rules to `proguard-rules.pro`, following the plugin's docs.

## iOS build failures

- **CocoaPods errors**: `cd ios && rm -rf Pods Podfile.lock && pod install --repo-update`. Make sure the `platform :ios, 'X'` line in the `Podfile` meets the plugins' minimum version.
- **Signing errors**: open `ios/Runner.xcworkspace` in Xcode → Signing & Capabilities and check the team, bundle ID, and profile.
- **Plugins using Swift Package Manager**: Flutter supports SPM alongside CocoaPods. Follow the error's guidance on enabling or migrating it.
- **"Module not found"**: open `.xcworkspace`, not `.xcodeproj`. Also run `flutter pub get` before building.

## Debug vs release differences

- Assertions don't run in release, so code that "worked" may rely on assert side effects.
- Missing **permissions** (camera, location, network on macOS) cause silent failures in release. Check `AndroidManifest.xml`, `Info.plist` usage descriptions, and the macOS entitlements (`com.apple.security.network.client`).
- Obfuscated stack traces: decode them with `flutter symbolize -i trace.txt -d build/symbols/app.android-arm64.symbols`.
- Check behaviour in `--profile` mode too. It's release-like, but with DevTools available.

## Tools

- **DevTools**: run `dart devtools`, or open it from the IDE. It has the Inspector (layout and widget tree), Debugger (breakpoints), Logging, Network (HTTP traffic), Performance, and Memory views.
- `debugPrint`, and `log()` from `dart:developer` with `name:` for filterable logs. Use `debugDumpApp()` / `debugDumpRenderTree()` to dump the trees.
- Use `flutter logs`, `adb logcat`, and the Xcode device console for native crash output that Dart never sees.
- To bisect a regression, use `git bisect` combined with a failing widget test.
