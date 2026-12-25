# 02 · To-do list

> A to-do list in the terminal that remembers your items between runs.

## What you will learn

- `argparse` with sub-commands (`add`, `list`, `done`, `remove`)
- Saving and loading JSON
- Returning an exit code instead of crashing on bad input

## Run it

```bash
python todo_cli.py add "buy milk"
python todo_cli.py add "call Asha"
python todo_cli.py done 1
python todo_cli.py list
```

```text
1. [x] buy milk
2. [ ] call Asha
```

The list is saved in `todo.json` in the current folder. Use `--file` for another file:

```bash
python todo_cli.py --file work.json add "send report"
```

## How it works

Every command loads the file, changes the list in memory, saves it, and prints the result.
Items are numbered from 1 in the output, and the same number is what you pass to `done` and
`remove`. A bad number prints an error and exits with code 2 without changing the file.

## Test it

```bash
python -m unittest
```

## Exercises

1. Add an `edit NUMBER "new text"` command.
2. Add `list --open` to show only items that are not done.
