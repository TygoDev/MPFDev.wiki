## Description
Every puzzle created with the Modular Puzzle Framework (MPF) requires a **manager** to control its core functionality. A puzzle manager in MPF is responsible for:

* Defining the **conditions for puzzle completion**

* Handling **what happens when the puzzle is solved**

The framework includes a **master Puzzle Manager** object that provides default logic for simple puzzles and that every manager is based on. You can either use this base version or extend it to create your own custom puzzle managers with specialized behaviour.

This page will walk you through everything related to the base puzzle manager and guide you on how to create, customize, and implement your own puzzle managers in your projects.

## Functions
### `CheckPuzzleCompletion`

This function is called by a **puzzle element** in the manager's `PuzzleElements` array whenever its **active state** is set to `true`.  
By default, the base (master) puzzle manager checks whether **all elements** in the array are active. If so, it triggers the `OnPuzzleSolved` event.

---

#### Customization

To override this logic in a **custom manager**:

1. Open your custom manager’s **Event Graph**
2. Add the `CheckPuzzleCompletion` **event**
3. Extend the functionality from its **execution pin**

> **Important:**  
> In order for `OnPuzzleSolved` to be triggered, your custom logic **must** call the function manually at the end of its execution chain.

> **Tip:**  
> If you want to **keep the base functionality** from the master manager, right-click the `CheckPuzzleCompletion` node and choose  
> **"Add Call to Parent Function"**

### OnPuzzleSolved
### CheckForEmptyElements
### OnElementActivateStateChanged
## Variables
### bIsSolved
### PuzzleElements
### bAllActive