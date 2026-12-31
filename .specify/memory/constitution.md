# 📜 WireGuard Connect Constitution

## 🧱 Core Principles

### 🛡️ I. Safety First

Handle private keys, pre-shared keys and rendered WireGuard configuration as secrets from input to cleanup. Validate untrusted values with strict allowlists, avoid shell interpolation, restrict temporary-file permissions to `0600` on POSIX or an Administrator-only ACL on Windows, and overwrite and unlink configuration files during teardown. Mask a private key with `core.setSecret()` immediately after reading it and never log it or the rendered configuration. Wrap independent teardown operations so a failure to revert DNS cannot prevent tunnel teardown or configuration cleanup. Report failures explicitly; do not silently default or return success when setup or cleanup has failed.

### 🧩 II. Testable Seams

Keep input validation and configuration rendering in `src/config.ts`, and keep operating-system-specific commands behind narrow boundaries under `src/platforms/`. Add unit tests for every new platform command or validation rule by mocking `@actions/exec` and filesystem operations as appropriate. Pass dynamic command arguments as arrays to `@actions/exec` and never interpolate inputs into shell strings. Use strict TypeScript and avoid `any`.

### ✅ III. Evidence Over Assertion (NON-NEGOTIABLE)

Treat every operating system, architecture, DNS mechanism and runner image as unsupported until its behaviour has been tested. Add focused tests for new functionality, invalid inputs, command construction and partial failures. Privileged networking behaviour requires integration tests on the platform where support is claimed. Included executable packages MUST reach 100% statement coverage unless an explicit exclusion and rationale are recorded. Do not claim real-runner or external connectivity from mocked unit tests; clearly distinguish planned, implemented and verified behaviour in code, CI and documentation.

### 📐 IV. Deterministic and Reversible Design

Release builds keep release-tag `dist/` bundles synchronised with the TypeScript source, and source changes require rebundling for testing and releases. Tunnel setup and teardown MUST be repeatable and resilient: teardown restores DNS, removes configuration files and releases resources even after partial failures, and repeated operations are idempotent where the platform permits. Prefer direct, typed implementations and narrow platform abstractions; surface errors instead of converting them into apparent success.

### ⚙️ V. Technology and Platform Constraints

Use strict TypeScript on the Node.js 24 GitHub Actions runtime and pnpm 12.21.0 for repository development and dependency management. Do not use npm or yarn. Install lifecycle scripts are disabled; do not override that protection and run project tooling explicitly. Keep OS-specific commands under `src/platforms/`; use POSIX shell with `#!/bin/sh` for project-owned scripts. Keep secrets out of logs, fixtures and documentation.

### ♻️ VI. DRY (Don't Repeat Yourself)

Input validation, configuration rendering, platform command construction, secret handling and cleanup logic MUST each have one canonical home and be reused across platforms and callers. Shared checks, skills and tooling belong to capability modules or `sdd-template` rather than copied into this repository. Document Windows and POSIX behaviour through the shared platform abstractions instead of duplicating command-building code.

### 🧭 VII. KISS (Keep It Simple and Straightforward)

Prefer direct, typed implementations and narrow platform abstractions. Avoid unnecessary dependencies, configuration, macros or speculative generality, and surface failures instead of silently converting them into apparent success. The required secret handling, platform verification and evidence obligations still apply.

### 🌱 VIII. YAGNI (You Aren't Gonna Need It)

Implement only features and platform claims required by reviewed specifications and verified tests. Do not add speculative operating systems, architectures, DNS mechanisms, options or compatibility layers. Future capabilities belong in `specs/` or tickets until a real requirement and test evidence exist.

### 📚 IX. Source, Bundles and Documentation Consistency

GitHub Actions executes release-tag files from `dist/`; source changes require rebundling for testing and releases. Documentation MUST reflect the current implementation, distinguish verified and unverified behaviour, and identify platform limitations. Use the `.yaml` extension for project-authored YAML files, British English prose and relevant emojis in Markdown headings at levels 1–3.

## ⚖️ Governance and Amendment Rules

This constitution governs how work is done in this repository; the specifications and `BRD.md` govern required behaviour. `AGENTS.md`, `CONTRIBUTING.md` and `DEVELOPMENT.md` provide day-to-day guidance and MUST remain consistent with this document. Generic Spec Kit, ticket, pull-request, style and quality-check procedures live in those documents and the `sdd-template` conventions rather than being duplicated here.

Merge authority rests with the maintainer. Agents and automation MUST open a pull request and stop there: passing checks make a pull request ready for review, not complete. Agents MUST NOT merge, squash, rebase or otherwise land a pull request, and MUST NOT push to the default branch unless the maintainer explicitly authorises it.

Amendments MUST be proposed by pull request against `.specify/memory/constitution.md`, reviewed and ratified by the maintainer. Version numbers follow semantic versioning: MAJOR for a removed or redefined principle, MINOR for a new principle or materially expanded obligations, and PATCH for clarifications that change no obligation. Every pull request MUST state compliance with these principles and justify any deviation; unresolved violations block merge.

**Version**: 2.0.0 | **Ratified**: 2026-11-23 | **Last Amended**: 2026-12-31
