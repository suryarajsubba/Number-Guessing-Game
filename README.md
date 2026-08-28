# 🎯 Number Guessing Game

A simple number guessing game written in C.

## How it works

The computer generates a random number between **1 and 100**.

The player keeps guessing until they find the correct number.

After every incorrect guess, the program gives a hint:

* **Higher number please** → the guess was too low.
* **Lower number please** → the guess was too high.

The program also counts how many attempts the player needed.

## Concepts used

* Variables
* `if-else`
* `do-while` loop
* `scanf()` and `printf()`
* Random number generation
* `rand()`
* `srand()`
* `time()`
* Basic C programming

## How to run

Compile the program using a C compiler:

```bash
gcc number_guessing_game.c -o number_guessing_game
```

Then run it:

```bash
./number_guessing_game
```

## Author

Surya Raj Subba
