# Collider Dictionary
### Type - Mono Behaviour
A utility class holding an array of animations.

Used by [MoveData](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveData) to find what colliders it needs to turn off and on.

***

### Serialized Properties
`colliders` | The array of ColliderData.

### Public Properties
`colliders` | The array of ColliderData.

### Public Methods 
[`SetActiveAtIndexes`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-ColliderDictionary.SetActiveAtIndexes) | Sets the colliders at the given indexes on/off.

[`ProvideCallbackAtIndexes`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-ColliderDictionary.ProvideCallbackAtIndexes) | Provides a callback to the OnHit event for the colliders a the given indexes.

# Child Classes & Structs
> ## ColliderData
> ### Type - Struct
> The data for a single collider.
> ***
> ### Properties
> `collider` | The actual collider.  
> `type` | Whether its a hitbox or hurtbox.  
> `callback` | The connected [Collider Callback](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-ColliderCallback). Do not modify at runtime. (Non Serialized)  
> `collidersHit` | The hurtboxes already hit by this hitbox. Do not modify at runtime. (Non Serialized)  