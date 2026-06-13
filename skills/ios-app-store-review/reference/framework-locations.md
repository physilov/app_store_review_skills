# Finding the Right Files Across Frameworks (iOS)

Apple's review applies to the **compiled binary**, not the source
framework, so the same guidelines apply regardless of how the app was
built. Use this table to locate the equivalent of `Info.plist`,
entitlements, permission strings, and privacy manifest for the framework
in use. Detect the framework first (look for the marker files in the
"Detect via" column), then inspect the listed location.

| Framework | Detect via | `Info.plist` / permission strings | Entitlements / capabilities | Privacy manifest (`PrivacyInfo.xcprivacy`) | IAP / payments |
|---|---|---|---|---|---|
| **Native (Xcode / Swift / Obj-C)** | `*.xcodeproj`, `*.xcworkspace`, `Package.swift` | `*/Info.plist` (per target) | `*.entitlements` | App target + each SPM/CocoaPods dependency that needs one | `StoreKit`/`SKPaymentQueue` in source |
| **Flutter** | `pubspec.yaml`, `lib/main.dart` | `ios/Runner/Info.plist` | `ios/Runner/*.entitlements` | `ios/Runner/PrivacyInfo.xcprivacy` + any plugin pods | `in_app_purchase` / `purchases_flutter` (RevenueCat) in `pubspec.yaml` |
| **React Native (bare)** | `package.json` with `react-native`, `ios/` dir | `ios/<App>/Info.plist` | `ios/<App>/*.entitlements` | `ios/<App>/PrivacyInfo.xcprivacy` + Pods | `react-native-iap` / `react-native-purchases` in `package.json` |
| **Expo** | `app.json` / `app.config.js` with `expo` | `app.json` → `expo.ios.infoPlist`; merged into `Info.plist` at build (`expo prebuild`) | `app.json` → `expo.ios.entitlements` | generated under `ios/` after `expo prebuild`, or via config plugin | `expo-in-app-purchase` / `react-native-purchases` |
| **Ionic / Capacitor** | `capacitor.config.json/ts` | `ios/App/App/Info.plist` | `ios/App/App/*.entitlements` | `ios/App/App/PrivacyInfo.xcprivacy` | Capacitor plugins for IAP (e.g. `@capacitor-community/...`) |
| **Cordova / PhoneGap** | `config.xml` | `platforms/ios/<App>/Info.plist` (generated; edit via `config.xml` `<edit-config>`/plugins) | generated entitlements via plugins | via plugins | Cordova IAP plugins |
| **Unity** | `Assets/`, `ProjectSettings/`, `*.unity` | Generated `Info.plist` under exported Xcode project (`Player Settings` configures usage descriptions) | configured via `Player Settings` / post-build scripts | add via Unity post-process build script or manually in exported project | Unity IAP package |
| **.NET MAUI / Xamarin.iOS** | `*.csproj` targeting `net*-ios`, `Info.plist` under `Platforms/iOS` | `Platforms/iOS/Info.plist` | `Platforms/iOS/Entitlements.plist` | `Platforms/iOS/PrivacyInfo.xcprivacy` | `Plugin.InAppBilling` / `Xamarin.InAppPurchase` |
| **Kotlin Multiplatform / Compose Multiplatform** | `kotlin("multiplatform")` in `build.gradle.kts`, `iosMain/` | `iosApp/iosApp/Info.plist` | `iosApp/iosApp/*.entitlements` | `iosApp/iosApp/PrivacyInfo.xcprivacy` | KMP payment libs or native StoreKit bridge |

## General approach when the framework is unclear

1. Locate any `.xcodeproj`/`.xcworkspace` — the final iOS build always
   produces one, even if generated. Search within it for `Info.plist`,
   `*.entitlements`, and `*.xcprivacy` files (these may be generated at
   build time and absent from source control — note this as a gap to
   verify at build time rather than a guaranteed pass/fail).
2. Search the whole repo for the guideline-relevant strings regardless of
   location:
   ```
   grep -rn "UsageDescription" --include=*.plist --include=*.json --include=*.xml .
   grep -rln "PrivacyInfo.xcprivacy" .
   grep -rn "NSUserTrackingUsageDescription\|ATTrackingManager" .
   ```
3. For cross-platform frameworks, also check the shared/JS/Dart code for
   permission requests, tracking SDK initialization, and payment SDK
   usage — the *request* may originate there even if the declared string
   lives in a platform-specific config file.
4. If the project is built via CI/Fastlane, check `Fastfile`,
   `ExportOptions.plist`, and any config-plugin scripts (Expo config
   plugins, Cordova hooks) that inject Info.plist/entitlement values at
   build time — these are easy to miss when only reading source config.
