StealthLingo uses a simplified version of the SM-2 spaced-repetition algorithm. Each saved word has an **interval** (days until it is due again), an **ease factor** (how fast the interval grows, 2.5 to start) and a count of successful **repetitions**.

## What each answer does

| Answer | New interval | Ease factor |
|---|---|---|
| **Again** | Due again in 10 minutes; repetitions reset to 0 | −0.2 |
| **Hard** | Previous interval × 1.2, at least half a day | −0.15 |
| **Good** | 1st success: 1 day. 2nd: 3 days. After that: previous × ease, at least one day longer than before | unchanged |
| **Easy** | The Good interval × 1.3, at least one day longer than Good | +0.15 |

The ease factor stays between 1.3 and 3.0. Intervals are rounded to a hundredth of a day.

Typed answers (spelling, missing letters, listening) count as **Good** when correct and **Again** when wrong or given up.

## Example

A new word answered Good every time, with the starting ease of 2.5:

| Answer | Interval | Status |
|---|---|---|
| 1st Good | 1 day | learning |
| 2nd Good | 3 days | review |
| 3rd Good | 7.5 days | review |
| 4th Good | 18.75 days | review |
| 5th Good | 46.88 days | mastered |

One Again at any point sends the word back to 10 minutes, lowers its ease and counts a **lapse** if the word had been studied before.

## Statuses

| Status | Meaning |
|---|---|
| `new` | Saved but never answered |
| `learning` | Fewer than two successful answers in a row, or just forgotten |
| `review` | Two or more successful answers in a row |
| `mastered` | Interval of 21 days or more |

Mastered words still come back for review at their long intervals.

## Which words a session uses

1. Words that are due now come first, earliest first.
2. Then never-studied words, up to `daily_new_limit` (10 by default) new words started per local day. Setting it to `0` means review only.
3. A word answered wrong comes back once more at the end of the same session.

Listening only uses words with a recording, and the spelling modes only words with a definition. `--mistakes` uses a different queue; see [Study Modes](Study-Modes#retry-mistakes).

## Days

"Today" always means your local calendar day, including for `daily_new_limit`, the [Daily Goal](Daily-Goal) and the agent add limit. Times are stored in UTC, so changing time zones does not lose anything.

## Can I change the algorithm?

Not at the moment. You can control how much you study with `daily_new_limit`, `daily_goal` and session lengths; see [Configuration](Configuration).
