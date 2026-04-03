# DamageHandler.OnBlock
### Declaration
public virtual bool **OnBlock**(_[HitHandler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-HitHandler)_ **hitHandler**, _List<[DamageData](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageData)>_ **data**)

### Parameters
> `hitHandler` - The hitHandler sending this call.

> `data` - All the DamageData for the hits registered this frame

### Description
Called by a HitHandler when blocked damage is recieved. Return true if a hit was actually taken. Return false if it was dodged, for example

Overwrite this to create your own damage handling.

Try not to call this method from outside the hit handler. Since it's set up to handle all registered hits at once, calling it with multiple lists in the same frame may cause problems.