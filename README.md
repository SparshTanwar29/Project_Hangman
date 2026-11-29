# Project_Hangman

**FOCP-I (C Programming) Mini Project: Console-based Hangman in C**

## Team Members

| Name | Roll No. |
|------|----------|
| Sparsh Tanwar | 26CSU267 |
| Shailesh Kumar Jha | 26CSU259 |

## Description

Hangman is a word-guessing game played in the console. The computer picks a secret word from a
predefined list, and the player guesses one letter at a time. Correct letters are revealed in the word;
every wrong guess draws another part of the hangman. The player wins by revealing the whole word
before making 6 wrong guesses.

## Features

- Menu-driven interface: Play, How to Play, Scoreboard, Exit
- Three word categories (Programming, Animals, Countries) with 10 words each
- Random word selection using `srand()` / `rand()`
- Word shown as underscores; matching letters revealed at every position
- ASCII hangman drawing that updates after each wrong guess
- Tracks wrong guesses, chances left and all letters already tried
- Input validation: rejects numbers, symbols and more than one character
- Repeated or invalid input does not cost a chance
- Win / lose messages, correct word shown on loss, and a "play another round" option
- Session scoreboard (games played, won, lost, win rate)

## C Concepts Used

`printf` / `scanf` commands, user-defined functions, loops, conditional
statements, arithmetic / relational / logical operators, strings and character arrays, pointers
(string traversal and pass-by-pointer), 1D and 2D arrays, and random number generation.

## How to Compile and Run

```bash
gcc -Wall -o hangman hangman.c
./hangman
```

On Windows (MinGW): `gcc -Wall -o hangman.exe hangman.c` then `hangman.exe`.

## Screenshots

| Main menu | Gameplay | Result |
|-----------|----------|--------|
| ![Menu](screenshots/1_main_menu.png) | ![Gameplay](screenshots/4_gameplay.png) | ![Win](screenshots/6_win_result.png) |

## Repository Structure

```
Project_Hangman/
├── hangman.c
├── README.md
├── screenshots/
└── docs/
    └── Project_Hangman_Documentation.docx
```
