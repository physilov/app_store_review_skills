---
name: ios-app-store-review
description: Reviews an iOS app's source code, configuration, metadata, and assets against Apple's App Store Review Guidelines to find likely rejection reasons before submission. Use when preparing an iOS/iPadOS/macOS app for App Store submission, responding to a rejection from App Review, or auditing a codebase for App Store compliance.
---

# iOS App Store Review

Audit an iOS (or iPadOS/macOS/visionOS) app for compliance with Apple's
[App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
before it is submitted to App Review, or to diagnose an existing rejection.

This skill is framework-agnostic: the guidelines apply to the compiled
binary submitted to App Review, regardless of whether the app is built
with native Xcode/Swift, Flutter, React Native, Expo, Ionic/Capacitor,
Cordova, Unity, .NET MAUI/Xamarin, or Kotlin/Compose Multiplatform.

## Workflow

1. **Scope the review.** Identify the project's framework/toolchain, then
   use `reference/framework-locations.md` to locate the equivalent of
   `Info.plist`, entitlements, privacy manifest
   (`PrivacyInfo.xcprivacy`), and IAP/payment code for that framework
   (these may live in platform-specific subfolders, generated at build
   time via config plugins, or declared in a cross-platform config file
   like `app.json`/`pubspec.yaml`/`capacitor.config`). Also note any App
   Store Connect metadata files (descriptions, screenshots, age rating
   questionnaire) available in the repo.

2. **Run the checklist.** Work through
   `reference/guidelines-checklist.md`, which groups the most common
   rejection causes by Guideline section (1 Safety, 2 Performance,
   3 Business, 4 Design, 5 Legal). For each item:
   - Search the codebase for evidence the requirement is met or violated
     (e.g. `grep` for `NSCameraUsageDescription`, third-party SDKs, IAP
     code, ad networks, login flows).
   - Flag missing usage-description strings, missing privacy manifests,
     hardcoded test/demo content, broken links, placeholder data, crash
     risks, and anything that looks like a private API usage.

3. **Check Info.plist & entitlements.** Verify required usage description
   keys exist for every permission API actually used (camera, photos,
   location, microphone, contacts, health, tracking/ATT, etc.), and that
   entitlements match capabilities actually used (Push, Sign in with
   Apple, App Groups, Background Modes).

4. **Check in-app purchase & subscription flows** if present: Apple's IAP
   must be used for digital goods/services (Guideline 3.1.1), restore
   purchase must exist, subscription terms/pricing must be disclosed
   pre-purchase, and external payment links for digital content are
   restricted.

5. **Check account & data requirements:** if the app supports account
   creation, it must also offer in-app account deletion (5.1.1(v)). If it
   offers third-party login (Sign in with Google/Facebook/etc.), Sign in
   with Apple is generally required as an equivalent option (4.8).

6. **Check tracking & privacy:** any use of IDFA, analytics SDKs, or
   cross-app/cross-site tracking requires an `NSUserTrackingUsageDescription`
   string and an ATT prompt before tracking (Guideline 5.1.2). Cross-check
   the App Privacy "nutrition label" data types against what the code
   actually collects.

7. **Report findings** as a prioritized list: blockers (would almost
   certainly cause rejection), warnings (commonly flagged, worth fixing),
   and notes (best practice / metadata polish). For each finding, cite the
   relevant guideline number and the file/line of evidence.

## Reference material

- `reference/guidelines-checklist.md` — condensed checklist of the most
  frequently cited App Store Review Guideline sections with concrete
  code/config signals to look for.
- `reference/framework-locations.md` — table of where to find
  `Info.plist`, entitlements, privacy manifest, and IAP code across
  common iOS app frameworks.
