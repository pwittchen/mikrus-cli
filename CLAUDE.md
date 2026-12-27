# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

mikrus-cli is a CLI tool for managing [mikrus.us](https://mikr.us/) VPS services, written in Rust. The API documentation is at https://api.mikr.us/. The project uses Rust edition 2024.

## Build Commands

```bash
cargo build --verbose        # Build the project
cargo test --verbose         # Run all tests
cargo test <test_name>       # Run a single test by name
cargo run                    # Run the CLI
```

## CI

GitHub Actions runs `cargo build --verbose` and `cargo test --verbose` on pushes and PRs to `master` (ubuntu-latest). Markdown file changes are excluded from CI triggers.

## Architecture

- `src/main.rs` — CLI entry point using `clap` (derive API). Defines the `Cli` struct and `Command` enum with 15 subcommands: `info`, `servers`, `restart`, `logs`, `amfetamina`, `db`, `exec`, `stats`, `ports`, `cloud`, `domain`, `config`, `ctx`, `ssh`, `status`. Before clap parsing, `main` loads `~/.mikrus` and calls `config::extract_profile_arg` to consume an optional leading profile name (e.g. `mikrus marek245 info`). The `ctx`, `ssh` and `status` subcommands bypass API credential resolution; `ctx` prints the servers and switches the default one (`ctx switch` without a name opens a `dialoguer::Select` menu, so it needs a terminal), `ssh` shells out to the optional `ssh` field on the active profile and `status` calls the public `status.mikr.us` endpoint.
- `src/api.rs` — `MikrusClient` struct wrapping `reqwest::Client`. All API calls are POST requests to `https://api.mikr.us` with `srv` and `key` form params.
- `src/config.rs` — `Config`/`Profile` structs loaded from `~/.mikrus` (TOML, `[servers.<name>]` sections), then merged with a project-local `./.mikrus` whose profiles override same-named global ones. `load_all` returns a `LoadedConfig` that keeps the global and local configs apart (needed by `ctx`) alongside the merged one; `effective_default` resolves the default profile (explicit `default = true`, local file winning over global, else the first profile) and `write_default_flag` moves the `default = true` marker inside a config file via `toml_edit`, preserving comments and formatting. `LoadedConfig::switch_default` is the shared implementation behind `mikrus ctx switch` and the `ctx_switch` MCP tool: it picks the defining file, writes the marker there, clears a competing local one, and reports what it did as a `SwitchOutcome`. Also provides `extract_profile_arg` for argv preprocessing plus `config_path`/`local_config_path` for display.
- `src/status.rs` — `StatusClient` struct that fetches the current state of all servers and services from the public status API (`https://status.mikr.us/api/list`, documented at https://status.mikr.us/api) and adds a text `label` to each numeric status code. No auth.
- `src/mcp/mikrus-mcp.rs` — the `mikrus-mcp` binary, an `rmcp` stdio MCP server exposing the same operations as tools. Holds the config in an `Arc<Mutex<Arc<LoadedConfig>>>`; the `ctx` and `ctx_switch` tools re-read it from disk, so config edits are picked up without restarting the server.

## Dependencies

- `clap` (derive + env) — CLI argument parsing
- `reqwest` (json) — HTTP client
- `tokio` (macros, rt-multi-thread) — async runtime
- `serde` / `serde_json` — serialization
- `toml` / `toml_edit` — config parsing; `toml_edit` rewrites `~/.mikrus` in place (`ctx switch`) without losing comments
- `dialoguer` (no default features) — arrow-key menu for `mikrus ctx switch`
- `anyhow` — error handling

## Configuration

Authentication resolution order (highest first):
1. `--srv`/`--key` CLI flags or `MIKRUS_SRV`/`MIKRUS_KEY` env vars
2. Named profile from `~/.mikrus` passed as first positional arg (`mikrus <profile> <command>`)
3. Default profile — the entry marked `default = true`, or the first one when none is marked (this also covers the single-profile case). `mikrus ctx` shows it, `mikrus ctx switch [<name>]` changes it (the `ctx` / `ctx_switch` MCP tools do the same). The MCP server honors only an explicit `default = true` and never falls back to the first profile.

Profiles are loaded from `~/.mikrus` and then merged with `./.mikrus` from the current working directory (if present); a locally defined profile replaces the global entry of the same name.

Config file `~/.mikrus` (TOML):
```toml
[servers.marek245]
srv = "srv12345"
key = "your-api-key"
default = true   # optional; at most one profile per file should set it
```

## Git Commits

Do not add `Co-Authored-By` lines to commit messages.
