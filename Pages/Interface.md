# Unity Basics

## The Interface

Unity's interface is completely modular. It's comprised of a tiled layout, where each tile can have multiple tabs. The overall layout if tiles is customisable and most elements (apart from the toolbar) can be rearranged into any tile. Below is a short description of the most important UI elements. Further elements are available in the Window menu. More detailed documentation about any items not covered in this document can be found in the official Unity documentation.


### The Toolbar

![Unity Basics - The Toolbar](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Toolbar.jpg)

The toolbar provides some of the most important tools used within the editor. This is the only UI element that cannot be rearranged. The elements are described in the following table:

| Controls | Description |
|------|------|
| ![Toolbar 1](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Toolbar001.jpg "Toolbar 001") | The **hand** tool allows you to pan around the scene. The **Move**, **Rotate**, **Scale**, **Rect**, and **Combo** Tools allow you to edit GameObjects in the scene. Each corresponding tool will also display a Gizmo on the selected GameObject in the scene. |
| ![Toolbar 2](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Toolbar002.jpg "Toolbar 002") | The first button toggles between **Center** and **Pivot** mode for the transform tools. The **Center** mode places the transform gizmo at the geometrical centre of all selected GameObjects and their children, the **Pivot** mode places it at the pivot point of the currently selected GameObject. |
| ![Toolbar 3](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Toolbar003.jpg "Toolbar 003") | **Play**, **Pause**, and **Step** buttons. Most changes made during the game is running are not saved, and will be discared as soon as you stop the game.  |
| ![Toolbar 4](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Toolbar004.jpg "Toolbar 004") | You can safely ignore the first two buttons. The *Account** button can be used to manage your Unity account. The **Layers** button shows a list of all layers and a button to edit them. The **Layout** button can be used to change change the editors UI layout and to save new layout. |


### The Hierarchy Window

![Unity Basics - The Hierarchy Window](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Hierarchy.jpg)

The hierarchy window shows every GameObject in the current Scene in a tree-like structure. The **Plus** button at the top of the window provides a menu to add new GameObjects to the scene, which will be appended to the end of the list. The list can be reorganised by dragging and dropping items within the list. Items can be dragged onto other elements to assign them as children. Unity uses a parent-child relationship between GameObjects. Every GO has a single parent (the scene itself is the parent for the top-most GameObjects in the hierarchy), and can have multiple (zero or more) children. This means you can nest children within children. An example of such a parent-child relationship can be seen in the image above. This parent-child relationship has implications on every GameObjects Transform, more information on this can be found in the sections about Transforms [Transforms](GameObjects.md#Transform)

The column on the left of the hierarchy provides button to toggle the visibility and pickability of GameObjects in the Scene.


### The Scene Window

![Unity Basics - The Scene Window](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Scene.jpg)

The Scene view provides a window into the world you are creating. You can use your mouse to interact with this window. Left mouse button can be used to select GameObjets in the scene. The Right and Middle mouse buttons can be used to rotate and move the view within the scene. You can also interact with GameObjects in the scene using the tools in the toolbar. The gizmos described earlier can be seen and interacted with in this window.

The top menu bar of the Scene Window allows you to change the draw mode, toggle between 2D and 3D view, allows you to enable and disable different gizmos in the scene, and a few other more or less useful tools. A more detailed description about the different tools can be found in the official Unity documentation [here](https://docs.unity3d.com/Manual/UsingTheSceneView.html).


### The Game Window

![Unity Basics - The Game Window](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Game.jpg)

The Game view shows your rendered game from the perspective of the cameras in your scene. It's a representation of the final application. If you have multiple cameras, you can set each of them to be shown on a different display. There's a dropdown menu at the top left that lets you chose which display to show in the window. Additionally you can change the aspect ratio and scale of the view. The top right menu allows you to set the window to maximise when you press play, mute the audio, show some stats and change the visibility of the scenes gizmos. The stats can be very helpful when troubleshooting and optimising your application. More information can be found in the official Unity documentation [here](https://docs.unity3d.com/Manual/GameView.html).


### The Asset Store

![Unity Basics - The Asset Store](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/AssetStore.jpg)

You can find a lot of very useful add-ons for the editor in the asset store. Some examples can be found in the Asset section of this document [here](Assets.md)


### The Inspector Window

![Unity Basics - The Inspector Window](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Inspector.jpg)

Every GameObject has multiple components. The inspector window shows detailed information about the components of the currently selected GameObject and allows you to edit them. You can also add and remove components here. More detailed information about this can be found in the GameObject section of this document ([GameObjects](GameObjects.md)), as well as the official Unity documentation [here](https://docs.unity3d.com/Manual/UsingTheInspector.html).


### The Project Window

![Unity Basics - The Project Window](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Project.jpg)

The project window shows all the files in your Assets and Packages folders. Any time you create a new script, material, shader, or any other asset, it will be created in the Asset folder. The same is true for any Asset you download from the Asset Store. Packages you download from the Package manager gets stored in the Packages folder. Even though not strictly necessary, it is very important to keep these folders well organised. Best practice is to decide on a folder structure and stick to that. More information can be found in the official Unity documentation [here](https://docs.unity3d.com/Manual/ProjectView.html).


### The Console Window

![Unity Basics - The Console Window](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Console.jpg)

The Console is the standard output for all the scripts running inside the editor. Every GameObject Component is effectively a script in the background and any information, warning or error logging messages will be printed in the console window. It's one of the most important UI elements when it comes to troubleshooting and optimising your application. There's a search bar in the top right, as well as buttons to toggle info, warning and error messages respectively.

| Button | Description |
|--------|-------------|
| **Clear** | Clears the console window. |
| **Collapse** | Groups all identical logging statements into single lines. |
| **Clear on Play** | Clears the console window when you press play. |
| **Clear on Build** | Clears the console window when you build the application. |
| **Error Pause** | Pauses the Editor when an error occurs. This is very useful to find the cause of an error. |
| **Editor dropdown** | Change the logging level. |

More information can be found in the official Unity documentation [here](https://docs.unity3d.com/Manual/Console.html).
