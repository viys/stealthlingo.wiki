Everything StealthLingo knows is stored on your computer. `stealthlingo config` prints the exact paths.

## Data directory

| OS | Default location |
|---|---|
| Windows | `%APPDATA%\stealthlingo\data` |
| macOS | `~/Library/Application Support/stealthlingo` |
| Linux | `~/.local/share/stealthlingo` |

Set `STEALTHLINGO_HOME` to use another directory, for a portable setup or for experiments:

```powershell
$env:STEALTHLINGO_HOME = "$env:TEMP\sl-test"; stealthlingo stats
```

```bash
STEALTHLINGO_HOME=/tmp/sl-test stealthlingo stats
```

It contains:

| File | Contents |
|---|---|
| `stealthlingo.db` | SQLite database: dictionary cache, your word list and schedules, answer history |
| `config.json` | Settings; see [Configuration](Configuration) |
| `audio/` | Pronunciation recordings, downloaded the first time each is played |
| `link-errors.log` | Errors from the Windows link handler, if any |

The database upgrades itself through numbered migrations when a new version first opens it, keeping all progress. Older versions cannot open a database that a newer version has upgraded, so make a backup before trying a pre-release.

## From the full-screen app

On the settings screen (`c` on home), press **`e`** to export or **`i`** to import. Paths work the same as the CLI commands below. Relative paths are under the directory where you started StealthLingo (shown on the screen). See [Full-Screen Interface](Full-Screen-Interface#import--export-from-settings).

## JSON backup

```bash
stealthlingo export backup.json
stealthlingo import backup.json
```

A JSON backup holds everything: cached dictionary entries, your word list with schedules and notes, who added each word and why, the words you removed, and the full answer history.

Importing **merges** into the current database:

- Words missing locally are added.
- When a word has progress on both sides, the copy reviewed most recently wins.
- Answers already present are not duplicated, so importing the same file twice changes nothing.
- Backups from older versions still import.

This is also how to move to another computer: export on the old one, install StealthLingo on the new one, and import.

## CSV word lists

```bash
stealthlingo export words.csv      # word, note, status, due_at, definition
stealthlingo import words.csv
```

CSV import reads a `word` column (or the first column if there is none) and an optional `note` column. Each word that is not cached yet is looked up on Wiktionary, so importing needs a connection. Words Wiktionary does not have are reported and skipped.

A minimal file:

```csv
word,note
ephemeral,short-lived
ubiquitous,
serendipity,a happy accident
```

CSV export is for reading in a spreadsheet; use JSON for real backups.

## Offline behavior

- Studying, reviewing, `words`, `search` and `stats` never touch the network.
- `lookup` refreshes from Wiktionary, and shows the cached copy if it is unreachable.
- `add` and `audio` use the cache when possible and only go online for new words.
- In `mcp`, `get_study_status` and `list_words` never touch the network; `lookup_word` and `add_words` only go online for uncached words.
- Recordings are downloaded the first time they are played and reused after that.

## Starting over

- One word: `stealthlingo remove <word>`, then `stealthlingo add <word>`.
- Settings only: `stealthlingo config reset`.
- Everything: export a backup first if you might want it back, then delete the data directory.

## Syncing between computers

There is no built-in sync. Use export and import, or point `STEALTHLINGO_HOME` at a synced folder. In the second case, make sure StealthLingo is closed on one computer before you open it on another, since SQLite files do not merge.
