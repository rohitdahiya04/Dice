
# 🎲 Python Dice Roller

A simple command-line **Dice Roller Simulator** built with Python. The program allows users to roll multiple dice at once and displays each die using ASCII art. It also calculates and prints the total value of all rolled dice.

## Features

* Roll any number of dice.
* Randomly generates values between **1 and 6**.
* Displays dice faces using Unicode ASCII art.
* Prints multiple dice side by side for better visualization.
* Calculates and displays the sum of all dice rolls.

## How It Works

1. The user specifies how many dice to roll.
2. Random numbers from 1 to 6 are generated using Python's `random` module.
3. Each number is mapped to its corresponding ASCII-art representation using a dictionary.
4. The dice are printed side by side.
5. The program calculates and displays the total of all rolled values.

## Technologies Used

* Python 3
* `random` module
* Dictionaries
* Lists
* Loops
* String formatting

## Example Output

```text
How many dice? :3

┌───────┐┌───────┐┌───────┐
│ ●   ● ││       ││ ●     │
│   ●   ││   ●   ││   ●   │
│ ●   ● ││       ││     ● │
└───────┘└───────┘└───────┘

total: 9
```

## Learning Objectives

This project demonstrates:

* Working with Python dictionaries and lists.
* Generating random values.
* Using nested loops.
* Creating console-based visual output.
* Performing basic aggregation and calculations.

---

