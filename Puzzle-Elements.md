## Description

Every puzzle created with the Modular Puzzle Framework (MPF) is composed of one or more **puzzle elements**.  
A puzzle element in MPF is responsible for the following:

- Acting as the **player-facing input or interaction point**
- Reporting its **active state** to the attached puzzle manager
- Optionally **interacting with other elements** to handle logic that does not involve the manager directly

The framework includes a **base Puzzle Element** class that provides default logic shared by all puzzle elements.  
This base version is not designed for direct use, as it does not handle player input. Instead, refer to the provided **example elements**, which demonstrate how to implement player interaction in their respective Event Graphs.

---

### Element Types

Each puzzle element can be one of two types:

- **Dispatcher**  
  Dispatchers can broadcast their active state to a list of listeners. They are typically activated through player input or other gameplay events.

- **Listener**  
  Listeners monitor one or more dispatchers. A listener becomes active only when **all** of its associated dispatchers are active.

These types enable inter-element communication, allowing for more complex puzzle logic that operates independently of the puzzle manager.

---

This page will walk you through everything related to the **base puzzle element**, and guide you on how to create, customise, and implement your own puzzle elements within your projects.

## Functions
> **Tip:**  
> If you want to **keep the base functionality** from a function on the master actor, right-click the function's node and choose  
> **"Add Call to Parent Function"**

### `Activate`

This is the primary function called when attempting to activate a puzzle element.

It should only be triggered when specific conditions are met within the element's **Event Graph**.  
For example, in the `PE_PressurePlate` example element, `Activate` is called when the player overlaps with the pressure plate’s hitbox.

---

#### Default Behaviour

When called, `Activate` performs the following steps:

1. Calls `CanActivate` to determine whether the element is allowed to activate
2. If `CanActivate` returns `true`, calls `OnActivated` to handle activation logic
3. Notifies the attached puzzle manager by calling `CheckPuzzleCompletion`

---

#### Customisation

You **can** override this function, but it is **not recommended** unless necessary.  
If you choose to override it:

- Be sure to call the **parent implementation** (`Call to Parent Function`) to preserve the original logic flow  
  This ensures that `CanActivate`, `OnActivated`, and `CheckPuzzleCompletion` are still called.

> For most use cases, it's better to customise the behaviour in `CanActivate` or `OnActivated` rather than modifying `Activate` directly.

<br/>

### `Deactivate`

This is the primary function called when attempting to **deactivate** a puzzle element.

Like `Activate`, it should be called only when appropriate conditions are met in the element’s **Event Graph**.  
For example, this might occur when a player steps off a pressure plate, or when an interaction is reversed.

---

#### Default Behaviour

When called, `Deactivate` performs the following steps:

1. Calls `CanDeactivate` to check whether the element is allowed to deactivate
2. If `CanDeactivate` returns `true`, calls `OnDeactivated` to handle deactivation logic
3. Notifies the attached puzzle manager by calling `CheckPuzzleCompletion`

---

#### Customisation

You **can** override this function in your custom elements, but it is **not recommended** in most cases.  
If you choose to override it:

- You **should** call the **parent function** (`Call to Parent Function`) to preserve core behaviour  
  This ensures that `CanDeactivate`, `OnDeactivated`, and `CheckPuzzleCompletion` are still executed.

> For typical use cases, it is strongly recommended to place your custom logic in `CanDeactivate` or `OnDeactivated` rather than modifying `Deactivate` directly.

<br/>

### `GetActiveState`

A simple getter function used to retrieve the current value of the element’s `IsActive` state.

This is intended to be called **from outside the puzzle element**, such as by other systems, managers, or Blueprints that need to check whether the element is currently active.

---

#### Default Behaviour

Returns a `boolean` indicating whether the puzzle element is **active** (`true`) or **inactive** (`false`).

---

#### Customisation

This function **should not be customised**.  
Its purpose is to expose a consistent and reliable way to access the element’s active state, and there is no typical need to change or extend its behaviour.

<br/>

### `OnActivated`

This function handles all logic that should occur when a puzzle element is **activated**.

---

#### Default Behaviour

By default, `OnActivated` performs logic based on the element’s **type**:

- **Listener**:  
  Sets `IsActive` to `true`.

- **Dispatcher**:  
  Sets `IsActive` to `true` and loops through the dispatcher’s list of listeners and calls `Activate` on each one.

After this type-specific behaviour, it calls `OnElementActiveStateChanged` on the attached puzzle manager to report the activation state change.

---

#### Customisation

You can override this function to define custom behaviour upon activation.  
However, it is **strongly recommended** to call the **parent implementation** (`Call to Parent Function`) before adding your own logic. This preserves:

- Listener and dispatcher behaviour
- Notification to the manager about the state change

> If your custom logic requires altering the default activation behaviour (e.g., only activating some listeners), you may override the function **without calling the parent**, but you must ensure `OnElementActiveStateChanged` is called manually to keep the manager updated.

<br/>

### `OnDeactivated`

This function handles all logic that should occur when a puzzle element is **deactivated**.

---

#### Default Behaviour

The default behaviour depends on the element’s **type**:

- **Listener**:  
  Sets `IsActive` to `false`.

- **Dispatcher**:  
  Sets `IsActive` to `false` and loops through the dispatcher’s list of listeners and calls `Deactivate` on each one.

After performing the relevant logic, it calls `OnElementActiveStateChanged` on the attached puzzle manager to report the deactivation.

---

#### Customisation

You can override this function to implement custom deactivation behaviour.  
If you do, it is **strongly recommended** to call the **parent implementation** (`Call to Parent Function`) first. This ensures:

- Proper behaviour for listener and dispatcher elements
- The manager is updated about the element’s state change

> If your custom logic replaces the default behaviour entirely (e.g., selectively deactivating listeners), be sure to call `OnElementActiveStateChanged` manually to maintain manager synchronization.

<br/>

### `CanActivate`

This function is called immediately after `Activate`, and determines whether the puzzle element is **allowed to activate**.

---

#### Default Behaviour

The result depends on the element’s **type**:

- **Dispatcher**:  
  Always returns `true` by default. Dispatchers are free to activate when triggered.

- **Listener**:  
  Returns `true` **only if all associated dispatchers are active**.  
  If any dispatcher is inactive, `CanActivate` returns `false`, preventing the element from activating.

If `CanActivate` returns `false`, the `OnActivated` function is **not** called, and the element's active state remains `false`.

---

#### Customisation

You can override this function in your custom element.  
If you wish to keep the **default listener logic** (requiring all dispatchers to be active), it is recommended to include a **call to the parent function** (`Call to Parent Function`) and build your additional logic around it.

> Customising `CanActivate` is a clean way to introduce more complex activation conditions without altering the rest of the activation flow.

<br/>

### `CanDeactivate`

This function is called immediately after `Deactivate` and determines whether the puzzle element is **allowed to deactivate**.

---

#### Default Behaviour

The behaviour depends on the element’s **type**:

- **Dispatcher**:  
  Returns `true` by default. Dispatchers can always deactivate unless custom logic is added.

- **Listener**:  
  Loops through its list of attached dispatchers.  
  It returns `true` **only if at least one of its dispatchers is inactive**.  
  If all dispatchers are still active, the listener cannot be deactivated.

---

#### Customisation

You can override this function to define specific conditions under which your element is allowed to deactivate.

> For example, you might prevent deactivation while a cinematic is playing or require that a secondary puzzle condition be met.

If you want to **preserve the default listener logic**, remember to include a **call to the parent function** (`Call to Parent Function`) when overriding.

> Like `CanActivate`, `CanDeactivate` is a clean and reliable place to introduce additional rules without altering the core deactivation flow.

## Variables

### `bIsActive`
A `boolean` indicating the current **active state** of the puzzle element.  
Set to `true` when the element is considered activated.

---

### `PuzzleManager`
A reference to the **puzzle manager** this element is attached to.  
Used for calling functions such as `CheckPuzzleCompletion` and notifying the manager of state changes.

---

### `ElementType`
Defines the **type of puzzle element**.  
Can be set to either:
- `Dispatcher`
- `Listener`  
This affects how the element interacts with others and how activation/deactivation is handled.

---

### `Listeners`
An array of **listener elements**, used only when this element is a **dispatcher**.  
When this element activates or deactivates, it affects each listener in this list.

---

### `Dispatchers`
An array of **dispatcher elements**, used only when this element is a **listener**.  
All dispatchers in this list must be active in order for the listener to activate.

---

### `AllDispatchersActive`
A temporary `boolean` used in the `CanActivate` function (for listeners only).  
Set to `true` only if **all dispatchers in the list are active**, and used to determine whether the listener is allowed to activate.
