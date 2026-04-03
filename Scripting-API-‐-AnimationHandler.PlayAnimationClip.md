# [AnimationHandler](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API-%E2%80%90-AnimationHandler).PlayAnimationClip

### Declaration
public void **PlayAnimationClip**(_AnimationClip_ **clip**, _float_ **blendSeconds** = 0.1f, _bool_ **skipAlreadyPlayingCheck** = false, _bool_ **loopAnimation** = false)

### Parameters
> `clip` - The AnimationClip to be played.

> `blendSeconds` - The duration of blending between the newly played animation and the previous pose.

> `skipAlreadyPlayingCheck` - If true, the target will restart the animation if they are currently already playing it.

> `loopAnimation` - If true, the animation will repeat.

### Description

Plays the given Animation Clip on the connected GameObject, blending into and out of the animation for a given length of time (default 0.1 seconds)

By default, it checks if the given Animation if already playing, in which case it returns and does nothing. This is to catch cases where the same animation is being set to play multiple times at once. If you want to skip this check, declare skipAlreadyPlayingCheck as false.

When loopAnimation is set to true, the animation will loop back to the start once it is finished, only stopping when another PlayAnimationClip or StopAnimation is called. If you want to play an animation during this loop which returns back to the loop on completion, such as a flourish, use [InsertAnimationClip](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/ScriptingAPI-%E2%80%90-AnimationHandler.InsertAnimationClip).