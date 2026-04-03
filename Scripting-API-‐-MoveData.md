# Move Data
### Type - Scriptable Object
The parent class for all the information needed for a move.

***

### Serialized Properties
`input` | The [InputData](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-InputData) required to perform the move.  

`accessibleFromNeutral` | Whether this move can be started from an idle state. If false, it can only be canceled into.

`canHoldMove` | Whether this move can be held, like a block.

`baseAnimation` | The AnimationData for the move. If `canHoldMove` is true, this is the AnimationData for the startup of the move.

`holdAnimation` | The AnimationData for the main section of the move. Only relevant if `canHoldMove` is true.

`endAnimation` | The AnimationData for the wind-down of the move. Only relevant if `canHoldMove` is true.

### Public Properties
`input` | The [InputData](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-InputData) required to perform the move.  

`accessibleFromNeutral` | Whether this move can be started from an idle state. If false, it can only be canceled into.

`canHoldMove` | Whether this move can be held, like a block.

`baseAnimation` | The AnimationData for the move. If `canHoldMove` is true, this is the AnimationData for the startup of the move.

`holdAnimation` | The AnimationData for the main section of the move. Only relevant if `canHoldMove` is true.

`endAnimation` | The AnimationData for the wind-down of the move. Only relevant if `canHoldMove` is true.

`isGrab` | Returns whether the move has grab data. Do not modify.

# Child Classes & Structs
> ## Animation Data
> ### Type - Struct
> The container for all of the data pertaining to a single animation in a move.
> ***
> ### Properties
> `animation` | The AnimationClip for the animation.  
> `hitboxes` | A list of HitboxData for the hitboxes and hurtboxes this move uses.  
> [In Development] `projectiles` | A list of ProjectileData for the hitboxes and hurtboxes this move uses.  
> `blocks` | A list of BlockingData this move uses.  
> `cancelsIntoMoves` | A list of MoveData that this move can cancel into.
> ### Methods
> `GetStillPossibleCancelabelMoves` | Returns an array of MoveData corresponding to the moves this move can still cancel into from a given frame.  

> ## Hitbox Data
> ### Type - Struct
> The container for all of the data pertaining to a single hitbox or hurtbox in an animation.
> ***
> ### Properties
> `colliderDictionaryReferences` | Intergers refering to the indexes of the colliders this hitbox uses. Uses the parent [Moveset Extender](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MovesetExtender)'s [ColliderDictionary](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-ColliderDictionary).  
> `frameStart` | The frame in Animation time this hitbox turns on.  
> `frameEnd` | The frame in Animation time this hitbox turns off.  
> `damageData` | The [DamageData](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageData) of this move.  
> `successfulGrabData` | The grab data for this move. Use only if it is a grab.
>  
>> ## Successful Grab Data
>> ### Type - Struct
>> The data used for a grab attack. Use only if it's a grab.
>> ***
>> ### Properties
>> `attackerGrabAnimation` | The AnimationClip played by the user of the grab.  
>> `victimGrabAnimation` | The AnimationClip played by the actor hit by the grab.  
>> `teleportPositionDictionaryReference` | The index of the position the victim should be teleported to. Uses the parent [Moveset Extender](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MovesetExtender)'s [PositionDictionary](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-PositionDictionary).  
>> `damageInstances` | A list of damage instances dealt by this grab.   
>  
>> ## Damage Instance
>> ### Type - Struct
>> The data used for an instance of damage in a grab.
>> ***
>> ### Properties
>> `frame` | The frame in Animation time that this damage occurs.  
>> `damageData` | The [DamageData](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageData) of this Instance.  

> ## [In Development] Projectile Data

> ## Blocking Data
> ### Type - Struct
> The information for a set duration of blocking time.
> ***
> ### Properties
> `frameStart` | The frame in Animation time this block starts.  
> `frameEnd` | The frame in Animation time this block ends.  
> `coverageAngle` | The total range of attacks this block covers, in degrees. Uses the [Hit Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-HitHandler)'s Transform.forward as a middle point.  
> [In Development]`isParry` | Whether this block should be considered a parry.  

> ## Move Cancel Data
> ### Type - Struct
> The data required to cancel one move into another.
> ***
> ### Properties
> `frameStart` | The frame in Animation time this cancel begins to be possible.  
> `frameEnd` | The frame in Animation time this cancel stops being possible.  
> `moveData` | The MoveData for the mmve this one can cancel into.