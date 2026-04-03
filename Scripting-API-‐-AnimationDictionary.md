# Animation Dictionary
### Type - Scriptable Object
The component that stores a list of AnimationClips that can be referenced later.

Intended to be used by the [Damage Handler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-DamageHandler) for finding different stagger and knockback animations.
***

### Serialized Properties
`_animationData` | A dictionary of AnimationClips and their reference names. (Private)

### Public Properties
`animations` | Returns `_animationData`. (Read Only)