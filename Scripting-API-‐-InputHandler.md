# Input Handler
### Type - Mono Behaviour
The component that recieves inputs and queues the corresponding move on its [Move Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler).

The target for which move to use is the Quickest-to-Start, Most Complex move available.

It starts by checking the moves the current move can cancel into, if relevant. It goes through each of them, choosing the one that starts the earliest. 
- If multiple start at the same time, it will choose the one with the highest number of motion inputs
- If multiple of those have the same input length, it will chose the one highest in the "Cancels Into Moves" list.

If no move is currently playing, it will go through the list of Moveset extenders, using the same logic, using the "Moves" list order as a fallback.

***

### Serialized Properties
`_directionBufferLength` | The number of previous direction inputs to store at once. Used for moves with a motion input, primarily for fighting games. (Private)

`_deadzone` | The minimum magnitude for a direction input to be considered valid. (Private)

`_motionReference` | The InputActionReference for the direction input. (Private)

`_inputsReference` | An Array of InputActionReferences. These correspond to the inputs that, when pressed, will start a move. (Private)

`flipX` | Whether to flip the X direction when calculating input direction.

`flipY` | Whether to flip the Y direction when calculating input direction.

### Public Properties
`flipX` | Whether to flip the X direction when calculating input direction.

`flipY` | Whether to flip the Y direction when calculating input direction.