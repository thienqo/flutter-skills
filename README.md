# Flutter Skills

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-41-2ea44f)](skills/)
[![Validation](https://github.com/thienqo/flutter-skills/actions/workflows/validate-repository.yml/badge.svg)](https://github.com/thienqo/flutter-skills/actions/workflows/validate-repository.yml)
[![License](https://img.shields.io/badge/License-BSD--3--Clause-blue)](LICENSE)

Practical Agent Skills for building, reviewing, testing, and shipping Flutter and Dart apps.

Focused guidance that respects your architecture and packages, checks API assumptions, and backs completion claims with evidence.

## Quick start

Choose your agent and skills interactively:

```sh
npx @thiennc/flutter-skills
```

This installs skills in the current project. Add `--global` to install them for your user account.

<details>
<summary>Other install options</summary>

### Presets and lifecycle

```sh
npx @thiennc/flutter-skills --preset core     # Core workflow, Dart 3, architecture, state, testing
npx @thiennc/flutter-skills --preset auto     # Auto-detect packages from pubspec.yaml + core
npx @thiennc/flutter-skills presets           # List all presets (core, ui, data, ship, platform, full)
npx @thiennc/flutter-skills status            # Check installed versions
npx @thiennc/flutter-skills update            # Update installed Flutter skills
npx @thiennc/flutter-skills remove --all      # Uninstall the Flutter skills this package installed
```

### Codex and Claude Code plugins

Codex:

```sh
codex plugin marketplace add thienqo/flutter-skills
codex plugin add flutter-skills@flutter-skills
```

Claude Code:

```sh
/plugin marketplace add thienqo/flutter-skills
/plugin install thienqo-flutter-skills@flutter-skills
```

### VS Code

You can also install it from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=thienqo.flutter-skills).

</details>

## Use

After installation, describe your Flutter task in plain language. Agents with automatic skill selection can choose from the skills you enabled.

In Codex, type `$flutter-app-workflow` for end-to-end feature delivery or name a specialist such as `$flutter-openapi-client` for Swagger work. [Codex skill invocation](https://learn.chatgpt.com/docs/build-skills)

## How it works

```mermaid
flowchart LR
  A[Choose skills<br/>Preset · auto-detect · individual] --> B[Install for your agent]
  C[Describe your task] --> D[Select or invoke a matching skill]
  B --> D
  D --> E[Read focused guidance<br/>and relevant references]
  E --> F[Do the work]
  F --> G[Verify with suitable evidence]
```

## Catalog

Browse **41 skills** for Dart, architecture, UI, media, payments, APIs, testing, debugging, and release delivery.

<details>
<summary>Browse all skills</summary>

| Area | Skills |
|---|---|
| Workflow | `flutter-app-workflow`, `flutter-dependency-upgrades`, `flutter-build-release`, `flutter-ci-cd`, `flutter-device-testing` |
| Dart | `dart-language`, `dart-concurrency` |
| Architecture | `flutter-architecture`, `flutter-state-management` |
| UI | `flutter-ui-design`, `flutter-figma-workflow`, `flutter-visual-effects`, `flutter-ui-patterns`, `flutter-responsive-layout`, `flutter-text-rendering`, `flutter-animation`, `flutter-navigation` |
| Data & AI | `flutter-networking`, `flutter-openapi-client`, `flutter-persistence`, `flutter-ai-integration` |
| Location & maps | `flutter-location-maps` (permissions, map interaction, nearby search, address picking) |
| Media | `flutter-media` (capture, QR and barcode scanning, music and video playback, livestreams, calls, screen sharing) |
| Identity & product | `flutter-authentication`, `flutter-in-app-purchases`, `flutter-payments-checkout`, `flutter-product-analytics`, `flutter-remote-config` |
| Quality | `flutter-code-review`, `flutter-security`, `flutter-testing`, `flutter-runtime-debugging`, `flutter-performance`, `flutter-observability`, `flutter-accessibility`, `flutter-localization` |
| Platform & packages | `flutter-background-execution`, `flutter-platform-integration`, `flutter-package-development`, `flutter-notifications`, `flutter-webview` |

</details>

## Quality

The collection is checked against **278 behavior-focused evaluation cases** and **98 cross-catalog routing cases**. See the [measured results](benchmarks/README.md) or [contribution guidelines](CONTRIBUTING.md).

## License

[BSD 3-Clause](LICENSE). Independent project; not affiliated with or endorsed by Google or the Flutter team. Flutter and Dart are trademarks of Google LLC. Questions? Contact thienngo.tech@gmail.com.
