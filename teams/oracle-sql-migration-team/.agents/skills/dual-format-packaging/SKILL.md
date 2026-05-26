---
name: Dual Format Packaging
description: Package Codex-native artifacts with Claude-compatible mapping sidecars
---

# Dual Format Packaging

## Users

- runtime-package-integrator
- migration-coordinator
- process-reviewer

## Core Knowledge

Codex-native output is canonical. Claude-compatible output is represented through mapping documents and compatibility notes unless a later task explicitly requests conversion files.

## Workflow

1. Keep `AGENTS.md`, `.codex/config.toml`, `agents/`, `.codex/rules/`, `.codex/skills/`, and `.agents/skills/` canonical.
2. Maintain `.codex/docs/format-mapping.md`.
3. Maintain `.codex/docs/format-mapping.manifest.yaml`.
4. Mark lossy conversions and manual steps.

## Example

Agent TOML files map to Claude prompt artifacts only through manual adaptation because Codex registry keys do not translate directly.
