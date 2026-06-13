# App Store Review Skills

Agent skills that help coding agents audit mobile apps for compliance
with Apple's App Store Review Guidelines and Google's Play Developer
Program Policies before submission.

## Skills

- [`skills/ios-app-store-review`](skills/ios-app-store-review/SKILL.md) —
  Reviews iOS/iPadOS/macOS apps against Apple's App Store Review
  Guidelines (Safety, Performance, Business, Design, Legal), including
  `Info.plist`, entitlements, privacy manifest, IAP, and App Tracking
  Transparency checks.
- [`skills/google-play-review`](skills/google-play-review/SKILL.md) —
  Reviews Android apps against Google Play's Developer Program Policies
  (restricted permissions, Data safety, Play Billing, ads placement,
  Families, security/dynamic code loading checks).

Both skills are **framework-agnostic** — review applies to the compiled
binary, so the same checklists work whether the app is built with native
Xcode/Android Studio, Flutter, React Native, Expo, Ionic/Capacitor,
Cordova, Unity, .NET MAUI/Xamarin, or Kotlin/Compose Multiplatform. Each
skill includes a `reference/framework-locations.md` table mapping common
frameworks to where their manifest/Info.plist/entitlements/Gradle config
actually live.

Each skill follows the [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills)
format: a `SKILL.md` with YAML frontmatter (`name`, `description`) plus a
`reference/` directory with detailed checklists the agent loads on
demand.

## Using with Claude Code

Claude Code discovers skills automatically. To enable these skills in a
project, copy or symlink the skill directories into `.claude/skills/`:

```sh
mkdir -p .claude/skills
cp -r skills/ios-app-store-review skills/google-play-review .claude/skills/
```

Claude Code will then surface these skills when you ask things like
"review this app for App Store guideline compliance" or "will this pass
Google Play review?".

## Using with other coding agents

The `SKILL.md` files are plain Markdown with a small YAML frontmatter
header and contain no Claude-specific syntax, so they can be used as
system/instruction prompts (or pasted as task context) for other coding
agents (e.g. Cursor, GitHub Copilot Workspace, Aider). Point the agent at
the relevant `SKILL.md` plus its `reference/*.md` checklist and ask it to
follow the workflow against the target codebase.

## Disclaimer

These checklists are condensed summaries intended to focus a code review;
they are not exhaustive and are not a substitute for the official, current
guidelines:

- Apple App Store Review Guidelines: https://developer.apple.com/app-store/review/guidelines/
- Google Play Developer Program Policies: https://play.google.com/about/developer-content-policy/

Guidelines change frequently — always confirm current requirements
against the official sources before submission.
