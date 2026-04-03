# Input Data
### Type - Struct
The parent struct to all the information needed to store the input for a move

It consists of both the buton and the list of motions (if any) required to perform a move.

***

### Serialized Properties
`buttonName` | The name of the InputAction required to perform the move.

`motion` | The InputMotion required to perform the move.

### Public Properties
`buttonName` | The name of the InputAction required to perform the move.

`motion` | The InputMotion required to perform the move.

# Child Classes & Structs
> ## InputMotion
> ### Type - Struct
> The container for the list of DirectionUnits required to perform the move.
> ***
> ### Serialized Properties
> `motionsList` | The list of DirectionUnits required to perform the move.
> ### Public Properties
> `motionsList` | The list of DirectionUnits required to perform the move.

> ## DirectionUnit
> ### Type - Struct
> The container for a single part of an input motion.
> ***
> ### Serialized Properties
> `direction` | The direction in Numpad Notation for the direction.  
> `duration` | The duration in FixedUpdate frames the direction needs to be held down for before being considered valid.  
> `window` | The duration in FixedUpdate frames between this input and the last before it becomes invalid.  
> `strict` | Whether an adjacent input should be considered invalid or not.
> ### Public Properties
> `direction` | The direction in Numpad Notation for the direction.  
> `duration` | The duration in FixedUpdate frames the direction needs to be held down for before being considered valid.  
> `window` | The duration in FixedUpdate frames between this input and the last before it becomes invalid.  
> `strict` | Whether an adjacent input should be considered invalid or not.