# React Native Code Review

A multi-agent code review plugin and self-contained Agent Skill for React Native pull requests, branches, commits, and local diffs. Adapted from [react/react-native/.expo-code-review](https://github.com/react/react-native/tree/main/.expo-code-review) and rebranded from Expo Code Review to React Native for Antigravity, Claude Code, OpenAI Codex, `omp`, and any Agent Skills-compatible or open-source coding agent.

This repository is **public** and ready to install directly from GitHub (`https://github.com/Josh-Uvi/react-native-code-review`).

## Quick Install from GitHub

| Coding Agent / Harness | Remote Install Command |
| :--- | :--- |
| **Claude Code / Cowork** | `claude plugin marketplace add Josh-Uvi/react-native-code-review && claude plugin install react-native-code-review@react-native-code-review` |
| **OpenAI Codex CLI** | `codex plugin marketplace add Josh-Uvi/react-native-code-review && codex plugin add react-native-code-review@react-native-code-review` |
| **Antigravity CLI / App** | `agy plugin install https://github.com/Josh-Uvi/react-native-code-review` (or via `/plugin` → install from URL) |
| **Any Agent Skills-compatible agent** (Cursor, Windsurf, OpenCode, GitHub Copilot, Cline, Roo Code, Goose, etc.) | `npx skills add Josh-Uvi/react-native-code-review` |
| **omp** | `omp plugin marketplace add Josh-Uvi/react-native-code-review && omp plugin install react-native-code-review@react-native-code-review` |

The `skills/react-native-code-review/` directory is 100% self-contained (bundling `shared.md`, `defaults.jsonc`, and all role prompts in `references/reviewers/`), so skill-only installers like `npx skills add` work out of the box without needing `agents/`.

## Run Guide

### 1. By Target (Local vs. Remote Reviews)

Run these prompts inside your React Native repository after installing (or loading locally):

- **Local diffs & commits:**
  - Uncommitted working tree: `"Review my uncommitted changes using react-native-code-review"`
  - Staged changes only: `"Review my staged git diff using react-native-code-review"`
  - Branch comparison: `"Review the diff between main and HEAD using react-native-code-review"`
  - Specific commit: `"Review commit <sha> using react-native-code-review"`
  - Scoped lens subset: `"Run a security and API contract review on my staged changes"`
  - Include low-severity suggestions: `"Review my branch diff with includeSuggestions: true"`
- **Remote GitHub Pull Requests** (requires an authenticated `gh` CLI session):
  - Read-only PR review: `"Review PR #12345 using react-native-code-review"`
  - Post or update a single PR comment on GitHub (opt-in): `"Review PR #12345 using react-native-code-review and post the review comment"` — embeds `<!-- react-native-ai-code-reviewer -->` so subsequent runs update the same comment instead of creating duplicates.

### 2. By Coding Agent (Local & Remote Setup + How to Run)

#### Claude Code & Claude Cowork
- **Remote install:**
  ```sh
  claude plugin marketplace add Josh-Uvi/react-native-code-review
  claude plugin install react-native-code-review@react-native-code-review
  ```
- **Local run from a git clone** (no install needed):
  ```sh
  git clone https://github.com/Josh-Uvi/react-native-code-review.git
  cd /path/to/your-react-native-repo
  claude --plugin-dir /path/to/react-native-code-review
  ```
- **How to run:**
  - Interactive: `/react-native-code-review:react-native-code-review Review my staged changes` (or ask in plain English).
  - One-shot CLI:
    ```sh
    claude --plugin-dir /path/to/react-native-code-review -p "Review my current git diff using react-native-code-review"
    ```

#### OpenAI Codex CLI & Codex / ChatGPT Desktop
- **Remote install (Codex CLI):**
  ```sh
  codex plugin marketplace add Josh-Uvi/react-native-code-review
  codex plugin add react-native-code-review@react-native-code-review
  ```
- **Local install (skill bundle):**
  ```sh
  git clone https://github.com/Josh-Uvi/react-native-code-review.git
  # Project-scoped (inside your React Native repo):
  mkdir -p .agents/skills && cp -R /path/to/react-native-code-review/skills/react-native-code-review .agents/skills/
  # Or global:
  mkdir -p ~/.agents/skills && cp -R /path/to/react-native-code-review/skills/react-native-code-review ~/.agents/skills/
  ```
- **How to run:** Start a fresh session, select or mention the `react-native-code-review` skill, and specify your target (e.g., `"Use react-native-code-review to review git diff main...HEAD"`). Codex dispatches fresh-context subagents (`fork_context: false` / `fork_turns: "none"`) reading the bundled reference files.

#### Antigravity (CLI, App, IDE Extension)
- **Remote install:**
  ```sh
  agy plugin install https://github.com/Josh-Uvi/react-native-code-review
  ```
  (Or run `/plugin` in Antigravity App / IDE and install from `https://github.com/Josh-Uvi/react-native-code-review`.)
- **Local install from a git clone:**
  ```sh
  git clone https://github.com/Josh-Uvi/react-native-code-review.git
  # Global install:
  mkdir -p ~/.gemini/config/plugins/react-native-code-review
  cp -R react-native-code-review/{plugin.json,README.md,agents,assets,skills} ~/.gemini/config/plugins/react-native-code-review/
  # Or workspace-scoped (inside your React Native repo):
  mkdir -p .agents/plugins/react-native-code-review
  cp -R react-native-code-review/{plugin.json,README.md,agents,assets,skills} .agents/plugins/react-native-code-review/
  ```
- **How to run:** Invoke `/react-native-code-review` or prompt `"Review my uncommitted changes using react-native-code-review"`. Antigravity spawns the named `react-native-review-*` subagents in parallel via `invoke_subagent`.

#### Open-Source & Agent Skills-Compatible Agents
*(Cursor, Windsurf, OpenCode, GitHub Copilot, Cline, Roo Code, Goose, `omp`, etc.)*
- **Remote install via `skills` CLI:**
  ```sh
  # Current project:
  npx skills add Josh-Uvi/react-native-code-review
  # Global across projects, or targeting a specific agent:
  npx skills add Josh-Uvi/react-native-code-review -g
  npx skills add Josh-Uvi/react-native-code-review --agent cursor
  ```
- **Remote install for `omp`:**
  ```sh
  omp plugin marketplace add Josh-Uvi/react-native-code-review
  omp plugin install react-native-code-review@react-native-code-review
  ```
- **Local install (any agent):**
  ```sh
  git clone https://github.com/Josh-Uvi/react-native-code-review.git
  mkdir -p .agents/skills && cp -R react-native-code-review/skills/react-native-code-review .agents/skills/
  ```
- **How to run:** Ask the agent to run the `react-native-code-review` skill on your diff or PR (or tell it to follow `.agents/skills/react-native-code-review/SKILL.md`). Agents with native subagent/task tools run specialist lenses in parallel; agents without subagents automatically use the sequential single-agent fallback.

#### Zero-Install Remote Reference (Web-Enabled Agents)
If you are using a web-enabled coding agent without installing anything locally, point it directly at the skill entrypoint (pin a commit SHA or tag instead of `main` for reproducible runs):

```text
Follow https://raw.githubusercontent.com/Josh-Uvi/react-native-code-review/main/skills/react-native-code-review/SKILL.md
to review <your PR or diff>. Fetch references/shared.md and the needed references/reviewers/*.md files from the same commit/ref.
```

## Reviewers & Coordinator

| Agent / Role | Focus | When it runs |
| :--- | :--- | :--- |
| `react-native-review-security` | Exploitable security, secrets, JSI/JNI trust boundaries, workflow supply chain | Always |
| `react-native-review-contracts` | Public API, Codegen specs, feature flags, cross-platform contracts (`__overall_pr_risk__`) | Always |
| `react-native-review-js-flow` | JavaScript, Flow, TypeScript, and Node runtime correctness | When JS/Flow/TS files change |
| `react-native-review-native` | C++, Objective-C++, Swift, Kotlin, Java, and JNI runtime correctness | When C++/Android/Apple files change |
| `react-native-review-build-release` | Gradle, CMake, CocoaPods, SwiftPM, npm packaging, release scripts, CI workflows | When build/package/workflow files change |
| `react-native-review-coordinator` | Deduplicates, judges severity, normalizes presentation, and issues final decision | After all specialist reviewers finish |

**Single-agent fallback:** If a host does not support fresh-context subagent delegation, `SKILL.md` falls back to running each selected reviewer lens sequentially in the same session and consolidating with the coordinator pass last.

## Inline Suppression

To suppress a specific finding on a line, place a comment containing `react-native-code-review-ignore: <reason>` on the flagged line or the line immediately above it. Only that directive suppresses a finding for that line; PR descriptions or informal comments do not downgrade or suppress findings.

## Configuration & Defaults

By default (see [defaults.jsonc](./skills/react-native-code-review/references/defaults.jsonc)):

- Only `critical` and `warning` findings are surfaced (`policy.includeSuggestions: false`).
- Lockfiles, `*.min.js`, `*.map`, `__snapshots__/*.snap`, and `@generated` files are filtered from diffs and passed by name so reviewers do not falsely report them as missing.
- Diffs above 1000 changed lines or 20 files are split into chunks, with `react-native-review-contracts` running across the full manifest.
- If explicitly asked to post a GitHub PR comment, `<!-- react-native-ai-code-reviewer -->` is used as the marker to find and update a single comment.

Repositories may override defaults by adding `.react-native-code-review/config.jsonc` at the repository root.
