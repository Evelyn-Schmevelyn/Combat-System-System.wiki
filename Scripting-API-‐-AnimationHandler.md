# Animation Handler
### Type - Mono Behaviour
The component that handles the playing of animations on a character or object.

It used Unity Playables to play animation clips, and so can be used alongside an animator that handles things like movement and other animations.

Requires an Animator with a Runtime Controller to function. It, however, does not interfere with the Animator at all, only using it for blending purposes. As such, an Animator with a new Animator Runtime Controller can be used.

***

### Serialized Properties
`_animator` | The Animator connected to the handler. (Private)

### Public Properties
`getAnimator` | Returns _animator, the Animator connected to this component. (Read Only)

### Public Methods
[`PlayAnimationClip`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-AnimationHandler.PlayAnimationClip) | Plays a given animation clip.

[`InsertAnimationClip`](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-AnimationHandler.InsertAnimationClip) | Blends from an already playing animation clip into a new one, before returning to the previous clip. 

`StopAnimation` | Stops any animation clip being played.

`GetCurrentAnimationClip` | Returns the AnimationClip being played, if any.