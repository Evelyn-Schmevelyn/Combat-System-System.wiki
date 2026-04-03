# [AnimationHandler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-AnimationHandler).InsertAnimationClip

### Declaration
public void **InsertAnimationClip**(_AnimationClip_ **clip**, _float_ **blendSeconds** = 0.1f, _bool_ **skipAlreadyPlayingCheck** = false)

### Parameters
> `clip` - The AnimationClip to be played.

> `blendSeconds` - The duration of blending between the newly played animation and the already playing animation.

> `skipAlreadyPlayingCheck` - If true, the target will restart the animation if they are currently already playing it.

### Description

Similar to [PlayAnimationClip](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-AnimationHandler.PlayAnimationClip), this plays the given Animation Clip on the connected GameObject, blending into and out of the animation for a given length of time (default 0.1 seconds). However, after it is done, it returns to the last playing animation.

Use this instead of [PlayAnimationClip](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-AnimationHandler.PlayAnimationClip) when you have a looping animation already playing. Useful for things like a reaction when blocking, as it returns to the blocking animation afterwards.

By default, it checks if the given Animation if already playing, in which case it returns and does nothing. This is to catch cases where the same animation is being set to play multiple times at once. If you want to skip this check, declare skipAlreadyPlayingCheck as false.