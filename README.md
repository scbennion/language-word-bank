# CSV columns and spaced repetition logic

Vocab list for French to English practice. Data lives in `french_vocab.csv`.

## Columns

| Column | Meaning |
|---|---|
| word | Word or phrase, without the article (jambe, not la jambe). |
| part_of_speech | noun, verb, adjective, conjunction, etc. |
| gender | m or f for nouns (this is where the article comes from), blank otherwise. |
| spoken_use | common, occasional, or rare/written only, for everyday speech. |
| group | Theme the word belongs to (body parts, connectors). |
| confidence | Estimated mastery, 0 to 1. |
| last_practiced | Date of last practice (YYYY-MM-DD). |
| times_practiced | Number of practice sessions including the word. |
| recent_accuracy | Last 5 results, newest last, 1 = correct, 0 = wrong (e.g. 1,0,1,1,1). |
| notes | Traps, other important meanings, and common idioms for the word. |

## Rules

- Every new word gets all columns filled, with the correct part of speech and gender.
- New words start at confidence 0.05.

## Spaced repetition

A word's streak is the number of correct answers in a row at the end of recent_accuracy.

| Streak | Review again after |
|---|---|
| 0 | 1 day |
| 1 | 2 days |
| 2 | 4 days |
| 3 | 8 days |
| 4 | 16 days |
| 5 | 32 days |

- **Review date:** last_practiced plus the interval from the table. A word is ready for review on or after this date.
- **Practice order:** words furthest past their review date first, then lowest confidence.
- **Confidence:** (correct answers in recent_accuracy / number of results) x 0.9^(days past review date), never below 0.05.
- A wrong answer resets the streak to 0, so the word returns the next day.
