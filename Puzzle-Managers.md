## Description
Every puzzle created with the Modular Puzzle Framework (MPF) requires a **manager** to control its core functionality. A puzzle manager in MPF is responsible for:

* Defining the **conditions for puzzle completion**

* Handling **what happens when the puzzle is solved**

The framework includes a **master Puzzle Manager** object that provides default logic for simple puzzles and that every manager is based on. You can either use this base version or extend it to create your own custom puzzle managers with specialized behaviour.

This page will walk you through everything related to the base puzzle manager and guide you on how to create, customize, and implement your own puzzle managers in your projects.

## Functions
### CheckPuzzleCompletion
A function called by a **puzzle element** in the manager's `PuzzleElements` array when it's active state is set to true to check if the puzzle is solved, by default the master manager checks if all elements are set to active before calling `OnPuzzleSolved`.

**Customisation**
To customise this function in a custom manager add the `CheckPuzzleCompletion` event to the custom manager's Event Graph and add functionality extending from it's execution pin.



### OnPuzzleSolved
### CheckForEmptyElements
### OnElementActivateStateChanged
## Variables
### bIsSolved
### PuzzleElements
### bAllActive