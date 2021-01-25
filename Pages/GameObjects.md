# Unity Basics

## GameObjects

The GameObject is the more important concept in the Unity Editor. All objects in your world, e.g. animated characters, lights, trees or audio sources, are GameObjects.

![Unity Interface - GameObjects001](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/GameObjects001.jpg)

By themselves, GameObjects are just empty container with a single component, the Transform (more information on this below). To add functionality to the empty GameObject, you have to add components, e.g. a mesh, collider, light source, or a custom script. A few examples can be seen below.

![Unity Interface - GameObjects-Empty](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/GameObjects-Empty.png)
This is an example of an empty GameObject. As you can see the only component it has is the Transform. You can change the name of the GameObjects at the top of the Inspector, as well as in the hierarchy window. The checkbox next to the name allows you to enable and disable the GameObject. When it is disabled, it is not visible and none of it's scripts (or components) run in the background. If you tick the static checkbox, you tell the editor that this GameObject is a static, rather than a dynamic GameObject. Static GameObjects do not move, so certian properties can be pre-computed in the editor, rather than at runtime. This can increase the applications efficiency. You can use the Tag dropbown menu to asign tags to the GameObjects. These can be used to group unlreated GameObjects together, to add shared functionality to them. You could for example add a "Interactable" tag to objects and implement some functionality that allows you to pick these up in the player controller script.

![Unity Interface - GameObjects-Cube](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/GameObjects-Cube.png)
This example shows a simple cube. Unity comes with a few simple GameObjects that you can easily add to your scenes. These are called primitives and include, but are not limited to a cube, a sphere, a capsule, a cylinder, and a plane. As you can see, the cube has 5 components. The Transform, like every GameObject has. The Mesh Filter and the Mesh Renderer are draw the cube on the screen, the Box Collider allows for other GameObjects to collide with the cube, and the Default-Material defines the material of the cube.

![Unity Interface - GameObjects-Light](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/GameObjects-Light.png)
This Directional Light is one of a few light sources Unity provides. It has the usual Transform as well as a Light component.


### Creating GameObjects

There are 3 ways to create new GameObjects. As seen in the example below, you can click the Plus icon at the top left of the Hierarchy window, or right click inside the Hierarchy window. The third method is in the menu bar (top of the window in Windows and top of the screen in macOS), there is a GameObject menu item.

![Unity Basics - Transform](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/GameObjects-Create001.gif)


### Transform

![Unity Basics - Transform](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Transform001.png)

As mentioned above, every GameObjects first component is the Transform. It's main function is to define the Position, Rotation, and Scale of the GameObject. These three properties are also visible and editable in the Inspector window. Another function of the Transform is to store the parenting state of the GameObject, meaning it stores both a reference to the GameObject's parent, as well as a list to it's children.

Below you'll find a short description of the three main properties of the Transform. Each of these is measured in local space, rather than global space, meaning they are all measured relative to the GameObjects Parents. A small example of the implications of this can be found below the table.

| Property     | Description |
|--------------|-------------|
| **Position** | Position of the GameObject in X, Y, Z coordinates. |
| **Rotation** | Rotation of the Transform around the X, Y, and Z axes, measured in degrees. |
| **Scale**    | Scale of the Transform along X, Y, and Z axes. Value “1” is the original size (size at which the object was imported). |


#### Local vs Global Transform

This example shows a Cube with another Cube as a child. Initially both GameObjects are at the worlds Origin (0, 0, 0). Then we move the child cube a little bit to the left, which changes it's position. We then move the parent Cube, changing it's position, but as you can see the child's position doesn't change. This is because it's position in the editor i always relative to it's parent. The same is true for the rotation and scale as well.

![Unity Basics - Transform](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Transform002.gif)


#### Editing Transforms

The Transform properties can be edited in a few different ways. The example below shows how to use the Transform tools, as described in the Unity UI section of this document **TODO link**, as well as changing the values directly in the Inspector. A very useful tool is the Reset option in the Transform Inspector. It will reset the Position and Rotation to (0,0,0) and the Scale to (1,1,1).

![Unity Basics - Transform](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Transform003.gif)


#### Components

There are 2 ways to add Components to GameObjects:

* The "Component" menu in the menu bar at the top.
* The "Add Component" button at the bottom of the Inspector window.

The following example shows how you can create a Cube from an empty GameObject by adding all the necessary Components to it:

![Unity Basics - Components](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Components001.gif)

##### Editing Component Values

Most components will have properties that can be viewed and edited in the Inspector window. The example below shows a Point Light and it's Inspector window. You can change the type, Range, Color, etc. In the example we are changing the Range, Color, and Intensity.

![Unity Basics - Components](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Components002.gif)
