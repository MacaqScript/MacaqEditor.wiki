# Using the Editor

Right click in the "Scripts" folder and select "New", "Other...", "Other / Macaq Script".

The "Macaq" window should now open in the main view.

The first component you should add (if it isn't there already) is a Start component. A script should have only one Start component. Right click in the window and click on the Start component to add it.

You can move it around by pressing and holding on the top bar while dragging the mouse. This does not affect the script in any way, but may be good for organizing the components.

You can add more components by right clicking and selecting them from the menu that appears.

You connect components by clicking on the name of a connection. A line will appear and follow the mouse pointer. Click again on the other connection you would like to connect. A new line will appear, connecting the two connections.

The name of the connections try to be self-explanatory. The ones on the left of the component are "in" connections, while those on the right are "out" connections. In general, they are mirrored, so that when "trigger" is called, the component will do something and then call "onTrigger".

## Properties

In many cases, the properties of a component have to edited for it to do something useful. To edit properties, click the component anywhere but the top bar, and the connections. This will select the component and the properties should be visible in the Properties window. (If the Properties window is missing, go to the top menu, click on Window, IDE Tools and select Properties).

To remove a component, right click on it. A menu will appear which gives you the option of deleting the component.

A lot of the components require the name of the spatial to be supplied. For now, this has to be done manually by typing the name it has in the SceneComposer (it's actual name).

Some (like the Notify component) require a name of a class. This has to be the qualified name.

## Script Explorer

Accompanying the Editor window is also the Script Explorer window. This presents the script in a Node view. It's important to name the components well if you wish to make use of it in more complex scripts.
