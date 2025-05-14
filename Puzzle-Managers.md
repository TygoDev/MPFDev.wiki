## Description
Every puzzle created with the Modular Puzzle Framework (MPF) requires a **manager** to control its core functionality. A puzzle manager in MPF is responsible for:

* Defining the **conditions for puzzle completion**

* Handling **what happens when the puzzle is solved**

The framework includes a **master Puzzle Manager** object that provides default logic for simple puzzles and that every manager is based on. You can either use this base version or extend it to create your own custom puzzle managers with specialized behaviour.

This page will walk you through everything related to the base puzzle manager and guide you on how to create, customize, and implement your own puzzle managers in your projects.

## Functions
### CheckPuzzleCompletion
### OnPuzzleSolved
### CheckForEmptyElements
### OnElementActivateStateChanged
## Variables
### bIsSolved
### PuzzleElements
### bAllActive