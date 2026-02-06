<!---
{
  "id": "1c9d3f84-9e7a-4c3f-9b6a-5e8c2a0b9f21",
  "teaches": "Shell Scripts",
  "depends_on": ["7f50ba23-f5a6-4bc7-887f-ed9247220544"],
  "author": "Stephan Bökelmann",
  "first_used": "2026-02-06",
  "keywords": ["bash", "while", "if", "RANDOM", "game"]
}
--->

# Higher-Lower-Game in BASH

> In this exercise you will learn how to combine **while-loops**, **if-conditions**, and **random numbers** in Bash. Furthermore we will explore how user input can be processed interactively and how state (such as a counter) is maintained across loop iterations.

## Introduction

Interactive shell scripts go one step beyond simple automation: they actively **communicate with the user**. Instead of just executing a fixed sequence of commands, they wait for input, react to decisions, and repeat actions until a certain condition is met. This exercise introduces you to this interactive style of programming by implementing a classic guessing game known as *“Higher - Lower*.

At the heart of this exercise are three fundamental programming concepts that appear in almost every programming language. The first is **randomness**. Bash provides a built-in variable called `$RANDOM`, which generates a pseudo-random integer every time it is accessed. By constraining this number to a specific range, we can let the script “think of” a secret number that the user must guess. This is a simple but powerful idea: programs do not always have to behave deterministically.

The second concept is **conditional execution** using `if`, `elif`, and `else`. Conditions allow a script to choose between different execution paths. In this game, the script compares the user’s guess with the secret number and decides which message to print: *too high*, *too low*, or *exactly right*. Without conditions, such decision-making would be impossible.

The third key concept is **iteration**, implemented using a `while` loop. Loops allow a program to repeat a set of instructions as long as a condition remains true. Here, the game continues running until the correct number is guessed. Each iteration represents one attempt, and the script keeps track of how many guesses the user needed.

Taken together, these concepts demonstrate how shell scripts can maintain internal state, react to external input, and model simple logic flows. Although the game itself is small, the techniques you learn here scale directly to real-world scripts, such as installation wizards, monitoring loops, or interactive maintenance tools on servers.

### Further Readings and Other Sources

- Bash Reference Manual – Shell Builtins: https://www.gnu.org/software/bash/manual/bash.html  
- Mendel Cooper: *Advanced Bash-Scripting Guide*: https://tldp.org/LDP/abs/html/  
- Brian W. Kernighan, Rob Pike: *The Unix Programming Environment*  

## Tasks

### 1. Creating the Script Skeleton

- Navigate to your script directory:
  ```bash
  cd ~/myScripts
  ```

* Create a new script called `guess` and open it with `vim`:

  ```bash
  touch guess
  vim guess
  ```
* Start by adding a proper shebang so the system knows how to execute the script:

  ```bash
  #!/bin/bash
  ```
* Make the script executable:

  ```bash
  chmod +x guess
  ```

At this point, the file is a valid (but empty) Bash program.

---

### 2. Generating a Random Number

* Inside the script, define a variable `secret` that stores a random number between 1 and 30.
* `$RANDOM` produces values between 0 and 32767. To limit the range, we use modulo arithmetic:

  ```bash
  secret=$(($RANDOM % 30 + 1))
  ```
* Also initialize a counter variable to track the number of attempts:

  ```bash
  attempts=0
  ```

This ensures that every time the script is started, a new secret number is chosen.

---

### 3. Reading User Input in a Loop

* We now create a `while` loop that runs indefinitely:

  ```bash
  while true; do
      echo "Guess a number between 1 and 30:"
      read guess
      attempts=$(($attempts + 1))
      # comparison will follow here
  done
  ```
* The loop condition `true` means the loop only stops when we explicitly break out of it.

---

### 4. Comparing the Guess with the Secret Number

* Inside the loop, add an `if` statement to compare `guess` and `secret`:

  ```bash
  if [ "$guess" -lt "$secret" ]; then
      echo "Too low!"
  elif [ "$guess" -gt "$secret" ]; then
      echo "Too high!"
  else
      echo "You are right!"
      echo "You needed $attempts attempts."
      break
  fi
  ```
* The `break` statement immediately exits the loop once the correct number is guessed.

---

### 5. Running the Game

* Save the file and run it:

  ```bash
  ./guess
  ```
* Play the game several times and observe how the number of attempts changes.

---

## Questions

1. Why do we use an infinite `while true` loop instead of a fixed loop?
2. What does the `break` command do in this script?
3. Why do we need `elif` instead of another separate `if`?
4. How does `$RANDOM % 30 + 1` ensure the number is between 1 and 30?

---

## Advice

When writing interactive shell scripts, *clarity is more important than cleverness*. Choose meaningful variable names, print clear instructions for the user, and structure your code so that the control flow is easy to follow. Using `vim` effectively will help you navigate and modify scripts quickly, especially as they grow larger. As you progress, try extending this game by adding input validation, a maximum number of attempts, or a replay option. Exercises like this may look playful, but they train exactly the same skills you need for robust administrative scripts and reliable automation in real Unix environments.
