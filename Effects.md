A majority of elements within the new theming system support effects, these allow you to modify position and size of a element with something fun. To initiate effects on a element, you can add the group "effects"
Example:
`nametags: name: effects:`

> DISCLAIMER: Due to the way Garry's Mod handles its rendering, adding certain effects such as spin can cause an element to clip outside of its "clipping rect", meaning it may be able to show outside of a window. There is no *easy and performative* way around this. It's not typically that big of an issue, but is most prominent when a window is in an animation state.

## effects.bounce
This effect will affect the position of an element, specifically the Y axis (up and down). effects.bounce supports three variables
* `bounce: speed: <integer>` This will control the speed or frequency of a full cycle from down to up to back down. Higher is faster
* `bounce: strength: <integer>` This will control how high the bounce goes, it also does affect speed since no matter the strength, a full cycle is the same duration.
* `bounce: offset: <integer>` Offset's the timer used for when the animation started, useful when you want two elements to not bounce together.

## effects.shake
This effect will affect the position of an element, specifically the X axis (left and right). It shares the same variables as effects.bounce
* `shake: speed: <integer>` This will control the speed or frequency of a full cycle from down to left to back to the right. Higher is faster
* `shake: strength: <integer>` This will control how far the shake goes, it also does affect speed since no matter the strength, a full cycle is the same duration.
* `shake: offset: <integer>` Offset's the timer used for when the animation started, useful when you want two elements to not shake together.
* `shake: axis: <string: (x, y, or both)>` Sets the axis on which the shake will take place. If you set it to 'x' (or anything other than y), it will shake horizontally. If you set it to 'y', it will only shake up and down (Differ from bounce, as shake does not stop and go back up, it will smoothly go up, down, up. instead of well, bouncing.) If you set it to 'both', it will rotate in a circle depending on the strength of the shake.

## effects.spin
This effect will affect the rotation of an element.
* `spin: speed: <integer>` This will control the speed or frequency of a full cycle of a spin. Higher is faster.
* `spin: offset: <integer>` Offset's the timer used for when the animation started, useful when you want two elements to not spin together.
* `spin: max: <integer>` The maximum value in degrees the spin will achieve (e.g. 90 = turns 90 degrees)
* `spin: start: <integer>` The starting rotation in degrees that the spin will start on
* `spin: reverse: <boolean>` Makes the spin go back and forth, rather than cutting immediately at the end
* `spin: flip: <boolean>` Makes the spin go the opposite direction