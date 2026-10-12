## Installing

**`stealthlingo` is not recognized / command not found.** The installer adds `~/.cargo/bin` to your `PATH`, which only takes effect in new terminals. Open a new window, or run it by its full path (`~/.cargo/bin/stealthlingo`).

**Building on Linux fails with an ALSA error.** Install the ALSA development package, for example `sudo apt install libasound2-dev`, then build again.

**Building fails with a Rust version error.** StealthLingo needs Rust 1.88 or newer: `rustup update stable`.

## Looking words up

**"not found".** Wiktionary has no English entry under that spelling. Check the spelling, try the base form (`run` for `running` usually works either way), or look at [en.wiktionary.org](https://en.wiktionary.org/) directly.

**Lookups are slow or time out.** Wiktionary can be slow. Raise the limit with `stealthlingo config set http_timeout_secs 30`. When it cannot be reached, `lookup` shows the cached copy if there is one, and saved words can always be practised offline.

**Behind a proxy.** Set `HTTPS_PROXY` (and `HTTP_PROXY`) to your proxy's address before running StealthLingo.

## Audio

**No sound for a word.** Not every word has a recording. `lookup` says whether one exists, and `lookup --all` lists the pronunciations. Recordings are downloaded the first time they are played, so the first play needs a connection.

**No sound at all on Linux.** Playback uses ALSA. Check that `libasound2` is installed and that other programs can play sound. On WSL, sound needs WSLg or a configured PulseAudio server.

**The wrong accent plays first.** `stealthlingo config set accent us` (or `uk`). Words recorded in only one accent always play that one. In the full-screen app, press `a` again to hear the other accent.

## Full-screen interface

**Line-by-line prompts appear instead of the full-screen app.** The full-screen interface needs both input and output to be a terminal. Pipes, redirects and some IDE run panels fall back to `--plain`.

**The layout looks broken or cut off.** The interface needs at least 40×12 characters. Make the window bigger, or use `--plain`.

**Colors are hard to read.** Set `NO_COLOR=1` to turn colors off.

**Esc takes a moment to respond.** Some terminals and multiplexers (tmux, screen) delay Esc to tell it apart from escape sequences. In tmux, `set -sg escape-time 10` makes it immediate.

**`q` does not quit.** That is intentional: only Ctrl+C quits the full-screen app. `q` always means go back.

**Import / export cannot find the file.** Relative paths use the directory where you started the program (shown as **Relative to** on the import/export screen), not the data directory. Use an absolute path, or export first with `e` so the file exists. See [Data and Backups](Data-and-Backups).

## Configuration

**"config file ... is not valid".** `config.json` is not valid JSON, usually because of a hand edit. Fix the file, or delete it to go back to the defaults. `stealthlingo config` shows where it is.

**A warning about a value in config.json.** The value is outside its range or of the wrong type, so StealthLingo is using the nearest allowed value or the default. Changing any setting writes the corrected values; `stealthlingo config set <key> <value>` fixes one directly.

## Clickable lookups

**Links do not appear.** Your terminal may not render hyperlinks, or detection missed it. Check `stealthlingo links status`, and try `FORCE_HYPERLINK=1`.

**Clicking does nothing.** Run `stealthlingo links install` once, and keep `stealthlingo-link` in the same folder as `stealthlingo`. Errors are written to `link-errors.log` in the data directory. See [Clickable Lookups](Clickable-Lookups).

## AI agents (MCP)

**The agent does not see the StealthLingo tools.**

1. Use the full path of the executable as `command`; MCP clients often start servers with a shorter `PATH` than your terminal.
2. Restart the client, or reload its MCP servers, after editing its configuration.
3. Check the client's MCP log for errors; StealthLingo writes warnings to standard error.
4. Check that the server starts by hand; see [AI Agents (MCP)](AI-Agents-MCP#checking-the-server-by-hand).

**The agent reports `limit_reached`.** Agents already added `mcp_daily_add_limit` words today (30 by default), or the limit is `0`. Raise it with `stealthlingo config set mcp_daily_add_limit 50`; the next call picks it up.

**The agent reports `dismissed` for a word I want.** You removed that word earlier. Save it yourself with `stealthlingo add <word>`; after that, agents can treat it like any other word.

**The agent's words show up in my list.** That is the point, but you stay in control: remove any of them with `d` in the word list or `stealthlingo remove`, and they will not be suggested again. Set `mcp_daily_add_limit` to `0` to stop agents adding words.

## Data

**Studying on a second computer.** Use `export` and `import`; see [Data and Backups](Data-and-Backups).

**"database is locked".** Another StealthLingo process (often an MCP server) is writing at the same moment. StealthLingo waits briefly and retries; if the message persists, close other StealthLingo windows and try again.

## Still stuck?

[Open an issue](https://github.com/viys/stealthlingo/issues) with your operating system, `stealthlingo --version`, the command you ran and the full error message.
