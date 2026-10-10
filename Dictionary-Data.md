All dictionary content comes from the English [Wiktionary](https://en.wiktionary.org/) through Wikimedia's official API. No account or key is needed.

## What is fetched

| Data | Source |
|---|---|
| Definitions, examples, parts of speech | Wiktionary REST API |
| IPA pronunciations (labelled UK / US where Wiktionary says so) | Page source |
| Synonyms and antonyms | Page source |
| Recordings (OGG) | Wikimedia Commons |

Each entry is cached in the local database the first time it is looked up, together with its source URL and license. `lookup --all` shows both.

## Typed form and headword

When what you type and the dictionary headword differ (`Ephemeral` and `ephemeral`, or `ran` and `run`), StealthLingo remembers the typed form, so `add` and `remove` refer to the same saved word. Invisible characters copied from web pages (zero-width spaces, soft hyphens and similar) are removed before a lookup.

## Coverage

Coverage varies by word. Pronunciations, recordings, examples, synonyms and antonyms can all be missing, and StealthLingo treats every field as optional:

- Words without a recording are skipped in listening practice (and in the listening turns of mixed practice).
- Words without a definition are skipped in spelling and missing-letter practice.
- Words Wiktionary has no English entry for cannot be saved.

## Translations and your own notes

Wiktionary is not a translation service, so StealthLingo shows no translations. Add your own with a note:

```bash
stealthlingo add ephemeral --note "短暂的"
```

Notes are shown when you practise, are searched by `search` and the word list filter, and are never shared with AI agents.

## License and fair use

Wiktionary content is licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The service is free and run by volunteers' donations, and can be slow or down:

- StealthLingo sends a descriptive user agent and only queries words you look up.
- Respect [Wikimedia's terms of use](https://foundation.wikimedia.org/wiki/Policy:Terms_of_Use).
- Do not redistribute cached data in bulk without honoring the license.

## Entries from pre-release builds

Development builds from before v0.1.0 could also use the Free Dictionary API or Merriam-Webster. Words cached from those are still readable offline, and are replaced with Wiktionary data the next time they are looked up. Study progress and notes are kept.
