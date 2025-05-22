# Context
**Welcome to the documentation for the Modular Puzzle Framework plugin.**<br/>

This guide provides detailed explanations of each feature introduced by the framework. Every section includes:

* A description of the feature

* An explanation of how it works

* Instructions on how to use it in puzzle development

* Practical example use cases

Whether you're a beginner or an experienced developer, this documentation will help you make the most of the **Modular Puzzle Framework** in Unreal Engine 5.

>💡 **A more detailed description of all of the framework's core features can be found on the pages to the right**

# Basic Overview

**Getting Started with the Modular Puzzle Framework (MPF)**<br/>

Once the Modular Puzzle Framework (MPF) is installed, you’ll have access to a collection of modular components and example actors that can be used to create your own puzzles. To begin using the framework, navigate to the `EUWs` folder of the plugin, right-click on `Puzzle Framework Editor` and select **Run Editor Utility Widget**. <br/>

> ⚠️ **Sometimes Unreal Engine does not display plugin folders by default. If you encounter this issue, open the Content Browser, click the Settings button in the top-right corner, and ensure that the checkbox next to "Show Plugin Content" is ticked.**

When opened, the utility displays several key elements:

* **[Add Manager](https://github.com/TygoDev/MPFDev/wiki/Framework-Development-UI-(Editor-Utility-Widgets)#add-manager)** button

* **[Add Element](https://github.com/TygoDev/MPFDev/wiki/Framework-Development-UI-(Editor-Utility-Widgets)#add-element)** button

* **Details Panel**, featuring a dropdown labeled **Puzzle Manager to Edit** and a list of current puzzle elements

* A **[Modify an Element](https://github.com/TygoDev/MPFDev/wiki/Framework-Development-UI-(Editor-Utility-Widgets)#modify-element)** button

![image](https://github.com/user-attachments/assets/91a6fcfe-6d0c-4c35-a80c-296d1d7f3321)<br/>
_Blank **PuzzleFramework** Editor Utility Widget_

## Puzzle Managers
Every puzzle requires a **[manager](https://github.com/TygoDev/MPFDev/wiki/Puzzle-Managers)** — an actor responsible for overseeing the puzzle’s core logic and functionality.

To work with a manager you either:

* Select an existing manager from the **Puzzle Manager to Edit** dropdown<br/>
* Add a new **manager** using the **[Add Manager](https://github.com/TygoDev/MPFDev/wiki/Framework-Development-UI-(Editor-Utility-Widgets)#add-manager)** button.

Clicking **[Add Manager](https://github.com/TygoDev/MPFDev/wiki/Framework-Development-UI-(Editor-Utility-Widgets)#add-manager)** opens a window where you can:

* Choose an existing manager from your project (e.g., `PM_SequencePuzzle`)

* Create a new custom manager, either:

  * By adding it directly to the game world, or

  * By creating it in your project files for later use

* Optionally, rename the manager to something more descriptive (e.g., `Room1Sequence`)

![image](https://github.com/user-attachments/assets/1864999b-006c-4f4a-a6b4-a985f2fc0787)<br/>
_Blank **Add Manager** pop-up window_

> **Note**: Managers added through the EUW will be organized under a folder named Puzzles in the World Outliner.

**Important**: Do not modify the example managers directly, as changes will affect all instances of that manager. Instead, if you wish to change how an example actor works, duplicate the manager in your Content Browser and modify the copy. This duplicate will also be selectable via the **Add Existing Manager** option.

## Adding Puzzle Elements

With a manager in place, you can add puzzle elements using the **[Add Element](https://github.com/TygoDev/MPFDev/wiki/Framework-Development-UI-(Editor-Utility-Widgets)#add-element)** button. You have two options:

* Select an existing puzzle element actor from your project

* Create a custom puzzle element

When creating custom elements, you can choose between two types:

* **[Dispatcher](https://github.com/TygoDev/MPFDev/wiki/Puzzle-Elements#element-types)** – sends events to listeners

* **[Listener](https://github.com/TygoDev/MPFDev/wiki/Puzzle-Elements#element-types)** – responds to dispatchers

These roles allow for inter-element communication, even across different managers.

![image](https://github.com/user-attachments/assets/962151eb-a628-4b4a-aed6-92fbf0700393)<br/>
_Blank **Add Element** pop-up window_

> **Note**: Just like managers, elements added through the EUW will be organized under a folder named Puzzles in the World Outliner.

## Modifying Elements

To edit an element’s properties, use the **[Modify Element](https://github.com/TygoDev/MPFDev/wiki/Framework-Development-UI-(Editor-Utility-Widgets)#modify-element)** button:

* Select the in-world element to edit

* Change editable variables directly

* If the element is a [Listener](https://github.com/TygoDev/MPFDev/wiki/Puzzle-Elements#element-types), you can link it to one or more [Dispatchers](https://github.com/TygoDev/MPFDev/wiki/Puzzle-Elements#element-types)

  * All linked [dispatchers ](https://github.com/TygoDev/MPFDev/wiki/Puzzle-Elements#element-types)must be active for the [listener ](https://github.com/TygoDev/MPFDev/wiki/Puzzle-Elements#element-types)to activate

![image](https://github.com/user-attachments/assets/6f96d111-62f0-4f89-9315-5094eba56a9f)<br/>
_**Modify an Element** pop-up window with example element "PE_MovingPlatform" and it's editable variables_

## Puzzle Completion Logic

Puzzle completion is determined by your own logic. By default:

* The manager fires an event named `OnPuzzleSolved` when **all associated elements are active**

### Customizing Puzzle Behaviour

If your puzzle should **not** be considered complete when all elements are active, or if you want to change what happens when a puzzle is solved:

* Add the `OnPuzzleSolved` event to your custom manager's Event Graph and add functionality to it to change what happens when the puzzle is solved

* Add the `CheckPuzzleCompletion` event to your custom manager's Event Graph and add functionality to it to change the conditions for puzzle completion (call `OnPuzzleSolved` when the conditions are met)
