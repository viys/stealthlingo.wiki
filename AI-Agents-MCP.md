`stealthlingo mcp` runs a [Model Context Protocol](https://modelcontextprotocol.io) server over stdin/stdout. An AI agent in your editor or chat app can then look words up and save the ones you may not know while you read or code. StealthLingo itself never calls an AI model: the agent decides which words to suggest, and StealthLingo stores them with Wiktionary definitions.

## Set up your client

In every client the server is the command `stealthlingo` with the argument `mcp`. If `stealthlingo` is not on the `PATH` your client sees, use the full path of the executable, for example `C:\\Users\\you\\.cargo\\bin\\stealthlingo.exe` in JSON on Windows.

### Cursor

`~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "stealthlingo": {
      "command": "stealthlingo",
      "args": ["mcp"]
    }
  }
}
```

### Claude Desktop

Settings → Developer → Edit Config opens `claude_desktop_config.json` (`%APPDATA%\Claude\` on Windows, `~/Library/Application Support/Claude/` on macOS). Add the same `mcpServers` block as for Cursor and restart Claude Desktop.

### Claude Code

```bash
claude mcp add stealthlingo -- stealthlingo mcp
```

### VS Code (GitHub Copilot agent mode)

`.vscode/mcp.json` in a workspace:

```json
{
  "servers": {
    "stealthlingo": {
      "type": "stdio",
      "command": "stealthlingo",
      "args": ["mcp"]
    }
  }
}
```

### Codex CLI

`~/.codex/config.toml`:

```toml
[mcp_servers.stealthlingo]
command = "stealthlingo"
args = ["mcp"]
```

### Other clients

Any client that can start a stdio MCP server works. The server speaks protocol versions `2025-06-18` and `2025-03-26`.

To use a separate word list for the agent (for testing, say), set `STEALTHLINGO_HOME` in the server's environment; most clients accept an `env` object next to `command`.

## Things to ask

- "Add the words on this page that I might not know to StealthLingo."
- "While reviewing this PR, save any English words in the comments that a non-native speaker might not know."
- "What does *ubiquitous* mean? Use StealthLingo."
- "How is my vocabulary practice going today?"

The server tells the agent to check your study status first and to add few or no words when many saved words have not been started yet.

## Tools

| Tool | What it does | Network |
|---|---|---|
| `get_study_status` | Saved words, due now, not started yet, `daily_new_limit`, today's goal progress, answers and accuracy, and how many words agents may still add today | Never |
| `list_words` | Saved words with status, due time, audio, lapses, a short definition and who added it | Never |
| `lookup_word` | The Wiktionary entry for a word: parts of speech, definitions, examples, IPA, whether a recording exists, source and license. Does not save it | Only for uncached words |
| `add_words` | Save up to 20 words per call, each with an optional `reason` | Only for uncached words |

### list_words arguments

| Argument | Meaning |
|---|---|
| `query` | Only words containing this text (your notes are not searched) |
| `status` | `new`, `learning`, `review` or `mastered` |
| `limit` | 1–1000, default 100 |

### add_words results

Each requested word gets one result:

| Status | Meaning |
|---|---|
| `added` | Saved to your list |
| `already_saved` | Already on your list; nothing changed |
| `dismissed` | You removed this word before; the agent should not suggest it again |
| `not_found` | Wiktionary has no English entry for it |
| `network_error` | The lookup failed; nothing was saved |
| `deferred` | The call ran out of time before this word; call again with it |
| `limit_reached` | Today's `mcp_daily_add_limit` was used up, or it is `0` |
| `invalid` | Empty, too long (over 64 characters) or containing control characters; or a bad reason |

A `reason` is one line of up to 200 characters saying where the word came up. All lookups in one call share a 30-second time budget, so long lists come back in parts as `deferred`.

## What agents can and cannot do

- **Only Wiktionary definitions.** An agent can give a reason, but cannot write definitions, translations or your notes. Words Wiktionary does not have are not added.
- **No destructive tools.** There is no tool to remove words, change settings or record answers.
- **Your removals stick.** Words you removed (with `remove`, `d` in the word list, or a link) are never added back by an agent. Saving one yourself makes it available again.
- **A daily limit.** Agents add at most `mcp_daily_add_limit` (30 by default) words per local day across all clients. Removing an agent's word does not give the slot back. `0` turns adding off. Changes apply to the next tool call, with no restart.
- **Notes stay private.** `list_words` never returns your notes and its `query` does not search them.

## Words an agent added

They are studied like any other word. The full-screen word list marks them `agent` and shows the reason under the selected word; `stealthlingo words` shows `agent` in the `BY` column. JSON backups keep who added each word, the reason, and the words you removed.

## Checking the server by hand

The server reads one JSON-RPC message per line. To see that it starts:

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18"}}' | stealthlingo mcp
```

PowerShell:

```powershell
'{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18"}}' | stealthlingo mcp
```

It answers with one line containing `"serverInfo"` and exits when input ends. Standard output carries only protocol messages; warnings (for example about `config.json`) go to standard error, which most clients show in their MCP logs.

See [Troubleshooting](Troubleshooting#ai-agents-mcp) if the agent does not see the tools.
