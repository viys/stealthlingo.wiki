Every mode works in both the full-screen interface and `--plain`. Choose a mode from the home screen menu or with `stealthlingo study --mode <MODE>`.

| Mode | You see | You do | Graded as |
|---|---|---|---|
| `memory` | The word | Reveal the meaning, then rate yourself | Your rating: Again, Hard, Good or Easy |
| `spelling` | Definitions with the word blanked out | Type the word | Good if correct, Again if wrong |
| `letters` | Definitions plus the word with about half its letters missing | Type the whole word | Same as spelling |
| `listening` | Nothing: the recording plays | Type the word you hear | Good if correct, Again if wrong |
| `mixed` | One of the above per word | Depends on the word | Depends on the mode used |

## memory (flashcards)

You see the word and its pronunciation. Reveal the definitions and examples (plus your note), then rate how well you knew it:

- `1` **Again**: you did not know it
- `2` **Hard**: you got it with effort
- `3` **Good**: you knew it
- `4` **Easy**: you knew it instantly

See [Scheduling](Scheduling) for what each rating does.

## spelling

Up to two definitions are shown with the word itself replaced in definitions and examples. A hint gives the length: `9 letters`, or `2 words, 8 letters` for phrases. Words without a definition are skipped in this mode.

## letters (missing letters)

Like spelling, but the hint shows the word with roughly half of its letters replaced by blanks:

```
e _ h e _ e r _ l
```

The first letter of each word and all punctuation stay visible, and the same word always gets the same blanks. You still type the whole word. Answers are recorded as spelling practice.

## listening

The pronunciation plays and you type the word. Only words with a recording are used; replay with `Enter` on an empty line (full-screen) or `r` (`--plain`). If the recording fails to play, you can retry or skip.

## mixed

Words you have never studied start as flashcards. Other words rotate between flashcards, spelling, missing letters and listening, using only the modes the word supports (listening needs a recording, the spelling modes need a definition). The header shows which mode the current word uses.

## Retry mistakes

`--mistakes` (or `e` on the home screen, which uses mixed practice) builds the session from:

- saved words answered wrong in the last 30 days, and
- words you forgot after having learned them (lapses),

most recent mistakes first, then the words forgotten most often, whether or not they are due. It works with every mode.

## Answer checking

Typed answers ignore case and surrounding whitespace. Apostrophes and hyphens count: `well-being` is not `wellbeing`.

## Common keys

| Action | Full-screen | `--plain` |
|---|---|---|
| Reveal (flashcards) | `Space` / `l` / `Enter` | `Enter` |
| Rate | `1`–`4` | `1`–`4` then `Enter` |
| Play audio | `a` | `a` |
| Give up (typed modes) | `Tab` | `?` |
| Skip | `s` (flashcards), `Ctrl+N` (typed) | `s` |
| End the session | `q`, or `Ctrl+C` while typing an answer | `q` / `Ctrl+C` |

Skipping records nothing. Giving up is recorded as a wrong answer. A word answered wrong comes back once more at the end of the same session.

## Session length

A session ends when the first of these happens:

- `--count` answers were given or `--minutes` passed,
- otherwise `default_minutes` passed (5 by default),
- the [Daily Goal](Daily-Goal) was reached, for sessions started from the home screen or `stealthlingo --plain`,
- there are no more words.

In `--plain`, Ctrl+C ends the session after saving finished answers; a second Ctrl+C exits immediately.
