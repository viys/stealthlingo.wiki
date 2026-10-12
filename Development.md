StealthLingo is written in Rust (minimum version 1.88). The full-screen interface uses [ratatui](https://ratatui.rs), HTTP uses blocking `reqwest`, storage is SQLite through `rusqlite`, and audio uses `rodio`.

## Build and check

```bash
cargo build
cargo run -- --help
cargo run -- lookup ephemeral
cargo test
cargo clippy --all-targets -- -D warnings
cargo fmt --check
```

All three checks (tests, clippy with no warnings, rustfmt) must pass before a commit. On Linux, building needs `libasound2-dev`.

Point `STEALTHLINGO_HOME` at a temporary directory while trying things out, so your real word list is untouched:

```powershell
$env:STEALTHLINGO_HOME = "$env:TEMP\sl-dev"; cargo run -- stats
```

## Code layout

| Path | Responsibility |
|---|---|
| `src/cli.rs` | clap command definitions |
| `src/commands/` | One file per subcommand; `mod.rs` has `Context`, `fetch_word` and `cached_or_fetch`, the entry points for lookups and caching |
| `src/dictionary/` | Wiktionary client and parsers; only the `Entry` model leaves this module |
| `src/storage/` | SQLite connection, versioned migrations, queries and JSON backups |
| `src/learning/` | Scheduling (pure SM-2 functions), the `Session` type and answer checking |
| `src/audio/` | Downloading, caching and playing recordings |
| `src/tui/` | The full-screen interface, one file per screen |
| `src/mcp/` | The MCP server: JSON-RPC framing, request loop and tools |
| `src/bin/stealthlingo-link.rs` | The `stealthlingo://` link handler (Windows, no window) |
| `migrations/` | Numbered SQL migrations |
| `tests/` | Integration tests and Wiktionary response fixtures |

## Design rules

- **One set of learning logic.** The full-screen interface and `--plain` both drive `learning::session::Session`. Change learning rules in `learning/`, not in an interface.
- **Commands and screens only see `Entry`.** Wiktionary JSON and wikitext are parsed only inside `dictionary`.
- **Every dictionary field may be missing.** Treat them as `Option` or empty collections; never panic on missing data.
- **Offline first.** Studying, reviewing, `words`, `search` and `stats` never go online. `lookup` falls back to the cache, and `add` and `audio` prefer it.
- **Definitions only from Wiktionary.** Personal notes are written by the user only; never store translations or AI-generated text as dictionary data.
- **Save answers immediately.** An unanswered question is never recorded as wrong, and a failed database write must not be reported as saved.
- **Stay small.** No async runtime, web framework, ORM or plugin system. Check that a new dependency is really needed.
- Text alignment and wrapping use display width (`unicode-width`), not bytes or characters. The interface must stay usable at 40×12, and Esc must work on every screen.

## Database migrations

- Add `migrations/00N_description.sql` and append it to `MIGRATIONS` in `src/storage/database.rs`.
- Never edit an existing migration; user databases upgrade in order by `user_version`.
- Keep existing progress. When touching `user_words`, also handle `archived_user_words` and the JSON backup import and export.

## Tests

- Tests must not use the real network. For network failures, point `Endpoints` at `127.0.0.1:9` (see `offline_context` in `tests/commands_tests.rs`). For dictionary data, parse the fixtures in `tests/fixtures/` and write them to the cache.
- Use `tempfile::tempdir()` with `Paths::at(...)` for data directories.
- Scheduling tests go in `tests/scheduling_tests.rs`, interface tests in `tests/tui_tests.rs`, MCP tests in `tests/mcp_tests.rs`.
- When fixing a bug, add a test that reproduces it first.

## Style

- Errors: `anyhow` with `.context(...)` in the application, `thiserror` types for dictionary errors. Messages should say what went wrong and what to do next.
- Comments, identifiers and user-facing text are in English. Comments explain constraints the code cannot show.

## Documentation

- **This wiki** is the full user and contributor documentation. Update the relevant pages when behaviour changes (commands, keys, settings, defaults, MCP, backups).
- **`README.md`** (and every file in `docs/i18n/`) stays short: what the tool is, how to install, a quick start, and a link here. Update those only when the install story or the one-paragraph pitch changes; keep all languages in sync in the same change.
- Product plans and design decisions live in `Plan.md` (in Chinese).

## Commits and releases

- Commit messages follow Conventional Commits in English: `feat(tui): ...`, `fix: ...`, `docs: ...`.
- Releases are built by [dist](https://github.com/axodotdev/cargo-dist). Bump `version` in `Cargo.toml`, commit, and push a matching tag:

```bash
git tag v0.2.0
git push origin v0.2.0
```

GitHub Actions builds every platform and publishes archives and installers as a GitHub Release. `dist plan` previews the build; after changing `dist-workspace.toml`, run `dist generate` instead of editing the generated workflow.
