In a terminal, `stealthlingo`, `stealthlingo study` and `stealthlingo review` open the full-screen interface. Use `--plain` for line-by-line prompts instead. Set `NO_COLOR` to turn colors off.

## Keys that work everywhere

| Key | Action |
|---|---|
| `Esc` | Boss key: hide everything and show the shell you started from. Press Esc again to come back. The session clock pauses while hidden. |
| `Ctrl+C` | Quits the app, **except** while you are typing: then it ends a study session, or cancels a lookup / filter / note / settings value / import-export path |
| `↑` `↓` / `k` `j` | Move; lists and long pages scroll with the same keys |
| `q` | Go back to the previous screen. **Never** quits the app (only Ctrl+C does) |
| `Enter` / `l` | Confirm the highlighted item (while typing a word, note or filter, `l` is a letter) |

![Esc hides the app and shows the shell; Esc again brings it back](https://raw.githubusercontent.com/viys/stealthlingo/master/docs/images/boss-key.webp)

## Home screen

The top box shows today's goal progress, words due now, new words available today, today's answers and the next review time. The menu keys are listed in [Getting Started](Getting-Started#3-practise). `Enter` or `l` opens the highlighted item; `c` next to the goal opens Settings. Practice modes live under `a` and also work as shortcuts from home (`s`, `p`, `m`, `i`, `x`, `e`).

## Flashcards

| Key | Action |
|---|---|
| `Space` / `l` / `Enter` | Reveal the meaning |
| `1` `2` `3` `4` | Rate: Again, Hard, Good, Easy |
| `a` | Play the pronunciation |
| `s` | Skip without recording an answer |
| `q` | End the session |

No Enter is needed after a rating. On the session results screen, only `Enter` or `l` goes home; `q` and `Space` do nothing there (so a held key cannot skip the summary).

![A flashcard with its meaning revealed, waiting for a rating](https://raw.githubusercontent.com/viys/stealthlingo/master/docs/images/flashcard.png)

## Spelling, missing letters and listening

| Key | Action |
|---|---|
| Type, then `Enter` | Submit the answer |
| `Tab` | Give up and show the answer (recorded as wrong) |
| `Ctrl+N` | Skip without recording an answer |
| `Enter` on an empty line | Replay the recording (listening) |
| `Ctrl+R` | Play the other accent (listening) |
| `Ctrl+C` | End the session (finished answers are already saved) |

A wrong answer shows which letters were extra or missing. Missing-letter questions show the word with some letters blanked out (`e _ h e _ e r _ l`); type the whole word.

![A wrong spelling answer: the missing letter is marked in the answer](https://raw.githubusercontent.com/viys/stealthlingo/master/docs/images/spelling.png)

## Accents

`a` plays your default accent (the `accent` setting) first. Pressing it again on the same word plays the other recorded accent, and so on. The footer shows which accent comes next and the header which one is playing. Words recorded in only one accent always play that recording.

## Look up

![Looking a word up: UK and US pronunciations and the main definitions](https://raw.githubusercontent.com/viys/stealthlingo/master/docs/images/lookup.png)

| Key | Action |
|---|---|
| Type, then `Enter` | Look the word up |
| `s` | Save the word, or remove it if saved |
| `a` | Play it |
| `Tab` | Switch between the brief and the full entry |
| `/` | Start a new lookup |
| `q` | Back |

## Word list

| Key | Action |
|---|---|
| `/` | Filter by text (word or note) |
| `s` | Cycle the status filter: new, learning, review, mastered, all |
| `p` | Cycle the part-of-speech filter (most common first) |
| `u` | Toggle "due now only" |
| `Enter` / `l` | Open the saved entry (works offline) |
| `a` | Play the pronunciation |
| `n` | Edit the personal note |
| `d`, then `y` or `l` | Remove the word |
| `PgUp` `PgDn`, `g` `G` | Jump through long lists |

Words an AI agent added are marked `agent`, and the details under the selected word show the agent's reason. A word you remove here is never added back by an agent; see [AI Agents (MCP)](AI-Agents-MCP).

## Settings

| Key | Action |
|---|---|
| `←` `→` (or `-` `+`) | Change the selected value |
| `PgUp` `PgDn` | Change it by 10 |
| `Enter` / `l` | Type a number (or switch the accent) |
| `r` | Restore the selected setting's default |
| `R`, then `y` or `l` | Restore every setting |
| `e` | Export a `.json` backup or `.csv` word list |
| `i` | Import a backup or word list |
| `q` / `Backspace` | Back to the home screen |

Each change is saved to `config.json` immediately. Typed values outside the allowed range are rejected. If the daily goal is higher than what can be practised today, the settings screen warns you but still saves it. See [Configuration](Configuration).

### Import / export from Settings

`e` and `i` open a path screen (same formats as the CLI). Relative paths are resolved against the process working directory (shown as **Relative to** on the screen). Prefer an absolute path if you are unsure.

**Export:** `Tab` or `←`/`→` switches JSON ↔ CSV and updates the extension. The default path is `stealthlingo-YYYY-MM-DD.json` in the current directory. If the file already exists, confirm overwrite with `y` or `l`.

**Import:** type a `.json` or `.csv` path and press `Enter`, then confirm. Missing files are reported before confirmation. JSON merges into your library; CSV looks up and saves each word (may use the network). `q` or Ctrl+C returns to Settings.

Details and merge rules: [Data and Backups](Data-and-Backups).

## Stats

Saved words by status, due count, today's goal progress and the last 7 days, today's and all-time answers with accuracy, and the next review.

## Small terminals

The interface needs at least 40×12 characters. In short windows the boxes shrink, the home summary fits on one line, and the menu splits into two columns (in wide windows) or scrolls, so the selected item and the answer field stay visible.

## Saving

Every answer is saved as soon as it is given, so ending a session or hiding the app never loses finished work. A question you did not answer is never recorded as wrong.
