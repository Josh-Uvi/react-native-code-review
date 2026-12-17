# React Native Code Review

A multi-agent Antigravity code review plugin for React Native pull requests, branches, commits, and local diffs. Adapted from [react/react-native/.expo-code-review](https://github.com/react/react-native/tree/main/.expo-code-review) and rebranded from Expo Code Review to React Native for Antigravity.

## Reviewers & Coordinator

| Agent | Focus | When it runs |
| :--- | :--- | :--- |
| `react-native-review-security` | Exploitable security, secrets, JSI/JNI trust boundaries, workflow supply chain | Always |
| `react-native-review-contracts` | Public API, Codegen specs, feature flags, cross-platform contracts (`__overall_pr_risk__`) | Always |
| `react-native-review-js-flow` | JavaScript, Flow, TypeScript, and Node runtime correctness | When JS/Flow/TS files change |
| `react-native-review-native` | C++, Objective-C++, Swift, Kotlin, Java, and JNI runtime correctness | When C++/Android/Apple files change |
| `react-native-review-build-release` | Gradle, CMake, CocoaPods, SwiftPM, npm packaging, release scripts, CI workflows | When build/package/workflow files change |
| `react-native-review-coordinator` | Deduplicates, judges severity, normalizes presentation, and issues final decision | After all specialist reviewers finish |

## Usage

Ask the agent to review changes using the `react-native-code-review` skill:

- `"Review the current git diff using React Native code review"`
- `"Review PR #12345 in this React Native repository"`
- `"Run a security and API contract review on my staged changes"`

## Inline Suppression

To suppress a specific finding on a line, place a comment containing `react-native-code-review-ignore: <reason>` on the flagged line or the line immediately above it. Only that directive suppresses a finding for that line; PR descriptions or informal comments do not downgrade or suppress findings.

## Configuration & Defaults

By default (see [defaults.jsonc](./skills/react-native-code-review/references/defaults.jsonc)):

- Only `critical` and `warning` findings are surfaced (`policy.includeSuggestions: false`).
- Lockfiles, `*.min.js`, `*.map`, `__snapshots__/*.snap`, and `@generated` files are filtered from diffs and passed by name so reviewers do not falsely report them as missing.
- Diffs above 1000 changed lines or 20 files are split into chunks, with `react-native-review-contracts` running across the full manifest.
- If explicitly asked to post a GitHub PR comment, `<!-- react-native-ai-code-reviewer -->` is used as the marker to find and update a single comment.

Repositories may override defaults by adding `.react-native-code-review/config.jsonc` at the repository root.
