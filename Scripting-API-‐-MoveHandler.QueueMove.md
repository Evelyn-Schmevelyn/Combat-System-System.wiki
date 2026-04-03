# [MoveHandler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler).QueueMove
### Declaration 
public void **QueueMove**(_[MovesetExtender](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MovesetExtender)_ **moveset**, _int_ **moveIndex**)

### Parameters
>`moveset` - The [MovesetExtender](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MovesetExtender) of the move being queued.

>`moveIndex` - The index of the move being queued in the [Moveset](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-Moveset)'s "Moves" list.

### Description

Queues a move to be played once there isn't a currentMove playing.

If the move is in the queue for a number of FixedUpdate frames longer than the _moveQueueDuration, it gets removed from the queue

moveset and moveIndex are used in place of a MoveData in order to be able to find the moveset's connected ColliderDictionary etc.