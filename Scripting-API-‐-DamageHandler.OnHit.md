# DamageHandler.OnHit
### Declaration
public virtual bool **OnHit**(_HitHandler_ **hitHandler**, _List<DamageData>_ **data**)

### Parameters
> `hitHandler` - The hitHandler sending this call.

> `data` - All the DamageData for the hits registered this frame

### Description
Overwrite this to create your own damage handling

Try not to call this method from outside the hit handler. Since it's set up to handle all registered hits at once, calling it with multiple lists in the same frame may cause problems.