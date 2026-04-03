# [MoveHandler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler).GetParentMovesetAndIndex
### Declaration 
public void **GetParentMovesetAndIndex**(_[MoveData](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveData)_ **move**, _out [MovesetExtender](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MovesetExtender)_ **moveset**, _out int_ **moveIndex**)

### Parameters
>`move` - The [MoveData](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveData) to search for

>`moveset` - The [MovesetExtender](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MovesetExtender) the move belongs to.

>`moveIndex` - The index of the move in the [Moveset](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-Moveset)'s "Moves" list.

### Description

Search for the connected movesetExtenders for the first apperance of the MoveData, outing the reference and index.

It's not too fast, especially with a large moveset, so don't call this every frame.