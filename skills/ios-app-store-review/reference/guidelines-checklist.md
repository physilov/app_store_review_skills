# Apple App Store Review Guidelines — Compliance Checklist

This is a condensed, code-review-oriented checklist derived from Apple's
App Store Review Guidelines. It is **not** a substitute for reading the
official guidelines at
https://developer.apple.com/app-store/review/guidelines/ — use it to
focus a code/config audit on the issues that most commonly cause
rejections.

## 1. Safety

- **1.1 Objectionable Content** — No content that is defamatory,
  discriminatory, or likely to humiliate/harass. Check user-generated
  content (UGC) features for moderation/reporting tools.
- **1.2 User-Generated Content** — Apps with UGC or chat must have: a
  method to filter objectionable content, a mechanism to report
  offensive content/block abusive users, and published contact info for
  reporting concerns. Search for `report`, `block`, `flag` UI in social
  features.
- **1.3 Kids Category** — Apps in Kids category must not include
  third-party analytics/advertising except from a small approved list,
  and must not link out to external content without a parental gate.
- **1.4 Physical Harm** — Medical/health apps making diagnoses must come
  from a recognized institution; no apps that encourage drug use, excess
  alcohol/tobacco, or dangerous activity by minors.
- **1.5 Developer Information** — Functional support URL and contact info
  must be present in App Store Connect metadata.

## 2. Performance

- **2.1 App Completeness** — No placeholder text ("Lorem ipsum"), TODO
  screens, demo/test data, broken links, or non-functional buttons.
  Search for `TODO`, `FIXME`, `lorem ipsum`, `example.com`,
  `placeholder`, hardcoded `test@test.com`-style data left in UI strings.
- **2.1 Crashes/Bugs** — Look for obvious crash risks: force-unwraps
  (`!`) on optionals from network/user input, unhandled exceptions, and
  missing error handling around critical flows (login, payment, camera).
- **2.2 Beta Testing** — No references to beta/TestFlight-only features
  or "beta" branding shipping to production builds.
- **2.3 Accurate Metadata** — App name, icon, description, and screenshots
  in App Store Connect must accurately represent the binary's actual
  features (no mention of features/platforms not implemented).
- **2.3.1** — App must not include hidden, dormant, or undocumented
  features (e.g., debug menus, hidden "god mode" flags, remote feature
  flags that change core functionality without re-review).
- **2.4 Hardware Compatibility** — Apps must run on supported devices;
  check `UIRequiredDeviceCapabilities` and minimum OS (`MinimumOSVersion`)
  match what the code actually requires.
- **2.5.1 Public APIs only** — Search for private API usage (selectors
  like `_private`, undocumented frameworks, reflection-based access to
  private classes) which causes automatic rejection.
- **2.5.4 Background Modes** — Background modes declared in
  `Info.plist` (`UIBackgroundModes`) must correspond to functionality
  actually implemented (audio, location, VoIP, etc.). Unused background
  modes are a common rejection reason.
- **2.5.6 Push Notifications** — Must not be required for app
  functionality unless the app's core function depends on them, and must
  not be used for ads/marketing/promotions without consent.

## 3. Business

- **3.1.1 In-App Purchase** — Digital goods, subscriptions, unlockable
  content/features must use Apple's In-App Purchase API
  (`StoreKit`/`SKPaymentQueue`/`StoreKit2`). Search for third-party
  payment SDKs (Stripe, PayPal, etc.) used for digital content — this is
  a major rejection cause. Physical goods/services consumed outside the
  app are exempt.
- **3.1.1 Restore Purchases** — Apps with paid content/subscriptions must
  provide a "Restore Purchases" mechanism. Search for
  `restoreCompletedTransactions` / `AppStore.sync()`.
- **3.1.2 Subscriptions** — Must clearly disclose: title, length, price,
  and what's included, before purchase. Auto-renewal terms must be
  shown.
- **3.1.3(b) "Reader" Apps** — Apps that allow access to previously
  purchased content/subscriptions from external sources may provide
  account creation/login without IAP, but may not link to external
  purchase flows from within the app.
- **3.2.1 Acceptable Business Models** — No mechanisms to bypass IAP fees
  (e.g., "buy credits on our website for a discount" flows inside the
  app).

## 4. Design

- **4.0 Design** — Apps should follow Apple's Human Interface Guidelines;
  avoid imitating system UI in misleading ways.
- **4.2 Minimum Functionality** — App must provide lasting value beyond a
  simple website wrapper; pure WebView wrappers with no native
  functionality are commonly rejected.
- **4.2.3 Web clips/wrappers** — If the app is primarily a wrapper around
  a website, ensure there's meaningful native functionality (push
  notifications, offline support, native UI) added.
- **4.3 Spam** — Avoid creating multiple apps with near-identical
  functionality (template/spam apps).
- **4.5.4 Push for Marketing** — Don't use push notifications for
  marketing/advertising unless user opted in via an in-app toggle.
- **4.7 Mini Apps/Games/HTML5** — If hosting mini-programs, plugins, or
  game streaming, ensure compliance with content guidelines for that
  embedded content too.
- **4.8 Sign in with Apple** — If the app exclusively offers third-party
  login (Facebook, Google, etc.) or its own account system as login
  options, it generally must also offer Sign in with Apple as an
  equivalent, privacy-preserving option. Search for `ASAuthorization`,
  `SignInWithAppleButton`, and compare against other login SDKs present.

## 5. Legal

- **5.1.1(i) Data Collection & Storage** — Must obtain consent before
  collecting personal data; privacy policy link required in App Store
  Connect and (if the app collects data) in-app.
- **5.1.1(ix) Account Sign-Up** — If users can create an account, the app
  must let them initiate deletion of their account from within the app
  (not just a "contact support to delete" flow). Search for an account
  deletion screen/endpoint.
- **5.1.2 Data Use and Sharing / App Tracking Transparency** — Any code
  that accesses `IDFA`
  (`ASIdentifierManager.advertisingIdentifier`) or uses tracking SDKs
  (ad attribution, cross-app analytics) must call
  `ATTrackingManager.requestTrackingAuthorization` and gate
  tracking-related behavior on the user's response. Verify
  `NSUserTrackingUsageDescription` exists in `Info.plist`.
- **5.1.3 Health/Children's data** — Extra restrictions on collecting
  health and children's data; verify COPPA-style protections if the app
  targets children.
- **5.2 Intellectual Property** — No unauthorized use of third-party
  trademarks, copyrighted assets (music, fonts, icons), or impersonation
  of other apps/brands.
- **5.3 Gaming, Gambling, and Lotteries** — Real-money gaming/gambling
  features require appropriate licensing and age-gating; verify region
  restrictions are implemented.
- **5.6 Developer Code of Conduct** — No deceptive UI patterns
  (manipulative "dark patterns" in subscription flows, fake close
  buttons, etc.).

## Privacy Manifest & Required Reason APIs

- Confirm a `PrivacyInfo.xcprivacy` file exists and lists:
  - `NSPrivacyTracking` (true/false) and `NSPrivacyTrackingDomains`.
  - `NSPrivacyCollectedDataTypes` matching what's actually collected.
  - `NSPrivacyAccessedAPITypes` for any "required reason" APIs used
    (e.g., `UserDefaults`, file timestamps, disk space, system boot
    time) — including those pulled in transitively by third-party SDKs.

## Quick grep starting points

```
# Usage description keys vs APIs used
grep -ri "NS.*UsageDescription" Info.plist
grep -rn "AVCaptureDevice\|CLLocationManager\|PHPhotoLibrary\|EventKit\|HealthKit\|CNContactStore" --include=*.swift --include=*.m

# IAP / payments
grep -rn "SKPaymentQueue\|StoreKit\|Stripe\|PayPal\|braintree" -i

# Tracking / IDFA
grep -rn "ASIdentifierManager\|ATTrackingManager\|AdSupport" -i

# Private API smells
grep -rn "performSelector\|valueForKey:\"_\|setValue:.*forKey:\"_" -i

# Placeholder / debug content
grep -rni "lorem ipsum\|todo\|fixme\|test@test\|example.com"
```
