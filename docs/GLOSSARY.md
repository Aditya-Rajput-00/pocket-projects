# Glossary

Plain-English meanings for the technical terms used across Pocket Projects and its guides.

## 2D grid

A flat table of rows and columns used to represent a map, board, or maze inside a program.

## argparse

A built-in Python module that reads options and values typed after a script name in the terminal.
It also creates helpful usage and `--help` messages automatically.

## Branch

A separate copy of your work inside a Git repository. Using a branch lets you make changes without
disturbing the main version of the project.

## Breadth-first search (BFS)

A way of exploring a grid or map layer by layer—checking everything 1 step away, then 2 steps away,
and so on—so the first route that reaches the exit is guaranteed to be shortest.

## Clone

A full copy of an online Git repository downloaded to your own computer so you can edit files and
run programs locally.

## collections.Counter

A built-in Python tool that counts how many times each item appears in a list, text, or other
collection.

## collections.deque

A built-in Python double-ended queue that lets a program quickly add or remove items from either
end, making it ideal for breadth-first search.

## Combining mark

A special character that attaches to another letter to change how it looks or sounds, such as a
vowel sign in Hindi.

## Command-line argument

An extra word or value you type after a program's name in the terminal to give it input or change
how it runs.

## Decimal

A built-in Python number type for exact base-10 arithmetic. It is used for money because it avoids
tiny rounding errors caused by binary floats.

## Deterministic

Giving the exact same output every time you run a program with the same input, with no surprise
random changes.

## Echo

Showing the characters you type on the screen in the terminal. Password prompts turn echoing off
so nobody looking at your screen can read what you type.

## Encoding

The rule a computer uses to store text characters as numbers (bytes) in a file. Reading a file
with the wrong encoding can make letters look garbled.

## Exit code

A number a program sends back when it finishes running. Zero means it succeeded, while a non-zero
number (such as `2`) signals an error or bad input.

## Float

A standard Python number type for decimals that stores values in binary. Because some decimals
like `0.1` cannot be stored exactly in binary, floats can show tiny rounding errors.

## Fork

Your own personal copy of someone else's repository on GitHub. You make changes in your fork before
sending them back for review.

## getpass

A built-in Python module that asks the user for a password in the terminal without showing the
typed characters on the screen.

## Greedy algorithm

A problem-solving method that picks the best-looking option at each step right now. In the expense
splitter, it repeatedly matches the biggest debtor with the biggest creditor.

## Injected input and output

Passing custom input and output functions into a function instead of hard-coding keyboard typing or
screen printing, which makes the code easy to test automatically.

## JSON

A simple, text-based file format (JavaScript Object Notation) used to save and share structured
data like lists and key-value pairs.

## Leitner system

A flashcard study method using numbered boxes: cards you get right move up to a box reviewed less
often, while cards you miss go back to box 1.

## Parent dictionary

A record that remembers which cell you stepped from to reach each cell in a maze, letting the
program trace the shortest path backwards from the exit to the start.

## Pipe

The `|` symbol in a terminal command that sends the output of one program directly into the input
of another program.

## Pull request

A request on GitHub asking the project owner to review your changes and add (merge) them into the
main repository.

## Pure function

A function that depends only on the inputs you pass in, always returns the same result for those
inputs, and changes nothing outside itself.

## Seed

A starting number given to a random-number generator so it produces the exact same sequence of
values every time you run the program.

## Standard input (`stdin`)

The default stream where a terminal program receives text—either from what you type or from data
piped into it using `|`.

## Standard library

The set of built-in modules that come pre-installed with Python, so you do not need to download or
install extra packages.

## State

Information a program saves between runs (like your flashcard progress or to-do list) so it
remembers where you left off.

## Stop words

Very common words (like "the" and "and") that are often skipped when counting or analyzing text
because they add little meaning.

## Sub-command

An action word typed right after a command-line program name to choose what it should do, such as
`add`, `list`, `done`, or `remove`.

## Unicode

An international standard that assigns a unique number to almost every character, symbol, and
emoji used in writing systems around the world.

## unittest

Python's built-in testing module for writing automated checks that verify a program behaves the
way it should.

## UTF-8

The most common text encoding for Unicode. It stores English letters efficiently while also
supporting scripts like Hindi and emoji.
