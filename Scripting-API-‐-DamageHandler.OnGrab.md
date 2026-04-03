# DamageHandler.OnGrab
### Declaration
public virtual bool **OnGrab**(_HitHandler_ **hitHandler**, _Movedata.HitboxData.SuccessfulGrabData_ **data**, _Transform_ teleportPosition)

### Parameters
> `hitHandler` - The hitHandler sending this call.

> `data` - The grab data for the registered grab

> `teleportPosition` - The position to move the target to for the grab animations to line up.

### Description
Called by a HitHandler when a grab is recieved. Return true if a grab was actually started. Return false if it was dodged, for example.

Overwrite this to create your own grab and damage handling.

Try not to call this method from outside the hit handler. Since it's set up to handle one grab at a time, calling it with multiple grabs in the same frame will cause problems.