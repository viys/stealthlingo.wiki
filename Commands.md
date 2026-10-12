Run `stealthlingo --help` or `stealthlingo <command> --help` for the built-in help. The global flag `--plain` uses line-by-line prompts instead of the full-screen interface.

| Command | What it does |
|---|---|
| `stealthlingo` | Open the full-screen app. With `--plain`: review due words, or study new ones if nothing is due |
| `lookup <WORD> [--all]` | Query Wiktionary (refreshes the cache; falls back to the cached copy when offline) |
| `add <WORD> [--note TEXT]` | Save a word. Saving twice is harmless; `--note` updates the note |
| `remove <WORD>` | Remove a word from your list (cached dictionary data and history are kept) |
| `words [--status S] [--pos P] [--due]` | List saved words, optionally filtered |
| `search <QUERY> [--status S] [--pos P] [--due]` | Search saved words and notes |
| `study [--mode M] [--mistakes] [--minutes N] [--count N]` | Study session |
| `review [--count N] [--minutes N]` | Flashcard review of due words only |
| `stats` | Progress, daily goal, last 7 days and accuracy |
| `audio <WORD> [--accent uk\|us]` | Play the pronunciation |
| `config` | Show settings and data locations |
| `config set <KEY> <VALUE>` | Change a setting |
| `config reset [KEY] [--yes]` | Restore one setting, or all of them, to the default |
| `links [status\|install\|uninstall]` | Clickable lookups in Windows terminals |
| `export <PATH>` / `import <PATH>` | `.json` full backup, or `.csv` word list |
| `mcp` | MCP server for AI agents on stdin/stdout |

## lookup

```bash
stealthlingo lookup ephemeral
stealthlingo lookup run --all      # or -a
```

Pronunciations come first on one line, UK then US (`Pronunciation: UK /njuː/ · US /nu/`), with the accent of the recording that `audio` plays. By default it then lists the first three definitions of up to three parts of speech. `--all` shows every definition with examples, synonyms, antonyms, the source URL and the license. Text wraps to the terminal width.

`lookup` always tries Wiktionary first and saves the result in the cache. If Wiktionary cannot be reached, it shows the cached copy with a note. On Windows the pronunciations and the add/remove line can be Ctrl+clicked; see [Clickable Lookups](Clickable-Lookups).

## add and remove

```bash
stealthlingo add ephemeral
stealthlingo add ephemeral --note "short-lived"   # adds or updates the note
stealthlingo remove ephemeral
```

`add` uses the cached entry when there is one and only goes online for new words. When the typed form and the dictionary headword differ (`Ran` and `run`), the typed form is remembered, so `remove Ran` finds the same word.

`remove` deletes the word's schedule, so adding it again starts over. The cached entry and answer history are kept. Removing by link on Windows keeps the progress instead; see [Clickable Lookups](Clickable-Lookups). Removed words are never added back by an AI agent.

## words and search

```bash
stealthlingo words
stealthlingo words --status learning --pos adj
stealthlingo words --due
stealthlingo search "short"                 # matches words and your notes
```

| Filter | Meaning |
|---|---|
| `--status` | One of `new`, `learning`, `review`, `mastered` |
| `--pos` | Start of a part of speech, ignoring case: `adj`, `n`, `verb` |
| `--due` | Only words whose review time has come (never-studied words are not "due") |

Filters combine. The output has the columns `WORD`, `STATUS`, `DUE`, `BY` (`you` or `agent`) and `NOTE / DEFINITION`.

## study and review

```bash
stealthlingo study                              # flashcards, default length
stealthlingo study --mode spelling --count 10
stealthlingo study --mode listening --minutes 3
stealthlingo study --mode mixed --mistakes
stealthlingo review --count 20
```

| Flag | Meaning |
|---|---|
| `--mode` | `memory` (default), `spelling`, `letters`, `listening` or `mixed`; see [Study Modes](Study-Modes) |
| `--mistakes` | Words answered wrong in the last 30 days, or forgotten after being learned |
| `--minutes N`, `-m` | Stop after N minutes |
| `--count N`, `-c` | Stop after N answers |

`study` uses due reviews first, then up to `daily_new_limit` new words. `review` uses due words only, as flashcards.

Without `--minutes` or `--count`, a session lasts `default_minutes` (5 by default). Sessions started from the home screen or by `stealthlingo --plain` instead run until the [Daily Goal](Daily-Goal) is reached.

## stats

Saved words by status, due now, today's answers and accuracy, new words started today, daily goal progress, the last 7 days (a ✓ marks days that reached the goal), all-time answers and the next review.

## audio

```bash
stealthlingo audio ephemeral
stealthlingo audio ephemeral --accent us
```

The recording is downloaded the first time and reused after that. Without `--accent` the `accent` setting decides; words recorded in only one accent play that one.

## config

```bash
stealthlingo config                         # every value with default and range, plus data paths
stealthlingo config set daily_goal 20
stealthlingo config reset daily_goal
stealthlingo config reset                   # asks for confirmation
stealthlingo config reset --yes             # no confirmation, for scripts
```

See [Configuration](Configuration) for every key.

## export and import

```bash
stealthlingo export backup.json
stealthlingo import backup.json
stealthlingo export words.csv
stealthlingo import words.csv
```

The same actions are available in the full-screen app: Settings (`c`) → `e` / `i`. See [Data and Backups](Data-and-Backups).

## mcp

```bash
stealthlingo mcp
```

Started by an MCP client, not by hand. See [AI Agents (MCP)](AI-Agents-MCP).

## Exit codes and output

Errors go to standard error and end with a non-zero exit code. Pressing Ctrl+C outside a session exits with code 130.
