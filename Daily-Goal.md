`daily_goal` is the number of **different words** to practise each local day. It is 10 by default, and `0` turns it off.

```bash
stealthlingo config set daily_goal 20
stealthlingo config set daily_goal 0      # no goal
```

You can also change it on the settings screen (`c` on the home screen).

## What counts

- A word counts once it has at least one submitted answer today, in any mode, right or wrong.
- Answering the same word again does not count twice: retrying a missed word at the end of a session, or doing flashcards and then spelling, still counts as one word.
- Skipped words do not count.
- Words answered through any interface count: full-screen, `--plain` or a mix.

## Where progress is shown

- The home screen: `Daily goal  6 / 10 words · 4 to go`
- The stats screen and `stealthlingo stats`, together with the last 7 days, for example `Sat 12 ✓ · Sun 4 · ...  (3 of 7 reached)`
- The end of each session, with a line when the goal was reached during it

## Goal mode

Sessions started from the **home screen** or by **`stealthlingo --plain`** run in goal mode while today's goal is not reached yet:

- There is no time limit; the session ends when the goal is reached.
- The header shows the progress, for example `goal 7/10`.
- If you run out of words first, the session ends and says how many words were missing, and suggests raising `daily_new_limit` or saving more words.

Once the goal is reached, or when `daily_goal` is `0`, these sessions last `default_minutes` again. Explicit `--minutes` or `--count` always win, and `stealthlingo study` / `review` without them use `default_minutes`.

The goal is only a target. It never stops you from quitting, does not interrupt sessions with pop-ups, and does not affect the Esc boss key.

## Choosing a realistic goal

On a given day you can practise at most:

> words already practised today + words due now + new words left under `daily_new_limit`

If the goal is higher than that, the settings screen warns you. Raise `daily_new_limit`, save more words, or lower the goal. The defaults (goal 10, 10 new words a day) are chosen so a fresh install can reach the goal.
