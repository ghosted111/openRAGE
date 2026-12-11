# AI handoff

## Current session

- Date (UTC) and latest contributor: 2026-12-11, OpenAI Codex.
- Branch: `docs/ai-collaboration` in `ghosted111/openRAGE`.
- Relevant commits: reviewed `origin/develop` at `15d75c3`; find this handoff in the branch commit titled `docs: establish shared AI collaboration memory`.
- Status: the five collaboration files are integrated and checked. No runtime code changed.

## Completed functionality and current assignments

- The five root files define the shared protocol, Claude Code entry point, session handoff, development history, and development priorities.
- The reviewed README reports GTA V archive browsing and mod-folder editing with undo, GTA VI read-only RPF9 previews, RDR2 archive browsing and LML replacement support, and GTA IV archive browsing and format previews. These are the project's documented capabilities; this session did not reproduce them.
- Codex completed documentation integration. No edits or implementation tasks are active in this handoff. This session touched `AGENTS.md`, `CLAUDE.md`, `AI_HANDOFF.md`, `DEVELOPMENT_LOG.md`, and `ROADMAP.md`.
- GitHub returned no open pull requests in the fork during review. Upstream work included [scene shading](https://github.com/Two-Play/openRAGE/pull/256), [RDR2 file names](https://github.com/Two-Play/openRAGE/pull/254), and [RDR2 particle dictionaries](https://github.com/Two-Play/openRAGE/pull/249). Check their current status before taking related work.

## Known bugs, blockers, and approaches

- Existing upstream limitations include read-only GTA VI support and RDR2 LML replacement that the README says has yet to be verified in-game. No new product bugs were investigated.
- Direct Git access from the restricted shell failed to connect to the proxy. Authorized Git access succeeded in cloning the fork and confirming its default branch. The GitHub connector was used to review pull requests.
- `cargo test` could not start because Cargo was unavailable on PATH. GitHub CI is configured to skip Rust checks on documentation-only diffs.

## Verification and open questions

- Markdown checks covered the five files, relative links, and whitespace, with `git diff --cached --check` on the staged changes.
- Compilation, Rust tests, and in-game testing have no results from this session. Game-specific claims and current compatibility still require independent verification for product changes.

## Resume here

1. Fetch the fork, review `docs/ai-collaboration` against `develop`, and read `AGENTS.md` before claiming a task. If the docs are merged, use the copies in `develop`.
2. Claude Code or Codex can reconcile the proposed roadmap with current issues and upstream work. Record an assignment before starting implementation.
3. If RDR2 LML verification is selected, confirm access to an appropriate game installation and record the build, steps, observed behavior, and undo result.
