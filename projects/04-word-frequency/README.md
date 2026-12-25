# 04 · Word frequency

> Count the words in a text file and show the most common ones.

## What you will learn

- Regular expressions for splitting text into words
- `collections.Counter`
- Reading a file or standard input with the same code

## Run it

```bash
python word_frequency.py notes.txt
python word_frequency.py notes.txt --top 5 --min-length 4
echo "the cat and the hat" | python word_frequency.py
```

```text
the  2
and  1
cat  1
hat  1
```

## How it works

`WORD` finds runs of letters, with apostrophes allowed inside a word (`don't`). Everything
is lower-cased before counting. `top` sorts by count and breaks ties alphabetically, so the
output is the same on every run.

## Known limitation: Hindi and other Indic scripts

The word pattern treats a vowel sign (matra) as punctuation, so a Hindi word is cut into
single letters:

```text
>>> WORD.findall("हिंदी भाषा")
['ह', 'द', 'भ', 'ष']
```

Fixing this is a good contribution. See the open issues.

## Test it

```bash
python -m unittest
```

## Exercises

1. Add `--ignore FILE` to skip the words listed in a file (stop words such as "the").
2. Print a simple bar of `#` characters next to each count.
