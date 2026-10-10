Settings live in `config.json` in the data directory. Change them on the settings screen (`c` on the home screen) or with `stealthlingo config`.

```bash
stealthlingo config                          # every value, its default and range, and data paths
stealthlingo config set daily_goal 20
stealthlingo config set daily_new_limit 15
stealthlingo config set default_minutes 3
stealthlingo config set accent us            # play American recordings first
stealthlingo config reset daily_goal         # back to the default
stealthlingo config reset                    # every setting, after confirmation
stealthlingo config reset --yes              # every setting, no confirmation
```

## Settings

| Key | Default | Range | Meaning |
|---|---|---|---|
| `daily_goal` | 10 | 0–500, 0 = off | Different words to practise per day; see [Daily Goal](Daily-Goal) |
| `daily_new_limit` | 10 | 0–200, 0 = review only | Never-studied words introduced per day |
| `default_minutes` | 5 | 1–120 | Session length without `--minutes` or `--count` |
| `accent` | uk | uk / us | Accent played first |
| `mcp_daily_add_limit` | 30 | 0–200, 0 = off | Words AI agents may add per day; see [AI Agents (MCP)](AI-Agents-MCP) |
| `http_timeout_secs` | 10 | 1–120 | Time limit for one dictionary lookup |

`accent` accepts common spellings such as `uk`, `us`, `british` or `american`. Words recorded in only one accent always play that recording.

## Editing config.json by hand

```json
{
  "daily_goal": 10,
  "daily_new_limit": 10,
  "default_minutes": 5,
  "http_timeout_secs": 10,
  "accent": "UK",
  "mcp_daily_add_limit": 30
}
```

- Missing keys use their defaults, and unknown keys are ignored.
- A number outside the range is pulled to the nearest allowed value; any other bad value uses the default. StealthLingo prints a warning (or shows it in the full-screen app) and leaves the file alone until you change a setting, which writes the corrected values.
- If the file is not valid JSON, StealthLingo stops with an error naming the file. Fix it, or delete it to start from the defaults.
- Changes made while the full-screen app is open apply when you go back to the home screen, the stats or settings screen, or start a session. The MCP server rereads the file on every tool call.

Settings from development builds before v0.1.0 (`dictionary_source`, `merriam_webster_key` and similar) are ignored and removed on the next save.

## Environment variables

| Variable | Effect |
|---|---|
| `STEALTHLINGO_HOME` | Use this directory for the database, config and audio cache |
| `NO_COLOR` | Turn colors off |
| `FORCE_HYPERLINK` | `1` or `0` overrides terminal hyperlink detection for [Clickable Lookups](Clickable-Lookups) |

## Data locations

`stealthlingo config` prints the data directory, database, config file and audio cache, along with the database schema version. See [Data and Backups](Data-and-Backups).
