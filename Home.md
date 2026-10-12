**StealthLingo** is a small terminal app for English vocabulary practice in spare minutes. Look a word up, save it, and practise it with flashcards, spelling, missing letters, listening or a mix of them, toward a daily word goal. Esc hides the whole screen at once.

![StealthLingo home screen: today's goal, due words and the practice menu](https://raw.githubusercontent.com/viys/stealthlingo/master/docs/images/home.png)

- **Dictionary:** English [Wiktionary](https://en.wiktionary.org/) through Wikimedia's official API. No account or API key needed.
- **Progress:** spaced repetition (a simplified SM-2), stored in a local SQLite database. Saved words can be practised offline.
- **Interfaces:** a full-screen terminal interface, or line-by-line prompts with `--plain` and in pipes.
- **AI agents:** an optional MCP server lets an agent such as Cursor or Claude add words you may not know while you read or code. StealthLingo itself never calls an AI model.

This wiki documents version **0.1.4**. English is the only supported language for now.

## Start here

| If you want to... | Read |
|---|---|
| Install the program | [Installation](Installation) |
| Try it in two minutes | [Getting Started](Getting-Started) |
| Learn the keys of the full-screen app | [Full-Screen Interface](Full-Screen-Interface) |
| Look up a command or flag | [Commands](Commands) |
| Choose how to practise | [Study Modes](Study-Modes) |
| Understand when words come back | [Scheduling](Scheduling) |
| Set a daily target | [Daily Goal](Daily-Goal) |
| Change settings | [Configuration](Configuration) |
| Let an AI agent suggest words | [AI Agents (MCP)](AI-Agents-MCP) |
| Ctrl+click words in Windows Terminal | [Clickable Lookups](Clickable-Lookups) |
| Back up or move your words | [Data and Backups](Data-and-Backups) |
| Know where definitions come from | [Dictionary Data](Dictionary-Data) |
| Fix a problem | [Troubleshooting](Troubleshooting) and [FAQ](FAQ) |
| Work on the code | [Development](Development) |

## What StealthLingo does not do

No GUI, accounts, cloud sync or plugins, and no translations: definitions come from Wiktionary only. You can attach your own note (for example a translation) to any saved word.
