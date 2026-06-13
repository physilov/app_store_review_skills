# Google Play Developer Program Policies — Compliance Checklist

This is a condensed, code-review-oriented checklist derived from Google's
Play Developer Program Policies. It is **not** a substitute for reading
the official policies at
https://play.google.com/about/developer-content-policy/ — use it to
focus a code/config audit on issues that most commonly cause rejections
or app suspensions.

## Restricted Content

- No content that violates Google's content policies: hate speech,
  violence, sexually explicit material, child endangerment, terrorism,
  illegal activities (unlicensed gambling/drugs/weapons sales).
- User-generated content (UGC): apps must have a content moderation
  strategy — reporting/blocking mechanisms, and a way to remove
  objectionable content (search for `report`, `block`, `moderation`).
- Apps facilitating real-money gambling must hold appropriate licenses
  and use Google's gambling content declaration; region-gate
  accordingly.

## Privacy, Deceptive Behavior & Device/Network Abuse

- **Data safety form accuracy** — Every SDK that collects data
  (Firebase Analytics, Crashlytics, ad networks, attribution SDKs, etc.)
  must be reflected in the Play Console Data safety declaration. Search
  `build.gradle`/`build.gradle.kts` dependencies for
  `com.google.firebase`, `com.google.android.gms:play-services-ads`,
  `com.facebook.android:facebook-*`, analytics/attribution SDKs
  (Adjust, AppsFlyer, Branch, etc.).
- **Privacy policy** — Required if the app requests any sensitive
  permission or handles personal/sensitive user data. Verify a privacy
  policy URL is set in Play Console and (ideally) linked in-app.
- **Permissions policy** — For each "restricted" permission below,
  confirm a corresponding, justifiable feature exists in the code; if
  not, flag for removal:
  - `READ_SMS` / `RECEIVE_SMS` / `READ_CALL_LOG` /
    `WRITE_CALL_LOG` / `PROCESS_OUTGOING_CALLS` — SMS/Call Log
    permissions, restricted to default SMS/dialer/Assistant apps.
  - `ACCESS_BACKGROUND_LOCATION` — must have a clear, prominent
    in-app disclosure and feature that requires background location;
    foreground-only alternative should be considered.
  - `QUERY_ALL_PACKAGES` — broad visibility of installed apps; must be
    justified (often replace with `<queries>` elements for specific
    packages).
  - `MANAGE_EXTERNAL_STORAGE` (all-files access) — only for file
    manager/antivirus-class apps; most apps should use scoped storage /
    `MediaStore` / SAF instead.
  - `SYSTEM_ALERT_WINDOW` (draw over other apps) — must not be used to
    create deceptive overlays.
  - `REQUEST_INSTALL_PACKAGES` — sideloading APKs must not be used to
    distribute malware/unreviewed code.
  - `BIND_ACCESSIBILITY_SERVICE` — Accessibility API may only be used to
    help users with disabilities, not to gain unrelated device control.
- **Deceptive behavior** — No disguising the app's icon/name after
  install, no fake system dialogs, no impersonating system UI (battery
  warnings, "virus found" dialogs) to scare users into action.
- **Mobile Unwanted Software (MUWS)** — App must not interfere with,
  disable, or hide other apps' notifications/updates, and must not
  contain hidden functionality unrelated to its stated purpose.

## User Data — Prominent Disclosure & Consent

- For sensitive data (location, microphone/camera, SMS, call logs,
  contacts, health data): app must show a clear, in-app, runtime
  disclosure of what's collected and why, *before* the permission
  request, and obtain affirmative user consent — a generic permission
  dialog alone is not sufficient.
- App must not collect data via accessibility services for purposes
  unrelated to accessibility.

## Monetization & Ads

- **Google Play Billing** required for in-app purchases of digital
  goods/content/subscriptions consumed within the app. Search for
  `com.android.billingclient`, and flag third-party payment SDKs
  (Stripe, PayPal, custom web checkouts) used for digital goods.
- **Ad placement** — ads must be clearly distinguishable from app
  content, must not mimic system notifications/warnings, must not be
  placed so users accidentally click them (e.g., directly behind/under
  interactive UI), and full-screen interstitials must have a clear,
  immediate close/skip option.
- **Subscriptions** — must clearly disclose price, billing period, and
  renewal terms before purchase; avoid forced auto-enrollment without
  clear consent.

## Families & Designed for Families

- If the app's declared target audience includes children:
  - Ads SDKs must be from Google's approved Families-compliant list (no
    SDKs that use device fingerprinting or AD_ID without proper
    handling for child users).
  - No collection of `AD_ID` for children, and contextual rather than
    behavioral ads where required.
  - Content must be age-appropriate; no external links to non-Families
    content without safeguards.

## Spam & Minimum Functionality

- App must offer genuine functionality/value — flag if the app is just a
  thin WebView wrapper with no offline handling, error states, or native
  features.
- Avoid repetitive/near-duplicate apps from the same developer (template
  spam) and keyword-stuffed titles/descriptions.
- Notifications must not be used purely for ads/spam unrelated to app
  function; check for excessive `NotificationManager` usage tied to
  marketing.

## Security

- **Dynamic code loading** — Search for `DexClassLoader`,
  `PathClassLoader`, or runtime download-and-execute of `.dex`/`.so`
  files; this is heavily restricted and a common malware signal.
- **WebView configuration** — flag `setJavaScriptEnabled(true)` combined
  with `addJavascriptInterface` exposing sensitive APIs to untrusted web
  content, and `setAllowFileAccess`/`setAllowUniversalAccessFromFileURLs`
  enabled unnecessarily.
- **Cleartext traffic** — check `android:usesCleartextTraffic` and
  network security config; HTTP endpoints handling sensitive data should
  use TLS.
- **Exported components** — review `AndroidManifest.xml` for
  `android:exported="true"` activities/services/receivers/providers that
  don't need to be exported, especially those handling deep links or
  intents with sensitive actions.
- **API level** — verify `targetSdkVersion` in
  `build.gradle`/`build.gradle.kts` meets Play's current minimum
  requirement for new apps/updates (check the latest Play Console
  requirement, as this increases roughly yearly).

## Quick grep starting points

```
# Manifest permissions vs usage
grep -n "uses-permission" app/src/main/AndroidManifest.xml
grep -rn "checkSelfPermission\|requestPermissions\|ActivityCompat.requestPermissions"

# High-risk permission strings to cross-check against code usage
grep -E "READ_SMS|READ_CALL_LOG|ACCESS_BACKGROUND_LOCATION|QUERY_ALL_PACKAGES|MANAGE_EXTERNAL_STORAGE|SYSTEM_ALERT_WINDOW|REQUEST_INSTALL_PACKAGES|BIND_ACCESSIBILITY_SERVICE" app/src/main/AndroidManifest.xml

# Billing / payments
grep -rn "com.android.billingclient\|BillingClient\|Stripe\|PayPal" --include=*.gradle* --include=*.kt --include=*.java

# Ads / analytics / attribution SDKs
grep -E "firebase|play-services-ads|facebook-android-sdk|AppsFlyer|adjust|branch" -i app/build.gradle*

# Dynamic code loading
grep -rn "DexClassLoader\|PathClassLoader" --include=*.kt --include=*.java

# WebView risk signals
grep -rn "setJavaScriptEnabled\|addJavascriptInterface\|setAllowFileAccess\|setAllowUniversalAccessFromFileURLs" --include=*.kt --include=*.java

# Cleartext / exported components
grep -n "usesCleartextTraffic\|android:exported" app/src/main/AndroidManifest.xml

# targetSdkVersion
grep -rn "targetSdkVersion\|targetSdk " app/build.gradle*
```
