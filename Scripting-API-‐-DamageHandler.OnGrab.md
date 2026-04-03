# [DamageHandler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageHandler).OnGrab
### Declaration
public virtual bool **OnGrab**(_[HitHandler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-HitHandler)_ **hitHandler**, _Movedata.HitboxData.SuccessfulGrabData_ **data**, _Transform_ **teleportPosition**)

### Parameters
> `hitHandler` - The [Hit Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-HitHandler) sending this call.

> `data` - The [Grab Data](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-MoveData#successful-grab-data) for the registered grab.

> `teleportPosition` - The position to move the target to for the grab animations to line up.

### Description
Called by a [Hit Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-HitHandler) when a grab is recieved. Return true if a grab was actually started. Return false if it was dodged, for example.

Overwrite this to create your own grab and damage handling.

Try not to call this method from outside the [Hit Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-HitHandler). Since it's set up to handle one grab at a time, calling it with multiple grabs in the same frame will cause problems.