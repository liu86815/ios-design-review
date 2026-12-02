# Repository Guidelines

## Project Overview

This repository contains the `ios-design-review` skill: instructions and curated Apple Human Interface Guidelines (HIG) reference material for reviewing native iOS, iPadOS, and macOS interfaces built with SwiftUI, UIKit, or AppKit. It is a documentation and prompt resource, not an application codebase.

## Project Structure

- `SKILL.md` — the primary skill definition, review workflow, required references, hard metrics, and required output format.
- `references/hig/` — one Markdown file per HIG topic, for example `references/hig/buttons.md` and `references/hig/layout.md`.
- `LICENSE` — repository licensing information.

Do not reorganize HIG files casually; filenames are used directly as citation targets in review output.

## Editing Guidelines

- Write documentation in clear Simplified Chinese, keeping Apple product and platform terminology in English when appropriate.
- Use Markdown headings, tables, and lists consistently. Prefer one heading per logical topic and concise, actionable sentences.
- Keep lines and tables readable in plain Markdown; avoid deeply nested structures.
- Preserve factual accuracy. Do not invent HIG values or rules; quote or summarize only content supported by the relevant file.
- Citation format is `filename.md › Section`, for example `buttons.md › Style`.

## Reviewing Changes

There are no build, lint, or test commands for this repository. Before proposing changes:

1. Validate every changed Markdown file by rendering or reading it in a Markdown-aware viewer.
2. Check internal paths, filenames, and tables for accuracy.
3. Ensure the review workflow in `SKILL.md` remains executable step by step.
4. Confirm additions to `references/hig/` use lowercase, hyphenated filenames.

## Contribution Workflow

- The directory is not currently initialized as a Git repository; if you create one, keep commits small and topic-focused.
- Commit messages should describe the documentation change, for example `更新按钮审查参考` or `添加 iPadOS 审查流程`.
- Pull requests should include a summary of what changed, why it improves review accuracy or usability, affected paths, and screenshots only when documenting rendered output.
- Separate workflow changes in `SKILL.md` from reference content additions so each can be reviewed independently.

## Agent-Specific Notes

When using this skill, read only the required HIG files plus topic-specific references, usually 6–10 files in total. Do not load the entire HIG directory unless explicitly asked to inventory or reorganize it.
