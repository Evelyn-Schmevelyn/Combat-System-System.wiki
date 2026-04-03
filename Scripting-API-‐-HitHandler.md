# Hit Handler
### Type - Mono Behaviour

The component that handles the sorting of incoming attacks into Hit, Blocked, and Grab catagories, before sending them on to a custom [Damage Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageHandler).

This is what you'll primarily need to edit if you want to change how blocking / getting grabbed is registered.

Requires a [Damage Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageHandler) to function. It should be placed alongside a [Move Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler), if one exists.

***

### Serialized Properties

`_startingColliders` | An array of colliders marking the hurtboxes of the target. Cannot be directly expanded upon at runtime. (Private)

`_damageHandler` | The connected [Damage Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageHandler). (Private)

### Public Properties
`moveHandler` | The [Move Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler) connected to this HitHandler, if any. (Read Only)

### Public Methods
[`Hit`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-HitHandler.Hit) | Queues a hit to be handled.

[`Grab`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-HitHandler.Grab) | Queues a grab to be handled.

[`SetInvincible`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-HitHandler.SetInvincible) | Makes the HitHandler ignore any hits taken for a given number of FixedUpdate frames

`HandleGrabQueue` | Immediately handles grabs, calling [OnGrab](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageHandler.OnGrab) on its connected [Damage Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageHandler). Returns true if at least on hit was handled. Only call if very nessesary.

`HandleHitQueue` | Immediately handles hits, calling [OnHit](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageHandler.OnHit) / [OnBlock](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageHandler.OnBlock) on its connected [Damage Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageHandler). Returns true if at least on hit was handled. Only call if very nessesary.

