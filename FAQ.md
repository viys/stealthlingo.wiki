**Which languages can I learn?**
English only, for now. Definitions come from the English Wiktionary.

**Why is it called StealthLingo?**
It is built for a few minutes of practice in a terminal between other work, and Esc instantly hides it and shows the shell you started from.

**Does StealthLingo use AI?**
No. It never calls an AI model. The optional MCP server lets an AI agent you already use save words to your list, but definitions always come from Wiktionary. See [AI Agents (MCP)](AI-Agents-MCP).

**Can it show translations in my language?**
Not from the dictionary. Add your own translation as a note: `stealthlingo add ephemeral --note "短暂的"`. Notes are shown when you practise.

**Do I need an account or an API key?**
No. Wiktionary's API needs neither, and everything else is local.

**Does it work offline?**
Practising, reviewing, the word list, search and stats never need the network. Looking up or saving a new word does, and so does the first play of a recording. See [Data and Backups](Data-and-Backups#offline-behavior).

**How long should a session be?**
As long as you like. By default a session from the home screen runs until you reach your [Daily Goal](Daily-Goal) (10 words), and other sessions last 5 minutes. `--count` and `--minutes` set it per session.

**What do Again, Hard, Good and Easy do exactly?**
See [Scheduling](Scheduling), which has the exact intervals and an example.

**Does skipping a word hurt?**
No. A skipped word is not recorded at all and stays due. Giving up (`Tab` or `?`) does count as a wrong answer.

**Will I see mastered words again?**
Yes, at long intervals (three weeks or more), so you keep them.

**How do I reset one word?**
`stealthlingo remove <word>` and then `stealthlingo add <word>` start it over. Removing by Ctrl+click on Windows keeps the progress instead.

**What is the difference between `study` and `review`?**
`review` only shows due words, as flashcards. `study` also brings in new words (up to `daily_new_limit` per day) and supports every mode.

**Can I import a word list?**
Yes. CLI: `stealthlingo import words.csv` (a `word` column, optional `note`). Or in the full-screen app: Settings → `i`. See [Data and Backups](Data-and-Backups#csv-word-lists).

**Import says the file was not found.**
Relative paths are resolved from the directory where you started StealthLingo, not from the data directory. Use an absolute path, or `cd` to the folder that contains the file first.

**How do I quit?**
Only **Ctrl+C** quits the full-screen app. `q` always means “go back”, never exit.

**Can I sync between computers?**
There is no built-in sync. Export a JSON backup and import it on the other computer (CLI or Settings → `e` / `i`); importing merges and keeps the most recent progress.

**Can several programs use it at the same time?**
Yes. The full-screen app, commands in another terminal and MCP servers can share the same database.

**Is there a GUI or a mobile app?**
No, and none is planned; StealthLingo is meant to stay a small terminal tool.

**How do I uninstall it completely?**
Delete the two executables, run `stealthlingo links uninstall` first on Windows if you used clickable lookups, and delete the data directory that `stealthlingo config` shows.
