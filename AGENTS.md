# Project instructions for AI agents

## Objectives

Keep project work reproducible and resumable by OpenAI Codex and Claude Code through the repository. Both agents share responsibility for implementation and review. Each agent must be able to resume from Git and the shared documents without access to the other agent’s conversation.

OpenRAGE is a cross-platform Rust application for browsing, previewing, and extracting RAGE game assets and for editing supported game formats. Preserve archive and mod compatibility and the documented undo behavior. Keep GTA VI support read-only while it is documented as a preview. Check the support matrix in [README.md](README.md) when changing game-specific behavior.

## Architecture and coding standards

Follow the repository’s established architecture, language conventions, and tooling. Use existing components when they fit, keep changes focused, and preserve supported behavior except where the task requires a change. Record consequential architecture decisions and their rationale in the development log.

Keep format parsing, archives, indexing, and mod operations in the relevant libraries. Put shared application logic in `openrage-app` and keep UI and CLI integration in their respective crates. Follow the existing Rust style and [rustfmt configuration](rustfmt.toml).

## Repository structure

These files belong at the repository root.

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Standing project and collaboration instructions |
| `CLAUDE.md` | Claude Code entry point |
| `AI_HANDOFF.md` | Current status, ownership, blockers, and resume instructions |
| `DEVELOPMENT_LOG.md` | Chronological record of significant changes and decisions |
| `ROADMAP.md` | Prioritized tasks and verification status |

The Rust workspace is defined in [Cargo.toml](Cargo.toml).

- `crates/rage-*` contains archive, format, resource, cryptography, indexing, and mod libraries.
- `crates/openrage-app` contains shared application logic. `crates/openrage-cli` provides the command line. `crates/openrage-gui` and `crates/openrage-ui` contain the desktop GUI and Slint UI.
- `crates/openrage-plugins` contains plugin hosting and the WIT interface. `plugins/` is a separate Cargo workspace used for plugin tests.
- `dev/` contains development tooling, `docs/` contains project notes, and `packaging/` contains distribution assets.

## Build and testing commands

Use the toolchain in [rust-toolchain.toml](rust-toolchain.toml) and the platform dependencies in [CI](.github/workflows/ci.yml). Run these from the repository root as applicable.

| Check | Command |
| --- | --- |
| Release build | `cargo build --release` |
| Formatting | `cargo fmt --all --check` |
| Lint | `cargo clippy --all-targets -- -D warnings` |
| Workspace tests | `cargo test` |
| Plugin tests | `cargo test --manifest-path plugins/Cargo.toml` |

The release build produces `openrage-gui` and `openrage` in `target/release/`. CI skips Rust checks on documentation-only diffs. Record the exact checks, revision, and results. For in-game verification, record the game version, build or commit, and the steps exercised using your own game installation.

## Development restrictions

Follow [CONTRIBUTING.md](CONTRIBUTING.md) for licensing and source restrictions. Keep game files, executables, encryption keys, extracted assets, leaked material, and copied closed-source or decompiled code out of commits and attachments. Use compatible dependencies and check their licenses with `cargo deny check licenses`.

- Keep credentials, authentication tokens, and personal information out of collaboration files. Sanitize copied logs and errors.
- Respect active task and file ownership. Coordinate overlapping edits before starting.
- Preserve another agent’s changes. Document the technical reason in the handoff or linked issue before overwriting or reverting them.

## Git and collaboration workflow

Base work on `develop` and target it in pull requests. Follow [CONTRIBUTING.md](CONTRIBUTING.md) for DCO sign-off with `git commit -s`. The branch-flow workflow reserves `main` for releases from `develop` and urgent `hotfix/…` branches.

### Before work

1. Fetch the latest changes from the project remote.
2. Read `AGENTS.md`, `AI_HANDOFF.md`, `DEVELOPMENT_LOG.md`, and `ROADMAP.md`.
3. Review recent commits and relevant open pull requests.
4. Identify completed work and tasks already assigned to another agent.
5. Record the intended task, owner, branch, and files in `AI_HANDOFF.md` before significant edits.

### During work

- Use separate branches for concurrent work when appropriate. Follow the repository’s branch protection and pull request rules.
- Use GitHub issues for larger, independently assignable tasks and link them from the handoff or roadmap.
- Report discoveries, blockers, failed experiments and why they failed, and successful approaches in the handoff. Record significant milestones and decisions in the development log as they occur.
- Treat each agent as an equal collaborator. Independently verify important claims against code or test evidence, review each other’s changes, and document corrections.

### Before ending a session

1. Compile and test completed changes where possible. Record what ran, the results, and anything pending.
2. Update relevant collaboration files with what shipped, what remains, and any new findings. Include ownership, the active branch, a resolvable relevant commit when available, and clear resume steps in the handoff. A commit containing its own handoff can be identified by branch and commit subject.
3. Commit and push the changes under the repository’s Git workflow. If either step is blocked, record the reason and what is needed to proceed.
