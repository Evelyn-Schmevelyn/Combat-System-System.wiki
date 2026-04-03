# Combat Manager
### Type - Mono Behaviour
A singleton component used to update the combat system in the right order.

Updates the [Input Handlers](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-InputHandler), then the [Move Handlers](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler), then the [Hit Handlers](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-HitHandler).

When writing your own versions of these handlers, subscribe to `CombatManager.instance.inputUpdate`, `CombatManager.instance.moveUpdate`, or `CombatManager.instance.hitUpdate`
