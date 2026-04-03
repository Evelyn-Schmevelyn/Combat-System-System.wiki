# Move Handler
### Type - Mono Behaviour
The component that handles the usage of Moves by an actor.

It requires an [Animation Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-AnimationHandler) and a [Hit Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-HitHandler) to function.

***

### Serialized Properties
`_movesetExtenders` | The list of [Moveset Extenders](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MovesetExtender) from which it can use moves. (Private)

`_moveQueueDuration` | The max length of time (in FixedUpdate frames) that a queued move will wait before being discarded. (Private)

`_animationHandler` | The connected [Animation Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-AnimationHandler). (Private)

### Public Properties
`animationHandler` | Returns _animationHandler, the [Animation Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-AnimationHandler) connected to this component. (Read Only)

`currentMove` | The [Move Data](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveData) of the currently active move (if any). (Read Only)

`currentMoveActiveState` | The state (Base, Hold, HoldEnd) that the currently (or previously) active move is in. (Read Only)

`currentMoveAnimationFrame` | The frame in the animation that the currently active move is in. (Read Only)

`currentMovesetExtender` | The [Moveset Extender](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MovesetExtender) that the current move (if any) is connected to. (Read Only)

`hitHandler` | The [Hit Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-HitHandler) connected to this component. (Read Only)

`movesetExtenders` | Returns _movesetExtenders. (Read Only)

### Public Methods
[`QueueMove`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler.QueueMove) | Queues a move to be played the next actionable frame.

`ClearQueue` | Clears the queue of moves waiting to be played.

[`StopMove`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler.StopMove) | Stops the currently active move.

`EndHold` | Moves a holdable move into its HoldEnd state.

[`SetInactionable`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler.SetInactionable) | Sets the Move Handler to not be able to start a new move for a set duration.

[`GetParentMovesetAndIndex`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler.GetParentMovesetAndIndex) | Use to search for the connected movesetExtenders for the first apperance of the MoveData, outing the reference and index.

[`GetActiveBlocks`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler.GetActiveBlocks) | Returns all active BlockingData in the current move.