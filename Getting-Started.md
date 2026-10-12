A two-minute tour. It assumes `stealthlingo` is on your `PATH` (see [Installation](Installation)).

## 1. Look a word up

```bash
stealthlingo lookup ephemeral
```

You get the pronunciations (UK first, then US) and the first definitions of each part of speech. `--all` shows every definition with examples, synonyms, antonyms and the source.

## 2. Save it

```bash
stealthlingo add ephemeral --note "short-lived"
```

The note is yours: write a translation, a mnemonic or where you met the word. Notes are shown when you practise and are never sent anywhere.

## 3. Practise

```bash
stealthlingo
```

This opens the full-screen app. The home screen shows today's goal, what is due and a menu:

| Key | Action |
|---|---|
| `r` | Review due words |
| `a` | Open the practice submenu |
| `/` | Look up a word |
| `w` | Word list |
| `t` | Stats |
| `c` | Settings |

Practice submenu (`a`, or these keys straight from home):

| Key | Action |
|---|---|
| `s` | Flashcards |
| `p` | Spelling |
| `m` | Missing letters |
| `i` | Listening |
| `x` | Mixed practice |
| `e` | Retry mistakes |
| `h` / `Backspace` | Back to home |

`↑`/`↓` (or `k`/`j`) move, and `Enter` or `l` confirms. Only **Ctrl+C** quits the app; `q` never closes it (it only goes back from other screens).

Press **Esc** at any time to hide the app and show the shell you started from. Press Esc again to come back.

## 4. Come back tomorrow

Each answer moves the word along its review schedule; see [Scheduling](Scheduling). Next time, run `stealthlingo` again: due reviews come first, then up to `daily_new_limit` new words, until you reach your [Daily Goal](Daily-Goal).

## Without the full-screen app

```bash
stealthlingo --plain                         # review due words, or study new ones
stealthlingo study --mode spelling --count 10
stealthlingo review --minutes 3
```

`--plain` uses line-by-line prompts. They are also used automatically when input or output is not a terminal, such as in a pipe.

## Next steps

- [Study Modes](Study-Modes): what each mode asks and how answers are graded
- [Full-Screen Interface](Full-Screen-Interface): every key
- [Data and Backups](Data-and-Backups): export and import from Settings or the CLI
- [AI Agents (MCP)](AI-Agents-MCP): let your coding agent save words for you
