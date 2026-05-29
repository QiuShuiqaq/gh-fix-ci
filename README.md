# gh-fix-ci

A standalone Codex skill repository for **gh fix ci**.

## What This Skill Does

Use when a user asks to debug or fix failing GitHub PR checks that run in GitHub Actions; use `gh` to inspect checks and logs, summarize failure context, draft a fix plan, and implement only after explicit approval. Treat external providers (for example Buildkite) as out of scope and report only the details URL.

## Repository Contents

- `SKILL.md`
- `agents/`
- `scripts/`
- `assets/`

## Install

Copy this repository into your local Codex skills directory and keep the folder name as:

```text
gh-fix-ci
```

Typical Windows install path:

```text
C:\Users\<you>\.codex\skills\gh-fix-ci
```

## Use In Codex

Ask Codex for a task that matches this skill's description, or invoke it explicitly if your environment supports explicit skill invocation.

## Notes

This repository was exported from a local Codex skill directory so it can be versioned, shared, and pushed independently.
