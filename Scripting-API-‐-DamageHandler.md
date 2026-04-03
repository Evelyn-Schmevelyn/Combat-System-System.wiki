# Damage Handler
### Type - Mono Behaviour
The base class for the component that takes the damage data from a hit and interprets it.

This is where the code that handles things like knockback, defense calculations, status effects etc. It recieves method calls from a HitHandler when hits, blocks, and grabs are processed.

This is an abstract class. Alongside DamageData, you will need to create your own version of this component, inheriting from this class.

***

### Public Methods

[`OnHit`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageHandler.OnHit) | The method called when recieving unblocked damage

[`OnBlock`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageHandler.OnBlock) | The message called when recieving blocked damage

[`OnGrab`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageHandler.OnGrab) | The message called when an incoming grab attack is registered

