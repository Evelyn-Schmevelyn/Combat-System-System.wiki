# [HitHandler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-HitHandler).Grab
### Declaration 
public void **Grab**(_[MoveHandler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler)_ **source**, _MoveData.HitboxData.SuccessfulGrabData_ **data**)

### Parameters
>`source` - The [Move Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveHandler) of the move dealing this hit, if any.

>`data` - The grab data for this attack.

### Description

Queues a grab to be handled.

Queued grabs will be handled when the next [Combat Manager](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-CombatManager) - HitUpdate occurs (before hits), or if HandleGrabQueue is called remotely.