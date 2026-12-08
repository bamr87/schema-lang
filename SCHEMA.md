---
schema: "0.1"
coverage: listed
---

# SCHEMA — schema-lang

> Repository root of the SCHEMA blueprint compiler: the Rust crate, its governance documents and the fleet wiring.

## Structure

| entry | kind | purpose | rules |
|---|---|---|---|
| `_data/` | dir | Fleet data the hub reads (`ai.yml`: this repo's AI lane settings) | terminal |
| `docs/` | dir | Constitution, amendments and ADRs; indexed in `docs/README.md` | required, terminal |
| `features/` | dir | The feature catalog (`features.yml`, ids `SLANG-NNN`) | required, terminal |
| `src/` | dir | The compiler: `main.rs` (CLI) and `lexer.rs` (tokens, spans, lex errors) | required, terminal |
| `tests/` | dir | Integration tests that run the built binary (`cli.rs`) | required, terminal |
| `tools/` | dir | Repo maintenance scripts (`unwrap-prose.py` for the one-line-per-paragraph Markdown gate) | terminal |
| `target/` | dir | Cargo build output (git-ignored) | generated |
| `AGENTS.md` | file | Canonical agent instructions | required |
| `CHANGELOG.md` | file | Release history, written by release-please | required, generated |
| `CLAUDE.md` | file | Pointer to `AGENTS.md` | required |
| `CODE_OF_CONDUCT.md` | file | Standards of behaviour | required |
| `CONTRIBUTING.md` | file | Branches, commits, local gates and pull requests | required |
| `Cargo.lock` | file | Cargo dependency lockfile (see issue #16) | |
| `Cargo.toml` | file | Crate manifest | required |
| `LICENSE` | file | MIT license | required |
| `PRD.md` | file | Requirements (`FRn`/`NFRn`) and the phased roadmap | required |
| `README.md` | file | What the project is, usage and quick start | required |
| `SECURITY.md` | file | How to report a vulnerability | required |
| `fleet.manifest.yml` | file | This repo's AI lanes in the `fleet/v1` vocabulary | required |
| `release-please-config.json` | file | release-please configuration | required |

## Placement

- New compiler stages (parser, checker, emitter) go in `src/` as one module each; their integration tests go in `tests/`.
- New decisions go in `docs/adr/`, new requirements in `PRD.md`, and new capabilities in `features/features.yml`.
