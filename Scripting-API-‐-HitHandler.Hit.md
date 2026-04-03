# [HitHandler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-HitHandler).Hit
### Declaration 
public void **Hit**(_[MoveHandler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler)_ **source**, _[DamageData](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageData)_ **data**)

### Parameters
>`source` - The [Move Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler) of the move dealing this hit, if any.

>`data` - The [Damage Data](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageData) for this attack.

### Description

Queues a hit to be handled.

Queued hits will be handled when the next [Combat Manager](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-CombatManager) - HitUpdate occurs (after grabs), or if HandleHitQueue is called remotely.