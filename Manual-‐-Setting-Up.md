# Installation

### From Zip File
1. Extract the folder "CombatSystemSystem" from the Zip file.
2. Drag the extracted folder into your Unity project's "Assets" folder.
3. Create two new Physics Layers named "Hitbox" and "Hurtbox".

# Setting up a character

Setting up a character to work with all aspects of this package is not nessesary. The components work, for the most part, independently from one-another.   As such this section will be split into sub sections for each part. If this is your first time working with this project, I suggest you do them all in order.

### Animation Handler

This is the component that deals with playing the animations of various moves. It works on top of the Animator system, but does not interfere with it. As such, it can be used alongside any Animator system you might want.

To set it up:
1. Create an [Animator](https://docs.unity3d.com/ScriptReference/Animator.html) component on the root of the actor you wish to animate. _`Add Component -> Animation -> Animator`_
2. Create a [Runtime Animator Controller](https://docs.unity3d.com/ScriptReference/RuntimeAnimatorController.html) and assign it to the Animator, or assign one if you already have one. `Assets -> Create -> Animation -> Animator Controller`.
3. Create an [Animation Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-AnimationHandler) component and assign the Animator to it. `Add Component -> Combat System System -> Animation Handler`

This component does nothing on its own. It is here to play and AnimationClips given to it. This can be done through the other components or through your own scripts.

### Move Handler

This is the component that handles the playing of attack animations and the toggling of their hitboxes. Of all the components in the package, this one requires the most additional components to function. As such some of the setup will be brought up in other sections.

For now:
1. Create a [Move Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler) component. `Add Component -> Combat System System -> Move Handler`
2. Attach the [Animation Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-AnimationHandler) component to the Move Handler. 

### Input Handler

This is the component that takes the player's input and starts playing the relevant moves on the [Move Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler).

To set it up:
1. Create a [Input Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-InputHandler) component. `Add Component -> Combat System System -> Input Handler`
> You should place this one the same game object as your Move Handler. If you do not have a Move Handler on the same game object, one will be created.
2. Set up your Unity Input System. You will need a Vector2 axis for motion inputs, and any number of buttons. For more information, see [Setting up the Input System](https://learn.unity.com/course/using-the-input-system-in-unity/tutorial/setting-up-the-input-system?version=2020.1)
3. Assign the Vector2 input reference to the Motion Reference field.
4. Assign the button inputs to the Input Refernce arry field. These will be the buttons that start a move when pressed.

If you don't want to hit anything, just play animations from a set of inputs, you can move to the [Creating an Attack](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Manual-%E2%80%90-Setting-Up#creating-an-attack) section.

### Hit Handler

This is the component that handles taking hits and grabs from attacks.

To set it up:
1. Create a [Hit Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler) component. `Add Component -> Combat System System -> Hit Handler`
> If you created a Move Handler there should be one already.
2. Create some colliders. These will the the hurtboxes for the hit handler.
3. Assign those colliders to the "Stating Colliders" array in the Hit Handler.

Hit Handlers require a [Damage Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler) to function. These are custom Mono Behviours you will have to write, using the base class as a template.

### Moveset Extender

All moves must be stored in movesets, and those movesets require some additional data that can't be stored in Scriptable Objects. As such, the [Moveset Extender](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MovesetExtender) exists to link up that data to the moveset before passing it on to the [Move Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler).

To create one, go to: `Add Component -> Combat System System -> Moveset Extender`

### Collider Dictionary

This is a small utility class that stores a list of colliders that moves can reference.

To set one up:
1. Create a [Collider Dictionary](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-ColliderDictionary) component. `Add Component -> Combat System System -> Collider Dictionary`
2. Create some colliders to act as hitboxes.
3. Create some colliders to act as hurtboxes.
4. Assign these colliders to the Collider Dictionary's "Colliders" array field, making sure to lable their type correctly.
5. If you have a Moveset Extender set up, attach the Collider Dictionary to it.

### Position Dictionary

This is a small utility class that stores a list of positions that moves can reference. Grab attacks use these for a position to teleport the victim to, so that the grab animations line up.

To set one up:
1. Create a [Position Dictionary](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-PositionDictionary) component. `Add Component -> Combat System System -> Position Dictionary`
2. Create some game objects and place them in relevant positions.
4. Assign the Transforms of these game objects to the Position Dictionary's "Transforms" array field.
5. If you have a Moveset Extender set up, attach the Position Dictionary to it.

# Creating an attack