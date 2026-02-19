# cli-factory

Agentic-native skill for designing and implementing host-optimized CLIs from API/SDK sources.

## What this repo contains

- `SKILL.md`: The skill contract and workflow for generating CLIs.
- `agents/openai.yaml`: Metadata for agent-facing display and default prompt.

## What the skill does

The `agentic-cli-generator` skill guides generation of CLIs that are:

- Optimized per host OS and architecture
- Built for both human mode and agent mode
- Structured for deterministic automation (stable output contracts and exit codes)
- Designed with phased delivery (Linux first, then macOS/Windows/Android/iOS/Unix)

## Usage

In a Codex-compatible environment, invoke the skill by name in your prompt, for example:

```text
using the agentic-cli-generator skill, create a debian 13 optimized cli for ...
```

The skill instructions in `SKILL.md` define architecture, mode contracts, build priorities, and implementation rules.

## Recommended repository structure

Use this repo for skills/generator logic. Publish generated CLIs in separate repos (one repo per CLI) to keep:

- Independent versioning and release cadence
- Cleaner CI/CD per target CLI
- Lower risk of leaking host-specific build artifacts

## Security and publishing hygiene

Before pushing generated projects:

- Exclude build outputs (`target/`, `dist/`, `build/`)
- Exclude local/env secrets (`.env*`, `*.pem`, `*.key`)
- Verify no tokens/keys/private material are committed
- Prefer `config.example.*` files with placeholders only

## References

- https://www.speakeasy.com/blog/engineering-agent-friendly-cli
- https://clig.dev/
