On Windows, `lookup` can turn pronunciations and the add/remove line into terminal hyperlinks. Ctrl+click one to play a recording or to save or remove the word, without typing another command.

## Enable it

```bash
stealthlingo links install
```

This registers a `stealthlingo://` link handler for your user. No administrator rights are needed. The handler is `stealthlingo-link`, which the installer puts next to `stealthlingo`; keep the two together.

## What you can click

- **Pronunciations** that have a recording: the recording plays in the background, without opening a browser or a window.
- **The last line** of the lookup:
  - `+ Add to word list` saves the word.
  - `Saved in your word list · Remove` removes it.

Run `lookup` again to see the updated line.

## Removing by link keeps progress

Because other programs can also open `stealthlingo://` links, a removal by link keeps the word's study progress. Adding the word again, by link or with `add`, restores it. The `remove` command starts the word over instead.

Either way, a removed word is never added back by an AI agent.

## Supported terminals

Links work in terminals that render hyperlinks, such as Windows Terminal and the VS Code or Cursor terminal. Elsewhere `lookup` prints plain text with the matching `add` and `audio` commands.

```bash
stealthlingo links status        # what was detected and whether the handler is installed
stealthlingo links uninstall     # remove the handler
```

`FORCE_HYPERLINK=1` turns links on when detection misses your terminal, and `FORCE_HYPERLINK=0` turns them off.

## When a click does nothing

Errors from the link handler are written to `link-errors.log` in the data directory (`stealthlingo config` shows where that is). See also [Troubleshooting](Troubleshooting#clickable-lookups).
