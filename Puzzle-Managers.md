## Description
Every puzzle created with the Modular Puzzle Framework (MPF) requires a **manager** to control its core functionality. A puzzle manager in MPF is responsible for:

* Defining the **conditions for puzzle completion**

* Handling **what happens when the puzzle is solved**

The framework includes a **master Puzzle Manager** object that provides default logic for simple puzzles and that every manager is based on. You can either use this base version or extend it to create your own custom puzzle managers with specialized behaviour.

This page will walk you through everything related to the base puzzle manager and guide you on how to create, customise, and implement your own puzzle managers in your projects.

## Functions

> **Tip:**  
> If you want to **keep the base functionality** from a function on the master actor, right-click the function's node and choose  
> **"Add Call to Parent Function"**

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

<br/>

### `OnPuzzleSolved`

By default, this function is called when all conditions are met within the `CheckPuzzleCompletion` function.  
The base manager implementation sets the `bIsSolved` boolean to `true` and calls a `Print String` to remind you to override `OnPuzzleSolved` with your own logic.

---

#### Customization

To customise this function:

1. Open your custom manager’s **Event Graph**
2. Add the `OnPuzzleSolved` **event**
3. Extend the logic from its **execution pin** to define what should happen when the puzzle is completed

<br/>

### `CheckForEmptyElements`

This function checks the manager’s `PuzzleElements` array for any `None` (empty) entries and removes them.  
This prevents errors when looping through the list during puzzle evaluation.

---

#### Customization

It is recommended to **leave this function as-is**.  
Customizing it is generally unnecessary and may introduce unexpected behaviour.

<br/>

### `OnElementActivateStateChanged`

This function is called by a puzzle element when its **active state changes**.  
It notifies the manager of the change by providing:

- The element that changed
- The element’s new active state (`true` or `false`)

By default this function simply prints a message to inform the developer about the element and its new state.  
It is primarily intended as a **development aid** and is not used in core logic by default.

---

#### Customization

To use this function in your own logic:

1. Open your custom manager’s **Event Graph**
2. Add the `OnElementActivateStateChanged` **event**
3. Extend from the execution pin to implement custom behaviour (e.g., conditional logic, early puzzle failure, visual feedback, etc.)

## Variables

### `bIsSolved`
A boolean that indicates whether the puzzle has been completed.  
Set to `true` when the puzzle meets its completion conditions (e.g., all elements are active).

---

### `PuzzleElements`
An array containing all puzzle elements associated with this manager.  
These elements make up the full structure of the puzzle and are used in logic such as completion checks.

---

### `bAllActive`
A boolean that indicates whether **all** elements in the `PuzzleElements` array are currently active.  
Useful for determining puzzle state at a glance or during custom logic execution.
