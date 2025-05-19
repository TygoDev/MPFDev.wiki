## Editor Utility Widgets (EUWs)

The Modular Puzzle Framework (MPF) includes **four Editor Utility Widgets** (EUWs) that allow you to create and manage puzzles in a modular way. Each widget serves a specific purpose in the puzzle development workflow:

- **Puzzle Framework Editor**  
  Displays the currently selected puzzle manager and its attached elements.

- **Add Manager**  
  Allows you to add a new puzzle manager to the project — either by selecting an existing one or creating a new custom manager.

- **Add Element**  
  Used to add puzzle elements to the selected manager, choosing from existing element types or creating a custom one.

- **Modify Element**  
  Enables you to configure an existing element in the world, including setting exposed editable variables and assigning dispatchers (if the element is a listener).

---

This page will walk you through each of these tools and explain how to use them effectively in your puzzle design workflow.


![image](https://github.com/user-attachments/assets/fb242497-444a-4f2e-861b-10f117300a07)
_Overview of all the different EUWs in MPF_

<br/>

## Puzzle Framework Editor

The **Puzzle Framework Editor** is the main Editor Utility Widget (EUW) you need to launch to start working with the Modular Puzzle Framework (MPF).

To open it:

1. Navigate to the plugin’s `EUWs` folder.
2. Right-click on `Puzzle Framework Editor`.
3. Select **Run Editor Utility Widget**.

Once launched, this tool provides access to all other core puzzle management widgets and functionality.

---

#### Available Interface Elements

Within the Puzzle Framework Editor, you will see:

- **Add Manager**  
  Opens a window to add a puzzle manager (either existing or custom).

- **Add Element**  
  Adds a puzzle element to the currently selected manager.  
  > _Note: This button is **disabled** until a manager is selected._

- **Modify an Element**  
  Allows you to edit variables and dispatcher assignments for a selected puzzle element in the world.

- **Details Panel**  
  Located in the centre:
  - **Puzzle Manager to Edit**: A dropdown that lists all puzzle managers present in the current level.
  - **Puzzle Elements**: A list that updates based on the selected manager, with dropdowns for each attached element.

![image](https://github.com/user-attachments/assets/5adf4233-0602-496a-a64f-0fd576417c37)<br/>
_Empty **Puzzle Framework Editor**_

---

#### Workflow

To use this widget effectively:

1. **Select a Puzzle Manager**  
   Use the `Puzzle Manager to Edit` dropdown to choose a manager from the level.  
   If no manager exists yet, use the **Add Manager** button to create or add one.

2. **Add Elements**  
   Once a manager is selected, the **Add Element** button becomes available.  
   Use this to populate the manager with puzzle elements from existing assets or by creating new ones.

![image](https://github.com/user-attachments/assets/6735fcc0-91cb-47ad-8a76-2db918e0dbe6)<br/>
_Example of used **Puzzle Framework Editor**_


This editor serves as the central hub for building and managing your puzzles in a modular way.

<br/>

## Add Manager

Clicking the **Add Manager** button in the Puzzle Framework Editor opens the **Manager Creator** Editor Utility Widget. This tool allows you to either:

- Add an **existing manager** from your project files to the current level, or  
- Create a **new custom puzzle manager**.

---

#### Creating or Adding a Manager

- **Existing Manager**  
  Select an existing manager from your project files. This will be added directly to the current level.  
  > _Note: When selecting an existing manager, the "Add to World" checkbox is disabled because the manager must be placed in the level._

- **Custom Manager**  
  Choose to create a completely new manager based on the base manager class.
  
  - **Add to World** (checkbox):  
    If enabled, the newly created custom manager will be automatically placed in the current level.  
    If disabled, the manager will only be saved to your project files for use later.

  - **Rename** (checkbox):  
    Enables a text box where you can rename the manager as it appears **in the level** (this does not rename the asset in your project files).  
    This is useful for differentiating between instances of similar managers in different puzzle setups.

---

#### Final Options

- **Save**  
  Commits your selections:
  - Creates a new manager if specified.
  - Adds it to your project files and/or places it in the level depending on your settings.

- **Cancel**  
  Closes the Manager Creator without saving any changes.

![image](https://github.com/user-attachments/assets/f7e9ef29-3656-4aeb-af56-41699d07064c)<br/>
_Empty **Manager Creator**_

---

This widget helps streamline the process of building your puzzle structure by quickly creating or placing managers in your project.

<br/>

## Add Element

Clicking the **Add Element** button in the Puzzle Framework Editor opens the **Element Creator** Editor Utility Widget. This tool allows you to:

- Add an **existing puzzle element** from your project files to the currently selected manager, or  
- Create a **new custom puzzle element** and automatically attach it to the selected manager in the level.

> You must have a manager selected in the **Puzzle Manager to Edit** dropdown before you can add elements. The **Add Element** button will be disabled otherwise.

---

#### Adding or Creating an Element

- **Existing Element**  
  Select an element asset already created in your project files. This element will be placed in the level and attached to the currently selected manager.

- **Custom Element**  
  Choose to create a new custom puzzle element.

  - **Element Type** (dropdown):  
    Choose whether the element should be a **Listener** or **Dispatcher**.  
    This determines how the element interacts with other elements during puzzle execution:
    - **Listener**: Waits for all dispatchers it listens to become active before activating itself.
    - **Dispatcher**: Sends activation signals to any listeners it's assigned to.

---

#### Final Options

- **Rename** (checkbox):  
  Enables a text box where you can rename the element as it appears in the level (does not change the source asset name).  
  This helps distinguish between similar elements in different parts of your puzzle.

- **Save**  
  Commits your changes:
  - Creates the custom element (if selected),
  - Adds it to your project files,
  - Places it in the level, and
  - Attaches it to the selected manager.

- **Cancel**  
  Closes the window and discards any changes.

![image](https://github.com/user-attachments/assets/6aa4e4c6-02c8-4f26-b15d-8438f95fe5d5)<br/>
_Empty **Element Creator**_

---

This widget simplifies the process of building your puzzle by letting you modularly place and configure elements directly from the editor.

<br/>

## Modify Element

The **Modify Element** button opens the **Element Modifier** Editor Utility Widget, which operates independently from the main Puzzle Framework Editor. This tool allows you to configure individual puzzle elements that are already placed in your level.

---

#### Selecting an Element

When opened, the widget prompts you to select an element from the current level. Once selected, its editable settings will appear.

---

#### Listener Elements

If the selected element is a **Listener**, you will be able to modify its list of **Dispatchers**.

- Only elements of type **Dispatcher** that are already placed in the level can be assigned.
- A listener will only activate when **all** of its assigned dispatchers are active.
- The dispatchers list is hidden for elements that are not listeners.

---

#### Editable Variables

Any variable placed under the **"Editable"** category in the element’s Blueprint will be shown in this widget. This allows you to expose and adjust specific variables directly in the editor without modifying the Blueprint.

Use this to tweak behaviour such as activation delay, required conditions, or visual/audio feedback specific to each instance of a puzzle element.

---

#### Final Options

- **Save**  
  Applies any changes made to the element and closes the widget.

- **Cancel**  
  Closes the widget without saving any changes.

![image](https://github.com/user-attachments/assets/50598127-7267-4ec3-9ddf-f428f0844be0)<br/>
_Empty **Element Modifier**_

![image](https://github.com/user-attachments/assets/6debdbf6-4972-42d1-9953-6fe448e8e8fa)<br/>
_**Element Modifier** with the example element PE_MovingPlatform selected_

---

This tool provides a quick and efficient way to adjust individual element behaviours and relationships after they’ve been added to the world, without needing to manually edit the Blueprint each time.