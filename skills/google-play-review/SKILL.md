---
name: google-play-review
description: Reviews an Android app's source code, manifest, configuration, and Play Console metadata against Google Play's Developer Program Policies to find likely policy violations or rejection causes before submission. Use when preparing an Android app for Google Play submission, responding to a Play Console policy rejection, or auditing a codebase for Play Store compliance.
---

# Google Play Store Review

Audit an Android app for compliance with the
[Google Play Developer Program Policies](https://play.google.com/about/developer-content-policy/)
before release, or to diagnose an existing policy rejection/suspension.

This skill is framework-agnostic: the policies apply to the compiled
APK/AAB submitted to Play, regardless of whether the app is built with
native Android Studio/Kotlin/Java, Flutter, React Native, Expo,
Ionic/Capacitor, Cordova, Unity, .NET MAUI/Xamarin, or Kotlin/Compose
Multiplatform.

## Workflow

1. **Scope the review.** Identify the project's framework/toolchain, then
   use `reference/framework-locations.md` to locate
   `AndroidManifest.xml`, the Gradle config (`targetSdkVersion`/
   `compileSdkVersion`/permissions/dependencies), and billing setup for
   that framework (these may live in platform-specific subfolders,
   generated at build time via config plugins, or declared in a
   cross-platform config file like `app.json`/`pubspec.yaml`/
   `capacitor.config`). Also note any Play Console metadata (Data safety
   form, content rating questionnaire, store listing copy) available in
   the repo.

2. **Run the checklist.** Work through
   `reference/policy-checklist.md`, which groups common rejection causes
   by policy area (Restricted Content, Privacy/Deceptive Behavior,
   Permissions, Monetization/Ads, Families, Spam/Minimum Functionality,
   Security). For each item, search the codebase for evidence and flag
   gaps.

3. **Check the Manifest & permissions.** For every dangerous or
   sensitive permission declared (e.g. `READ_SMS`, `READ_CALL_LOG`,
   `ACCESS_BACKGROUND_LOCATION`, `QUERY_ALL_PACKAGES`,
   `MANAGE_EXTERNAL_STORAGE`, `SYSTEM_ALERT_WINDOW`,
   `REQUEST_INSTALL_PACKAGES`), confirm the permission is actually used
   in code and that its use matches a permitted use case under Google's
   Restricted Permissions policies. Unused or unjustified high-risk
   permissions are a leading rejection cause.

4. **Check `targetSdkVersion`.** Must meet Play's current minimum target
   API level requirement for new apps and updates (check against the
   latest published requirement — historically Android 13/14 level;
   verify the current cycle).

5. **Check Data safety / privacy.** Cross-reference what the code
   actually collects/transmits (SDKs for analytics, ads, crash
   reporting, location, contacts, etc.) against the Play Console "Data
   safety" form and the in-app/linked privacy policy. Verify a privacy
   policy URL is configured if any personal/sensitive data is collected.

6. **Check ads & monetization.** If AdMob or other ad SDKs are present,
   verify ads are clearly distinguishable from content, not placed in a
   way that causes accidental clicks, and that interstitials don't block
   core functionality (e.g., back button / exit flows).

7. **Check billing.** Apps selling digital goods/content/subscriptions
   consumed within the app must use Google Play Billing
   (`com.android.vending.BILLING` / Play Billing Library). Search for
   third-party payment SDKs used for digital goods.

8. **Check Families policy** (if targeting children or has a mixed
   audience): no ads SDKs that don't support the Families program, no
   inappropriate content, and `AD_ID` / data collection must comply with
   children's privacy requirements.

9. **Check for deceptive/abusive behavior:** mining cryptocurrency,
   device-locking/ransomware-like behavior, disabling Play Protect
   warnings, repeated/aggressive permission requests, or any code that
   downloads and executes new code/DEX files at runtime (dynamic code
   loading is heavily restricted).

10. **Report findings** as a prioritized list: blockers, warnings, and
    notes, each citing the relevant policy area and file/line evidence.

## Reference material

- `reference/policy-checklist.md` — condensed checklist of the most
  frequently cited Google Play policy areas with concrete code/config
  signals to look for.
- `reference/framework-locations.md` — table of where to find
  `AndroidManifest.xml`, Gradle config, and billing setup across common
  Android app frameworks.
