# [ColliderDictionary](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-ColliderDictionary).ProvideCallbackAtIndexes
### Declaration
public void **ProvideCallbackAtIndexes**(_int[]_ **indexes**, _Action\<Collider\>_ **onCollisionCallback**, _[ColliderData](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-ColliderDictionary#colliderdata).ColliderType_ **filter**)

### Parameters
> `indexes` - The list of indexes to modify.

> `onCollisionCallback` - The action to call when the collider makes contact.

> `filter` - The type of colliders to give this callback to. Not a filter for the types of colliders hit.

### Description

Provides a callback that is called when the colliders at the given indexes of the chosen type start a collision.