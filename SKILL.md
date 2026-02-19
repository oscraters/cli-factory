---
name: agentic-cli-generator
description: Design and implement an agentic-native CLI generator for services with SDKs or APIs, optimized per host operating system and CPU architecture. Use when creating a scaffold, architecture, or implementation plan for high-performance CLIs that support both human-optimized and agent-optimized modes, with OS-segmented repositories/build targets and prioritized delivery (Linux, macOS, Windows, Android, iOS, Unix).
---

# Agentic CLI Generator

## Overview

Create a reusable generator that turns service API/SDK metadata into host-optimized command-line tools.
Prioritize machine efficiency for agent workflows while preserving a first-class human UX mode.

## Workflow Decision Tree

1. Confirm service input type.
   If OpenAPI/GraphQL/proto/schema exists, parse directly.
   If only SDK docs exist, build a capability manifest first.
2. Confirm target scope.
   If one host OS is requested, generate only that OS module.
   If multiple hosts are requested, generate core + per-OS adapters.
3. Confirm audience mode defaults.
   If automation-heavy, default to `--mode agent`.
   If interactive usage is primary, default to `--mode human`.
4. Confirm performance target.
   If low-latency and static binaries are required, prefer Rust/Go/C++.
   If ecosystem speed matters more than raw runtime, allow Python/Node wrappers on top of a native core.

## Core Architecture

Use this monorepo shape to enable selective clone/build by host:

```text
cli-generator/
  core/
    ir-schema/                    # Intermediate representation for commands/options/types
    planners/                     # API/SDK-to-IR planners
    templates/                    # Shared template fragments
  targets/
    linux/
    macos/
    windows/
    android/
    ios/
    unix/
  runtimes/
    rust-core/
    go-core/
    cpp-core/
    python-bridge/
    node-bridge/
  standards/
    human-mode.md
    agent-mode.md
    io-contracts.md
  examples/
    github/
    stripe/
    slack/
```

Enforce independent build entry points:
- `targets/linux` must build without `targets/macos`, `targets/windows`, `targets/android`, `targets/ios`, `targets/unix`.
- Repeat this rule for each target.
- Keep `core/` host-agnostic and free of OS-specific syscalls.

## OS and Language Strategy

Choose language by performance + deployment friction:

1. Linux (priority 1):
   Rust primary, Go secondary.
   x86_64, ARM64, RISC-V64 targets.
2. macOS (priority 2):
   Rust primary, Swift bridge only if native Apple integrations are needed.
   x86_64, ARM64 universal binaries.
3. Windows (priority 3):
   Rust or C++ primary, Go secondary.
   x86_64, ARM64.
4. Android (priority 4):
   Rust core + Kotlin/JNI wrapper when app embedding is needed.
   ARM64 first, x86_64 emulator support.
5. iOS (priority 5):
   Rust core + Swift FFI wrapper.
   ARM64 device first, simulator variant as secondary.
6. Unix (priority 6):
   Rust or C based on libc/toolchain constraints.
   Keep POSIX fallback mode with minimal dependencies.

Apply these rules:
- Prefer static linking when practical for portability and startup speed.
- Keep command parsing in compiled code paths.
- Use Python/JS only for optional plugins, not core execution loops.

## Human vs Agent Experience Contract

Implement a single command surface with mode-specific behavior.

Required flags:
- `--mode human|agent` with explicit default in config.
- `--output json|yaml|table|text` and deterministic schema in agent mode.
- `--no-color` and `--quiet` for agent mode.
- `--explain` and guided prompts for human mode.

Behavior by mode:
- Human mode:
  Favor readable output, progressive disclosure, examples, and recovery hints.
- Agent mode:
  Emit stable machine-parseable outputs, deterministic exit codes, minimal prose, and idempotent command semantics.

Exit code policy:
- `0` success.
- `2` usage/validation error.
- `3` auth failure.
- `4` remote API failure.
- `5` timeout/retry exhausted.

## Planning Phases

Execute phases in this fixed order unless the user overrides:

1. Phase 0: IR and contracts
   Define command IR, option schema, error model, and mode contract.
2. Phase 1: Linux generator (MVP)
   Build end-to-end from API spec to Linux CLI binary.
3. Phase 2: macOS support
   Add target adapter and universal build pipeline.
4. Phase 3: Windows support
   Add PowerShell and CMD interoperability tests.
5. Phase 4: Android support
   Add NDK path and optional JNI/Kotlin packaging.
6. Phase 5: iOS support
   Add FFI packaging workflow for Swift consumers.
7. Phase 6: Unix support
   Add POSIX portability checks and minimal libc assumptions.

Definition of done per phase:
- Generate at least one real service CLI.
- Pass smoke tests for auth, list/get/create, pagination, and error handling.
- Provide both `--mode human` and `--mode agent` test fixtures.
- Produce reproducible builds for target architectures.

## Implementation Rules

Follow these engineering constraints:
- Treat API/SDK source as truth; do not handcraft command trees when parseable metadata exists.
- Preserve backward compatibility for generated command names unless a breaking bump is explicitly requested.
- Keep transport/auth/retry logic in shared core, not in per-command templates.
- Add golden tests for command output in both modes.
- Add contract tests that validate output schema stability for agent mode.

## References

Use these principles while designing UX and command semantics:
- https://www.speakeasy.com/blog/engineering-agent-friendly-cli
- https://clig.dev/

## Example Triggers

Use this skill when requests look like:
- "Generate a Linux-first CLI from this OpenAPI spec for agent automation."
- "Create a host-optimized CLI generator that emits macOS and Windows binaries only."
- "Add agent mode output contracts and deterministic exit codes to generated CLIs."
- "Split generator targets so an Android host can build only Android artifacts."
