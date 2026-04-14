# Setting Up a Move

Just like the component parts required by actors, moves might require a little bit of additional set up, depending on the type. Additionally, this document will reference components from the [Setting Up an Actor](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Manual-%E2%80%90-Setting-Up-an-Actor) page. If you have not set up an actor yet, I suggest you do that first.

## Move Data

[Move Data](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveData) are Scriptable Objects that hold most of the information about a move. This section will go through what each specific part does.  
To create one, go to `Assets -> Create -> Combat System System -> Move Data`

### Move Type

This is basic information about the move.

- `Accessible From Neutral` - When true, this move will be performable from an idle state. If false, it can only be canceled into from other moves. (More on that later.)
- `Is Holdable` - When true, the move will become one who's input can/should be held down. This will change it from having one animation to three: A startup animation, a looping animation, and a wind-down animation.

### Input Data

This is the [Input Data](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-InputData) required to start the move.

- The `Select Input` dropdown will let you select an input from your Global Input Settings. If your desired input is not found here, select custom and enter the input's name into the `Input Name` field. For this to work on your actor, make sure it has an InputHandler with the same input in its `Input Reference` array field.
- The `Motion` array field is a list of motion inputs required to perform the move, performed top to bottom prior to pressing the input in `Input Name`.
> - The left side is the motion direction. The number is the direction in Numpad Notation, and is what the system uses under the hood. The direction in the arrows is the actual direction.
> - `Duration` is the length of time the motion needs to be held before advancing to the next. (Measured in FixedUpdate frames)
> - `Window` is the maximum allowable length of time between the previous input and the current one. (Also measured in FixedUpdate frames)
> - `Is Strict` decides if an an adjacent input is considered valid. i.e. left-up will still be considered valid for an input requiring a left motion.

### Animation Data

This holds the data for the actual animation of the move. If `Is Holdable` is true, you will have three sections here, otherwise there will be just one.
For an easier time tweaking this, use the [Move Data Previewer](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Manual-%E2%80%90-Setting-Up-a-Move#move-data-previewer)

- `Animation` is the AnimationClip the move will play when performed.

- `Hitboxes` is an array of both Hitboxes and Hurtboxes that will activate over the course of move. For this to appear, you must connect an animation.
> - `Collider Dictionary References` is an array of integers referring to the indexes of the colliders associated with this Hitbox/Hurtbox. They will be the same as the Element number in your [Collider Dictionary](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-ColliderDictionary). _(Warning: Activating the same collider on two or more hitboxes that are active at the same time will cause problems. If you need the same collider multiple times, I suggest you duplicate it so that you have two identical colliders rather than using the same one.)_
> - The next slider and inputs are the frames (in Animation time) that the Hitbox/Hurtbox will turn on and off.
> - `Damage Data` is the [DamageData](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageData) for this attack. For more info on it, read the API
> - `Successful Grab Data` is the data used to make a grab attack work. Only use this if you intend to make this attack a grab.
>> - `Attacker Grab Animation` is the AnimationClip played by the user of this move when the grab is successful.
>> - `Victim Grab Animation` is the AnimationClip played by the person getting grabbed when the grab is successful.
>> - `Teleport Position Dictionary Reference` is the index of the transform the victim will teleport to, taken from the attackers [Position Dictionary](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-PositionDictionary).
>> - `Damage Instances` is an array of Damage Data and the frame they occur on (in the Attacker's Animation Time).

- `Projectiles` are still being developed. Ignore for now.

- `Blocks` are a list of blocking frames.
> - The top slider and inputs are the frames (in Animation time) that the block will turn start and end.
> - `Max Coverage Angle` is the angle in degrees that the block covers, starting from the game object's origin and facing towards its Transform.forward
> - `Is Parry` is still in development, but will decide whether these are parry frames or blocking frames.

- `Cancels Into Moves` is a list of moves that this one can cancel into. It consists of a MoveData for the move being canceled into, as well as the duration of time this is possible for.

## Other Parts

### Moveset

This is a list of moves that a [Move Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler) can use.

To create one, go to `Assets -> Create -> Combat System System -> Moveset`

Once you have created one, insert all the moves you want to be performable by its users into the moves section, then connect it to your user's [Moveset Extender](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MovesetExtender).

For more information on them, see the [API](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-Moveset)

# Move Data Previewer

This is a window for scrubbing through your animations to help line up your Hitbox/Hurtbox timings. `Windows -> CombatSystemSystem -> Move Data Previewer`

To start using it, select an actor with a [Move Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler) in your scene, or select one through the object field.  
- The column of the left is the list of moves attached to all of the Move Handler. Select one of them.
- If the selected move is holdable, or has any Successful Grab Data, there will be a dropdown to select which animation you want to scrub through
- If a grab animation is selected, you can input an Animator. This animator will try to play the grab victim's animation.