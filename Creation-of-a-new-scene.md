# How to create a new scene

## Create the scene

Into the `Project` window, right click and select `Create`>`Scene`.

## Set the scene to an XR project

In the `Hierarchy` window, right click. `XR`>`Device-based`>`Room-scale XR Rig`. 

*Note : If you don't have `XR` as a choice, you miss some packages, go check the install wiki page*

## Install the needed components

1. Create a new empty game object (right click > `Create Empty`), and name it something like "Controllers"
2. Move the 2 objects link to the XR controllers as child to this object : from `XR Rig > Camera Offset` to `Controllers`
3. Select both Controllers objects and remove components `XR Interactor Line Visual`, `Line Renderer` and `XR Ray Interactor`
4. Select `XR Rig` object and add to it a `RigidBody` (`Add Component > RigidBody`) and set `use_gravity` to false
5. Create a new empty game object (right click > `Create Empty`), and name it something like "Direction"
6. Add to it script `Inertie (`Add Component > Inertie`)
7. Into `Inertie` properties, drag and drop : 
* `Main Camera` (in `XR Rig`) to `head`
* `XR Rig` to `Cam`
* `XR Rig` to `Player`
* `RightHand Controller` (or `LeftHand controller` if you want to use the left controller) to `Controller`
8. Set properties : 
* `Coef speed`, defining the speed of the player
* `Min angle`, defining the minimum angle of the player for a rotation to begin
* `Coef rotation`, defining the speed of the rotation
* Uncheck the `COMPUTER_CONTROLS` property in order for the script to work in the `headset`
9. *Optional*. Add the script `ComputerControls` to `Direction` and drag and drop `XR Rig` a `Player`

## Create the 3D Environment

Now you must have an VR ready development environment, you can create the game objects you want.