# How it works

Macaq Script is designed to work mainly in two layers.

There is the component layer, which is purely logical. Some components exist purely in this layer and communicate only with other components.

When Macaq wants to affect the scenegraph it does so through Control's. In many cases, these are predefined and created in runtime automatically. The supplied spatialName in many components is there so that the script knows where to add the controls.

The MacaqScriptAppState is responsible for setting up the Controls and the connections to the components. It is currently advisable to only use one MacaqScriptAppState at a time. It is also only possible to have one script per app state. So one script at a time too, at the moment.