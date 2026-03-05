# CS50 Plurality Voting Program

## Overview

This project implements a simple **plurality voting system** in C. The program allows a group of voters to vote for a candidate, and the candidate with the highest number of votes wins.

The goal of this assignment was to practice working with **arrays, structs, loops, and functions** while reinforcing how programs can process user input and track results.

## How the Program Works

1. Candidates are passed into the program as **command line arguments**.
2. Each candidate is stored in a `struct` containing:

   * the candidate's **name**
   * their **vote count**
3. The program then asks for the **number of voters**.
4. Each voter enters the name of the candidate they wish to vote for.
5. The program checks whether the vote is valid and updates the candidate's vote total.
6. After all votes are collected, the program determines which candidate received the **highest number of votes** and prints the winner.

If multiple candidates have the same highest vote total, the program prints **all winners**, handling ties correctly.

## Example

```
./plurality Alice Bob Charlie

Number of voters: 4
Vote: Alice
Vote: Bob
Vote: Alice
Vote: Charlie

Alice
```

In this case, Alice receives the most votes and is declared the winner.

## Concepts Practiced

This exercise reinforced several important programming concepts:

* Working with **arrays of structs**
* Iterating through arrays using **loops**
* Comparing strings using `strcmp()`
* Updating values stored inside a struct
* Separating program logic into **functions**

## Program Structure

The program uses two main functions:

**`vote(string name)`**
Checks whether a vote matches a valid candidate. If a match is found, that candidate's vote count is increased.

**`print_winner()`**
Finds the highest vote count among candidates and prints the name of the candidate(s) with that number of votes.

## Notes

This program was written as part of **Harvard's CS50 – Problem Set: Plurality**.

The assignment focuses on understanding how data structures and loops can be used to simulate real-world processes like elections.

## Author

Kingsley John
Data Science Student
