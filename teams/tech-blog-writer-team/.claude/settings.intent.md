# Claude Settings Intent

This file documents the portable intent of the Codex runtime config. It is not a canonical runtime file.

Canonical source:

- `../.codex/config.toml`
- `../agents/**/*.toml`

Runtime intent:

- multi-agent execution is enabled
- Workflow Coordinator owns route selection and specialist dispatch
- specialists are separate role prompts with non-overlapping artifact ownership
- Codex `config_file` paths resolve from `.codex/` to `../agents/...`
- hooks are not required for correctness

Claude-compatible exports should preserve:

- route-control behavior
- shared scorecard schema
- `review_only` default dual-review behavior
- Publication Packager ownership of Gamma prompt/import text, deck content, and `.pptx` output intent
- `.pptx` fallback behavior

Lossy areas:

- Codex TOML model, sandbox, and registry metadata
- project-local multi-agent registry mechanics
- installed Codex `slides` skill invocation
