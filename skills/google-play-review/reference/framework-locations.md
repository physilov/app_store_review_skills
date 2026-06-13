# Finding the Right Files Across Frameworks (Android)

Google Play review applies to the **built APK/AAB**, not the source
framework, so the same policies apply regardless of how the app was
built. Use this table to locate the equivalent of `AndroidManifest.xml`,
Gradle config (`targetSdkVersion`, permissions), and billing/ads setup for
the framework in use. Detect the framework first (look for the marker
files in the "Detect via" column), then inspect the listed location.

| Framework | Detect via | `AndroidManifest.xml` | Gradle / `targetSdkVersion` / dependencies | Billing |
|---|---|---|---|---|
| **Native (Android Studio / Kotlin / Java)** | `settings.gradle*`, `*.iml`, `app/` module | `app/src/main/AndroidManifest.xml` (+ per-flavor/build-type overlays) | `app/build.gradle(.kts)` | `com.android.billingclient:billing` |
| **Flutter** | `pubspec.yaml`, `lib/main.dart` | `android/app/src/main/AndroidManifest.xml` | `android/app/build.gradle(.kts)` | `in_app_purchase` / `purchases_flutter` in `pubspec.yaml` |
| **React Native (bare)** | `package.json` with `react-native`, `android/` dir | `android/app/src/main/AndroidManifest.xml` | `android/app/build.gradle` | `react-native-iap` / `react-native-purchases` |
| **Expo** | `app.json` / `app.config.js` with `expo` | `app.json` → `expo.android.permissions`/`intentFilters`; merged at `expo prebuild` into `android/app/src/main/AndroidManifest.xml` | `app.json` → `expo.android.*`; `android/app/build.gradle` after prebuild | `expo-in-app-purchase` / `react-native-purchases` |
| **Ionic / Capacitor** | `capacitor.config.json/ts` | `android/app/src/main/AndroidManifest.xml` | `android/app/build.gradle` | Capacitor billing plugins |
| **Cordova / PhoneGap** | `config.xml` | `platforms/android/app/src/main/AndroidManifest.xml` (generated; edit via `config.xml` `<edit-config>`/plugins) | `platforms/android/app/build.gradle` (generated) | Cordova IAP plugins |
| **Unity** | `Assets/`, `ProjectSettings/`, `*.unity` | Generated/merged manifest under exported Gradle project; permissions configured via `Player Settings` and `AndroidManifest.xml` overrides in `Plugins/Android/` | `Player Settings` → `Other Settings` → API levels; exported `build.gradle` | Unity IAP package |
| **.NET MAUI / Xamarin.Android** | `*.csproj` targeting `net*-android`, `Platforms/Android` | `Platforms/Android/AndroidManifest.xml` | `.csproj` `<TargetFramework>` / `<AndroidUseAapt2>` etc. | `Plugin.InAppBilling` |
| **Kotlin Multiplatform / Compose Multiplatform** | `kotlin("multiplatform")` in `build.gradle.kts`, `androidMain/` | `androidApp/src/main/AndroidManifest.xml` | `androidApp/build.gradle.kts` | KMP payment libs or native Billing bridge |

## General approach when the framework is unclear

1. Search the whole repo for any `AndroidManifest.xml` — there may be
   multiple (per module, per build variant, or generated under
   `platforms/`/`build/` for hybrid frameworks). Prefer the one under
   `app/src/main` (or the equivalent app module) as the merged baseline,
   but check flavor-specific manifests for additional permissions.
2. Search broadly for permission declarations and high-risk permission
   usage regardless of location:
   ```
   grep -rn "uses-permission" --include=AndroidManifest.xml .
   grep -rln "targetSdkVersion\|targetSdk " .
   grep -rn "BillingClient\|billingclient\|in_app_purchase\|react-native-iap\|purchases_flutter" .
   ```
3. For cross-platform frameworks, also check the shared/JS/Dart/C# code
   for permission requests, tracking/ads SDK initialization, and payment
   SDK usage — the *request* may originate there even if the declared
   permission lives in a platform-specific manifest.
4. If the project is built via CI (Fastlane, EAS Build, Bitrise), check
   build config files and config plugins (Expo config plugins, Cordova
   hooks, Unity post-process scripts) that inject manifest entries or
   Gradle dependencies at build time — these are easy to miss when only
   reading source config.
5. `targetSdkVersion`/`compileSdkVersion` requirements for Play Store
   submissions change roughly annually — verify the value found in
   config against Play Console's current published requirement rather
   than assuming a fixed number.
