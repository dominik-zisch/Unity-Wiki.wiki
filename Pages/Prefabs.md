# Unity Basics

## Prefabs

Prefabs can be seen as templates for for GameObjects, complete with all their components, properties, values and child GameObjects. They are reusable Assets and reside in the Asset folder. A lot of assets from the asset store provide Prefabs of their components.


### Creating Prefabs

![Unity Basics - Prefabs001](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Prefabs001.gif)

You can create a Prefab simply by dragging a GameObject from the Hierarchy window into the Project Window. Remember to try and stick to a clean and tidy folder convention in your Project folder!


### Instantiating Prefabs

![Unity Basics - Prefabs002](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Prefabs002.gif)

You can instantiate a prefab by dragging it from the Asset folder into the Hierarchy or the Scene window. When dragging into the Hierarchy window, the Prefabs Transform is retained completely, if dragged into the Scene window, the position will be determined by the location you drop it.


### Changing Prefabs

![Unity Basics - Prefabs003](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Prefabs003.gif)

You can open a Prefab by selecting it in the Project window and clicking "Open Prefab" in the Inspector. Alternatively you can double click the Prefab in the Project window. In the example above, we are changing the scale and material of the prefab, and as you can see that changes for every instance of the Prefab in the scene. But note, that changing the position and rotation will not change for every instance, these are exeptions however. Most properties will change when you change the underlying Prefab.


### Unpacking Prefabs

![Unity Basics - Prefabs004](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Prefabs004.gif)

You can sever the link between an instance and the Prefab by unpacking it. If you right click it in the Hierarchy window, you will see an option to "Unpack Prefab". This will leave the GameObject in it's current state, but any changes to the original Prefab won't affect it anymore, as seen in the example above.


### Nested Prefabs

![Unity Basics - Prefabs005](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Prefabs005.gif)

Prefabs can be nested, meanging a Prefab can have another Prefab as one of it's children.


### Unpacking Nested Prefabs

![Unity Basics - Prefabs006](https://github.com/dominik-zisch/Unity-Wiki/blob/main/Resources/Basics/Prefabs006.gif)

There is also an option to "Unpack Prefab Completely", which will effectively unpack the Prefab and any nested Prefab it has as a child.
